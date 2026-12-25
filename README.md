# vps-ollama-gateway

Caddy auth proxy and model-sync helper for a host Ollama instance, deployed with Coolify.

## Repo layout

- `Caddyfile` — requires `Authorization: Bearer $OLLAMA_API_KEY` and reverse-proxies to Ollama at `http://10.0.1.1:11434`.
- `Dockerfile` — builds `caddy:2-alpine` with `Caddyfile` baked in at `/etc/caddy/Caddyfile`.
- `docker-compose.yml` — `ollama-proxy` (Caddy) and `model-sync` (one-shot model puller).

## Prerequisites

- Ollama running on the host and listening at `10.0.1.1:11434`, e.g. `OLLAMA_HOST=10.0.1.1:11434` in the `ollama` systemd service.
- Firewall allows Docker bridge networks to reach Ollama on the host:

  ```bash
  sudo ufw allow from 10.0.0.0/8 to 10.0.1.1 port 11434 proto tcp comment 'Ollama from Docker bridge networks'
  ```

## Coolify setup

1. Create a Coolify application from this repository (`main` branch, Docker Compose build pack, compose file `/docker-compose.yml`).
2. Set the domain for the `ollama-proxy` service, e.g. `ollama.suraj-patil.in`.
3. Set environment variables in Coolify:
   - `OLLAMA_API_KEY` — required bearer token for the proxy.
   - `MODELS` — optional comma-separated list of models to pull, defaults to `qwen3:4b,llama3.2:3b`.
4. Deploy. Coolify builds `ollama-proxy` from `Dockerfile` and runs `model-sync` once to pull the configured models into Ollama.

## Adding or changing models

`model-sync` runs on every deployment (it has `restart: "no"`).

- **Via Coolify (recommended):** set `MODELS` in the Coolify environment variables, e.g. `MODELS=qwen3:4b,llama3.2:3b,deepseek-r1:1.5b`, then redeploy.
- **Via compose default:** edit the default value of `MODELS` in `docker-compose.yml`, commit, and redeploy.
- **Manually on the host:**

  ```bash
  curl -sS -X POST http://10.0.1.1:11434/api/pull \
    -d '{"name":"qwen3:4b","stream":false}'
  ```

To use a model in the proxy, it must already exist in Ollama; the model-sync service is what ensures it is pulled.

## Testing with curl

Replace `YOUR_OLLAMA_API_KEY` with your `OLLAMA_API_KEY`.

```bash
BASE_URL=https://ollama.suraj-patil.in
AUTH="Authorization: Bearer YOUR_OLLAMA_API_KEY"
```

### Unauthenticated request (expects 401)

```bash
curl -i "$BASE_URL/"
```

### List models

```bash
curl -sS -H "$AUTH" "$BASE_URL/api/tags"
```

### Non-streaming generation

```bash
curl -sS -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"model":"llama3.2:3b","prompt":"Say hi in 3 words","stream":false}' \
  "$BASE_URL/api/generate"
```

### Streaming generation

```bash
curl -N -sS -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"model":"llama3.2:3b","prompt":"Write a short poem about winter","stream":true}' \
  "$BASE_URL/api/generate"
```

`-N` disables curl buffering so tokens print as they arrive, one JSON object per line.

### Streaming chat

```bash
curl -N -sS -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"model":"qwen3:4b","messages":[{"role":"user","content":"Explain Docker bridge networks in 2 sentences"}],"stream":true}' \
  "$BASE_URL/api/chat"
```

### Pull a model through the proxy

```bash
curl -sS -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"name":"qwen3:4b","stream":false}' \
  "$BASE_URL/api/pull"
```
