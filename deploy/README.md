# Deploying this fork (Hermes gateway + `claude-cli` provider)

This fork adds a `claude-cli` provider that routes Hermes through the local
`claude -p` binary, so Claude runs on your normal Claude Code subscription
usage instead of pay-per-token API billing. These files deploy it as a 24/7
chat-platform gateway (Telegram / Slack / WhatsApp) on a server.

## Files
| File | Purpose |
|------|---------|
| `Dockerfile.claude-cli` | Layers the `claude` binary onto your built fork image |
| `docker-compose.yml` | Gateway + loopback dashboard, resource limits |
| `.env.example` | Template for tokens (copy to `~/.hermes/.env`, chmod 600) |
| `hermes-gateway.service` | systemd unit for the native (non-Docker) alternative |

## Quick start (Docker, build on the server)

```sh
# 1. Build the fork image, then layer claude on top
docker build -t hermes-fork:latest .
docker build -f deploy/Dockerfile.claude-cli -t hermes-claude:latest .

# 2. Credentials + tokens
mkdir -p ~/.hermes
cp deploy/.env.example ~/.hermes/.env && chmod 600 ~/.hermes/.env
#   -> set CLAUDE_CODE_OAUTH_TOKEN (from `claude setup-token`) + platform tokens

# 3. One-time setup + pick the provider
docker run -it --rm -v ~/.hermes:/opt/data hermes-claude:latest setup
docker run -it --rm -v ~/.hermes:/opt/data hermes-claude:latest model   # -> Claude Code CLI -> sonnet

# 4. Run
cd deploy && HERMES_UID=$(id -u) HERMES_GID=$(id -g) docker compose up -d
docker compose logs -f

# 5. Verify claude-cli routes correctly
docker exec hermes hermes -z "reply with exactly OK" --provider claude-cli --model sonnet
```

Reach the dashboard from your laptop over SSH (nothing is exposed publicly):
`ssh -L 9119:localhost:9119 <server>` then open <http://localhost:9119>.

Security-group rule needed: **SSH (22) only** — the chat gateways are outbound.

See the top-level project docs (`website/docs/user-guide/docker.md`) for the
full Docker reference, and `website/docs/user-guide/messaging/` for per-platform
token setup.
