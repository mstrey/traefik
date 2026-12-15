# Traefik

Projeto docker para rodar o traefik com gerenciamento DDNS e certificados pela Cloudflare.

## 🚀 Componentes da Stack
Fazem parte da solução de gerenciamento os seguintes serviços:

- **Cloudflared**: Cria um túnel seguro (Zero Trust) direto para a nuvem da Cloudflare, dispensando a abertura de portas no roteador local.

- **Traefik v3**: Proxy reverso que intercepta o tráfego do túnel e distribui para os containers corretos, gerenciando autenticação e redirecionamentos.

- **Crowdsec**: Sistema de Prevenção de Intrusão (IPS) colaborativo que analisa os logs do Traefik em tempo real e bloqueia ataques.

- **Error Pages**: Servidor super leve para exibir páginas de erro amigáveis caso um container esteja offline.

- **Homer**: Dashboard estático, rápido e de baixíssimo consumo para centralizar os links de acesso da sua infraestrutura local.

- **Netdata**: Agente de monitoramento em tempo real (APM) para análise profunda de saúde do hardware e dos containers.

# 📋 1. Preparação do ambiente 
Copie o arquivo de exemplo para criar o seu arquivo de variáveis de ambiente:

```bash
cp .env_example .env
```

Abra o arquivo `.env` e preencha as configurações do nó:

- NODE_NAME: Nome de identificação do servidor que será gerenciado (ex: `poa-rasp`).

- DOMAIN: Seu domínio principal gerenciado pela Cloudflare (ex: dominio.com).

SUBDOMAIN: O identificador deste nó (ex: spo, poa).

(Os URLs gerados seguirão o padrão servico-subdominio.dominio, ex: traefik-poa.dominio.com, para garantir a compatibilidade com o SSL Universal da Cloudflare).

# 🔐 2. Geração de Credenciais

## Senha do Dashboard (BASIC_AUTH)

O Traefik exige uma autenticação para os painéis gerenciais. Gere o hash da sua senha executando:

```
htpasswd -nb admin sua_senha
admin:$apr1$USMRR8qF$DHzFT0lhzmO46CkBh9DaS1
```
Importante: No resultado gerado, você deve dobrar todas as ocorrências do caractere `$`.
No exemplo retornado acima, o valor que deve ser colado no arquivo `.env` é:

`BASIC_AUTH=admin:$$apr1$$USMRR8qF$$DHzFT0lhzmO46CkBh9DaS1`

## Token do Cloudflare Tunnel

1. Acesse o [Dashboard da CloudFlare](https://one.dash.cloudflare.com) e acesse o menu `Networks >> Connector`.
2. Clique em `Create` e na guia `Overview` preencha um nome para o seu tunnel. Exemplo: `my-homelab`
3. Clique sobre o item `Docker` e na linha de comando que for exibida copie apenas o token, que é a sequência gigante de caracteres que fica depois do parametro `--token`   
4. Cole o valor no parametro `CF_TUNNEL_TOKEN` do arquivo `.env`.

## Token do Crowdsec (Bouncer)

Como o Traefik depende do Crowdsec para validar os acessos, precisamos gerar o token do bouncer antes de subir a stack completa.

Inicie apenas o container do Crowdsec:

```bash 
docker compose up -d crowdsec
```

Aguarde alguns segundos e gere o token:

```bash 
docker exec -t crowdsec cscli bouncers add traefik-bouncer
```

Copie o token retornado e cole na variável `TOKEN_BOUNCER` no arquivo `.env`.

# 📦 3. Execução

Com o .env devidamente preenchido e todos os tokens configurados, inicie toda a infraestrutura:

```bash
docker compose up -d
```

# 🌐 4. Roteamento na Cloudflare

No [Painel Zero Trust](https://one.dash.cloudflare.com/), vá até a configuração do seu túnel e acesse a aba Public Hostname. Adicione as rotas apontando para o serviço interno http://traefik:80.

Crie as rotas para os serviços nativos deste nó (substitua `${SUBDOMAIN}` e `${DOMAIN}` pelos valores do `.env`):

traefik-${SUBDOMAIN}.${DOMAIN} ➔ http://traefik:80

home-${SUBDOMAIN}.${DOMAIN} ➔ http://traefik:80

netdata-${SUBDOMAIN}.${DOMAIN} ➔ http://traefik:80

Para qualquer novo sistema que você adicionar futuramente neste servidor e mapear no Traefik, basta criar uma nova rota com o respectivo subdomínio apontando para o mesmo http://traefik:80.

# 🖥️ 5. Configurando o Dashboard (Homer)

O Homer é um dashboard estático gerenciado via código (IaC). Ao rodar a stack pela primeira vez, uma pasta homer será criada no repositório local.

Para adicionar seus links, copie o arquivo `homer/config_example.yml` para `homer/config.yml` e edite as urls para o seu subdominio e dominio. 

As alterações no config.yml refletem instantaneamente no navegador ao atualizar a página, sem necessidade de reiniciar o container.

# 🛡️ 6. Segurança e Limpeza

## WAF da Cloudflare

Para aumentar a segurança global, acesse o [Dashboard da Cloudflare](https://dash.cloudflare.com/) e acesse o menu `Security > WAF`.
Crie uma regra "Block Bad Guys":

Field: Country

Operator: is not in

Value: Selecione apenas os países de onde você acessa sua infraestrutura (ex: Brazil).

Action: Managed Challenge (Apresenta um desafio invisível ou CAPTCHA para acessos estrangeiros).

Se você usar o MCP do Netdata pelo Claude (seção 7), essa regra precisa de exceções. Veja o passo 7.4.

## Limpeza

Agora você pode remover as rotas do tipo `A` (IPv4) e `AAAA` (IPv6). O túnel não usa o seu IP público. Manter esses registros é um risco de segurança desnecessário, pois revela o IP da sua casa para scanners na internet.

# 🤖 7. MCP do Netdata no Claude (claude.ai, Duet, apps)

O Netdata tem um servidor MCP em `/mcp`, que permite ao Claude consultar métricas, alertas e anomalias. O Claude na nuvem (claude.ai, Duet, apps de celular) se conecta a partir dos servidores da Anthropic e não alcança o `127.0.0.1` do servidor. Por isso, o acesso passa por um **MCP Server Portal** do Cloudflare Zero Trust:

```
Claude ➔ portal (login OAuth do Access, só você)
       ➔ netdata-${SUBDOMAIN}.${DOMAIN}/mcp (service token)
       ➔ túnel ➔ Traefik ➔ Netdata
```

O Netdata continua fechado para outras pessoas: o portal exige o seu login, e o `/mcp` do Netdata só aceita o service token do portal. Não é preciso alterar o `docker-compose.yml`.

Este guia pressupõe que `netdata-${SUBDOMAIN}.${DOMAIN}` já está protegido por uma aplicação **Self-hosted** do Access com uma política que libera só o seu e-mail. Nos passos abaixo essa política se chama **Só eu**.

> O MCP do Netdata responde mesmo sem a chave de API. A proteção externa vem só do Access, então **não crie regra de Bypass** para o `/mcp`.

## 7.1 Service token

1. No [Painel Zero Trust](https://one.dash.cloudflare.com/), vá em `Access controls > Service credentials > Service tokens` e crie um token (ex: `mcp-portal-netdata`).
2. Anote o **Client ID** e o **Client Secret**. O secret aparece só uma vez. **Não salve esses valores no `.env` nem no repositório.**

## 7.2 Aplicação do Access só para `/mcp`

1. Em `Access controls > Applications`, crie uma aplicação **Self-hosted**:
   - Domínio: `netdata-${SUBDOMAIN}.${DOMAIN}`
   - Path: `mcp`
2. Adicione uma política com **Action: Service Auth**, incluindo o service token do passo 7.1.

O Access aplica a aplicação de caminho mais específico, então o token abre só o `/mcp`. O painel do Netdata continua com o login normal.

Para testar, substitua `ID` e `SECRET` pelos valores do token:

```bash
source .env
curl -s -o /dev/null -w '%{http_code}\n' \
  -H "CF-Access-Client-Id: ID" -H "CF-Access-Client-Secret: SECRET" \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"t","version":"1"}}}' \
  "https://netdata-${SUBDOMAIN}.${DOMAIN}/mcp"
```

O resultado esperado é `200`. Sem os cabeçalhos, o Access responde `403`.

## 7.3 Servidor e portal MCP

Em `Access controls > MCP portals`:

1. Na aba **MCP servers**, clique em **Add MCP server**:
   - **HTTP URL**: `https://netdata-${SUBDOMAIN}.${DOMAIN}/mcp`
   - **Route traffic through Cloudflare Gateway**: desligado
   - **Authentication type**: **Custom headers**, com dois cabeçalhos:
     - `CF-Access-Client-Id` = Client ID do token
     - `CF-Access-Client-Secret` = Client Secret do token
   - **Protect this server with Managed OAuth**: desligado
   - **Access policies**: **Só eu**. Sem política no servidor, o login termina em "No allowed servers available".
2. Salve e confira se a aba **Tools** lista as 13 ferramentas do Netdata (`list_metrics`, `query_metrics`, `list_raised_alerts`...). Se a lista estiver vazia, edite o servidor e salve de novo.
3. Em **Server portals**, clique em **Add server portal**:
   - **Subdomain**: `mcp-netdata-${SUBDOMAIN}`. Use hífen, pelo mesmo motivo do Troubleshooting.
   - **Domain**: `${DOMAIN}`
   - **Route traffic through Cloudflare Gateway**: desligado
   - **Servers**: o servidor do passo 1
   - **Access policies**: **Só eu**
   - **Managed OAuth**: ligado, com:
     - **Allowed redirect URIs**: `https://claude.ai/api/mcp/auth_callback`
     - **Allow localhost clients** e **Allow loopback clients**: desligados

O painel cria um registro DNS `CNAME mcp-netdata-${SUBDOMAIN} ➔ gateway.agents.cloudflare.com`, com proxy ligado. Esse registro tem prioridade sobre o curinga `*` do túnel.

Para conferir o portal:

```bash
source .env
curl -s "https://mcp-netdata-${SUBDOMAIN}.${DOMAIN}/.well-known/oauth-protected-resource/mcp"
```

O resultado deve ser um JSON com `authorization_servers`. Se aparecer a página `Error 404` do error-pages, o nome digitado não é o do portal e o pedido caiu no túnel.

## 7.4 Exceções na regra de países (WAF)

O portal chama o Netdata a partir da rede da Cloudflare, e o Claude chama o portal a partir da rede da Anthropic, em geral fora dos países liberados. Com a regra "Block Bad Guys" da seção 6, os dois recebem o desafio "Just a moment..." e a conexão falha. O servidor mostra o erro *"The upstream server's Cloudflare security rules blocked or challenged..."* e o Claude mostra *"a solicitação do Claude foi recusada"*.

Edite a regra e use o editor de expressão. Escreva `${SUBDOMAIN}` e `${DOMAIN}` já substituídos e ajuste a lista de países:

```
(not ip.src.country in {"BR"} and not (http.host eq "netdata-${SUBDOMAIN}.${DOMAIN}" and starts_with(http.request.uri.path, "/mcp")) and not http.host eq "mcp-netdata-${SUBDOMAIN}.${DOMAIN}")
```

As exceções não abrem nada: o `/mcp` do Netdata continua exigindo o service token e o portal continua exigindo o seu login.

> Uma regra **Skip** separada não serve no plano Free: o painel recusa marcar ao mesmo tempo as custom rules e as fases (*"skip action parameters 'phase' and 'ruleset' cannot be used together"*). Editar a própria regra é mais simples.

## 7.5 Conector no Claude

Em claude.ai, vá em `Customize > Connectors > Add custom connector`:

- **URL**: `https://mcp-netdata-${SUBDOMAIN}.${DOMAIN}/mcp`, com `/mcp` no final
- **Autenticação**: Entrar agora
- **Cliente OAuth**: **Registrar automaticamente** (DCR). O Access não aceita a opção "identidade publicada do Claude" (CIMD).
- **Cabeçalhos de requisição**: nenhum

Clique em vincular, faça o login do Access e teste com algo como *"liste os alertas ativos do Netdata"*. O conector fica disponível no claude.ai, no Duet e nos apps.

**Para revogar o acesso**: remova o conector no Claude, revogue a sessão em `Zero Trust > My Team > Users`, ou apague o service token. Sem o token, o portal deixa de alcançar o Netdata.

## MCP local (Claude Code no próprio servidor)

No próprio servidor não é preciso portal, porque o Netdata escuta em `127.0.0.1:19999`:

```bash
claude mcp add -s user --transport http netdata http://127.0.0.1:19999/mcp \
  --header "Authorization: Bearer <chave-do-netdata>"
```

# 🚑 Troubleshooting (Resolução de Problemas)

- **Erro `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` no navegador**:
Isso ocorre se você tentar usar uma URL de 4º nível (ex: `traefik.poa.dominio.com`). O SSL gratuito da Cloudflare só cobre até o 3º nível (`*.dominio.com`). Mantenha o padrão com hífen (`traefik-poa.dominio.com`).

- **O serviço não aparece no Traefik**:
Verifique se o container do serviço está conectado à rede externa frontend no seu respectivo docker-compose.yml. Caso seu container utilize mais de uma rede você deve especificar nas labels qual a rede que o traefik deve utilizar:

```yml 
      - "traefik.docker.network=frontend"
```

- **MCP do Netdata no Claude**: veja os sintomas e as correções nos passos 7.3 a 7.5.

| Sintoma | Causa |
|---|---|
| `405` ou página `Error 404` no endereço do portal | Nome digitado diferente do subdomínio do portal; o pedido caiu no curinga do túnel |
| "Não foi possível determinar como este servidor faz login" | URL do conector sem `/mcp` ou apontando para outro host |
| "No allowed servers available" | Servidor MCP sem política de acesso |
| Servidor com erro "*Cloudflare security rules blocked or challenged*" | Regra de países do WAF sem a exceção para `netdata-${SUBDOMAIN}.${DOMAIN}/mcp` |
| Login funciona, mas "a solicitação do Claude foi recusada" | Regra de países do WAF sem a exceção para `mcp-netdata-${SUBDOMAIN}.${DOMAIN}` |
| "Não foi possível fazer o registro no serviço de login" | Managed OAuth desligado no portal ou redirect URI do Claude não liberado |
