# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Docker Compose stack for a self-hosted ingress node: Traefik v3 behind a Cloudflare Tunnel, plus CrowdSec, a catch-all error page, Homer (link dashboard) and Netdata. It is configuration only: there is no build, lint or test suite. `README.MD` covers first-time setup (credentials, tunnel token, Cloudflare routes). Docs, comments and commit messages are in Portuguese.

## Commands

```bash
docker compose config -q                    # validate docker-compose.yml and .env interpolation
docker compose up -d                        # apply changes (recreates only changed services)
docker compose up -d <service>              # apply one service
docker logs -f traefik                      # Traefik's own log; access log is traefik_logs/access.log
docker exec crowdsec cscli metrics          # what CrowdSec is reading and parsing
docker exec crowdsec cscli decisions list   # active bans
```

The stack may be running live on the machine holding this checkout, with other projects' sites behind it. Recreating `traefik` or `cloudflared` interrupts all of them.

## Architecture

Request path: Cloudflare edge (terminates TLS) → `cloudflared` → `http://traefik:80` → container, all over the `frontend` Docker network.

- **No TLS in Traefik.** The only routing entrypoint is `web` (:80), with no certificate resolver. Backends that need to know the client used HTTPS can attach the `ssl-header` middleware (sets `X-Forwarded-Proto: https`), which is defined in the `traefik` service's labels.
- **All Traefik config lives in `docker-compose.yml`**: static config as `command:` flags, dynamic config as container labels. Only the Docker provider is enabled, so `traefik_dynamic.yml` is neither mounted nor loaded and editing it has no effect. The `traefik_acme` volume is also unused.
- **This repo creates the `frontend` network**; services in other repos' compose files join it as an external network and are discovered by label. `exposedByDefault=false`, so they need `traefik.enable=true`, and containers on several networks also need `traefik.docker.network=frontend`. Each new hostname also needs a Public Hostname route in the Cloudflare tunnel pointing to `http://traefik:80`.
- **Real client IPs** depend on `forwardedheaders.trustedips=172.18.0.0/16` matching the `frontend` subnet. The subnet is not pinned in the compose file, so check it if the network is ever recreated.
- **`error-pages`** is a priority-1 catch-all router. It answers for any host with no matching router, including stopped containers, whose labels disappear with them. It is not an `errors` middleware, so it does not replace 5xx responses from running backends.
- **Port 8080** is published for `/ping` (used by the healthcheck). The dashboard is served only through its hostname router with basic auth.

### CrowdSec

- **Detection:** `crowdsec/acquis-traefik.yaml` (tracked) is mounted into `/etc/crowdsec/acquis.d/` and makes CrowdSec read `traefik_logs/access.log`. The generated `crowdsec-config/acquis.yaml` points to `/does/not/exist`; that is expected.
- **Blocking:** the `crowdsec` middleware (bouncer plugin, labels on the `traefik` service) is attached to the whole `web` entrypoint, so it covers every site, including those from other repos. If the middleware is missing or invalid, every site breaks.
- It runs in stream mode, so new bans take up to about a minute to apply. `updatemaxfailure=-1` makes it fail open: traffic is allowed while CrowdSec is down.
- Its `forwardedheaderstrustedips` must match the entrypoint's `trustedips`.
- To unban an IP: `docker exec crowdsec cscli decisions delete --ip <ip>`.

## Conventions

- Hostnames for this stack are `service-${SUBDOMAIN}.${DOMAIN}`, with a hyphen. `service.sub.domain` breaks because Cloudflare's free certificate covers only one subdomain level.
- A literal `$` must be written as `$$` in compose labels, and in the `BASIC_AUTH` hash in `.env`.
- New variables go in `.env_example` as well; `.env` and `.env.*` are ignored by git.
- Every service sets `deploy.resources.limits`, since the stack targets a Raspberry Pi.
- `homer/` is mounted as `/www/assets`, so icons in `homer/icons/` are referenced as `assets/icons/<file>`. The live `homer/config.yml` is untracked; `homer/config_example.yml` is the tracked template. Changes show on page refresh without a restart.
- `crowdsec-config/`, `crowdsec-db/` and `traefik_logs/` are untracked runtime data owned by root.
