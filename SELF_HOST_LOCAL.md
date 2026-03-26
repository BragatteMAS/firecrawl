# Firecrawl Self-Hosted Local

Guia para rodar o Firecrawl localmente sem depender dos servidores da Firecrawl.

## Arquitetura

```
+--------+    +-----------------+    +-----------+
| Claude |    |   Firecrawl     |    | Playwright |
| Code   +--->+   API :3002     +--->+ Service    |
| (MCP)  |    |                 |    | :3000      |
+--------+    +--+----------+---+    +-----------+
                 |          |
           +-----+   +-----+-----+   +----------+
           |Redis |   | PostgreSQL|   | RabbitMQ |
           |:6379 |   | :5432     |   | :5672    |
           +------+   +-----------+   +----------+
                            |
                      +-----+-----+
                      | SearXNG   |
                      | :8080     |
                      +-----------+
```

**6 containers via Docker Compose:**

| Container | Funcao | RAM |
|-----------|--------|-----|
| API | Firecrawl API + workers | ~4GB |
| Playwright | Browser automation | ~2GB |
| Redis | Cache e filas | ~100MB |
| PostgreSQL | Jobs (pg_cron) | ~200MB |
| RabbitMQ | Message queue | ~200MB |
| SearXNG | Busca web local | ~200MB |

**Requisitos minimos:** Docker Desktop, 16GB RAM, 30GB disco.

## Setup rapido

### 1. Instalar Varlock

```bash
brew install dmno-dev/tap/varlock
```

### 2. Entender as variaveis

```bash
varlock load
```

Isso mostra todas as variaveis necessarias com tipos e validacao. Valores sensiveis aparecem redactados (`▒▒▒▒▒`).

### 3. Criar seu .env

O arquivo `.env.schema` e o contrato — descreve cada variavel com tipo, se e obrigatoria, se e sensivel. Crie seu `.env` a partir dele:

```bash
cp .env.schema .env
```

Edite o `.env` com seus valores. Para uso local basico, os defaults do schema ja funcionam.

### 4. Subir os containers

```bash
docker compose build   # primeiro build leva 5-15 min
docker compose up -d
```

### 5. Testar

```bash
# Scrape
curl -X POST http://localhost:3002/v1/scrape \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com", "formats": ["markdown"]}'

# Search (via SearXNG)
curl -X POST http://localhost:3002/v1/search \
  -H 'Content-Type: application/json' \
  -d '{"query": "sua busca aqui", "limit": 5}'

# Map
curl -X POST http://localhost:3002/v1/map \
  -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com"}'

# Admin UI
open http://localhost:3002/admin/<BULL_AUTH_KEY>/queues
```

## Endpoints disponiveis

| Endpoint | Funciona sem AI? | Descricao |
|----------|-------------------|-----------|
| `/v1/scrape` | Sim | URL para markdown/HTML |
| `/v1/crawl` | Sim | Crawl recursivo |
| `/v1/map` | Sim | Descobrir links de um dominio |
| `/v1/search` | Sim | Busca web via SearXNG |
| `/v1/extract` | Nao | Precisa LLM (Ollama/OpenAI) |

## Varlock — Gerenciamento seguro de .env

Este projeto usa [Varlock](https://varlock.dev) para gerenciar variaveis de ambiente com seguranca.

### Por que Varlock?

O `.env.example` tradicional e um arquivo morto que ninguem mantem atualizado. O `.env.schema` do Varlock e:

- **Tipado** — cada variavel tem tipo (`port`, `url`, `boolean`, `enum`, `number`)
- **Validavel** — `varlock load` verifica se os valores estao corretos
- **Seguro** — marca quais variaveis sao sensiveis (`@sensitive`)
- **Documentado** — comentarios sao parte do schema
- **AI-safe** — agentes leem o schema, nunca seus secrets

### Comandos

```bash
# Ver todas as variaveis (secrets redactados)
varlock load

# Verificar se ha secrets vazados no codigo
varlock scan

# Rodar comando com envs injetadas
varlock run -- docker compose up -d
```

### Anatomia do .env.schema

```bash
# Comentario vira documentacao da variavel
# @type=port @required
PORT=3002                    # valor default

# @sensitive marca como secret — redactado no output
# @sensitive @type=string(minLength=8)
BULL_AUTH_KEY=fc-local-admin-2026

# @type=enum(...) restringe valores aceitos
# @type=enum(NONE, ERROR, WARN, INFO, DEBUG, TRACE)
LOGGING_LEVEL=INFO
```

### Fluxo para novos colaboradores

```
1. git clone / git checkout local/self-hosted
2. brew install dmno-dev/tap/varlock
3. varlock load          → ve o que precisa configurar
4. cp .env.schema .env   → cria .env com defaults
5. editar .env           → ajustar valores pessoais
6. docker compose up -d  → subir
```

## AI / LLM (opcional)

O `/v1/extract` precisa de um LLM. Opcoes:

### Ollama (local, gratuito, 32GB+ RAM)

Descomentar o bloco Ollama no `docker-compose.override.yml` e:

```bash
docker compose up -d
docker compose exec ollama ollama pull qwen3:32b
```

### API externa (Anthropic ou OpenAI)

Adicionar no `.env`:

```bash
ANTHROPIC_API_KEY=sk-ant-...
# ou
OPENAI_API_KEY=sk-...
```

Para Anthropic, usar LiteLLM como proxy (ver historico de commits da branch).

## Integracao com Claude Code (MCP)

Atualizar `~/.claude/mcp.json`:

```json
"firecrawl": {
  "command": "npx",
  "args": ["-y", "firecrawl-mcp"],
  "env": {
    "FIRECRAWL_API_KEY": "fc-local",
    "FIRECRAWL_API_URL": "http://localhost:3002"
  }
}
```

Reiniciar o Claude Code para aplicar.

## Sync com upstream

Esta branch nao modifica nenhum arquivo do repositorio original. Para atualizar:

```bash
git checkout main
git pull origin main
git checkout local/self-hosted
git rebase main
```

## Estrutura de arquivos da branch

| Arquivo | Commitado? | Descricao |
|---------|------------|-----------|
| `.env.schema` | Sim | Schema Varlock (tipos, validacao, docs) |
| `docker-compose.override.yml` | Sim | SearXNG + overrides de RAM + Ollama comentado |
| `searxng-settings.yml` | Sim | Config do SearXNG (JSON output) |
| `.env` | Nao (gitignored) | Valores reais — cada pessoa cria o seu |
| `docker-compose.yaml` | Nao modificado | Original do upstream |

## Operacoes do dia a dia

```bash
# Subir
docker compose up -d

# Parar
docker compose down

# Ver logs
docker compose logs -f api

# Status
docker compose ps
```
