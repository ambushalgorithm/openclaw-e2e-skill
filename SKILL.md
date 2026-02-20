---
name: openclaw-e2e
description: Spin up an isolated OpenClaw Docker container for end-to-end testing of plugins and skills. Use when testing OpenClaw changes safely without affecting production, isolating plugin/skill testing from the main instance, or verifying functionality in a clean environment.
---

# openclaw-e2e

Spin up an isolated OpenClaw Docker container for end-to-end testing of plugins and skills.

## Quick Start

```bash
openclaw-e2e start    # Spin up test container
openclaw-e2e status   # Check if running
openclaw-e2e exec "ls -la ~/.openclaw"  # Run command inside
openclaw-e2e stop    # Cleanup
```

## Commands

### start

Creates minimal config, starts container, sets up directories, copies auth profiles.

**Prerequisites:**
- Docker running
- 1Password CLI authenticated
- Image: `openclaw-dev:local`

### stop

Stops and removes container.

### status

Shows container status and port.

### exec \<command\>

Runs command inside container.

### logs [n]

Shows last n lines of logs (default: 50).

## Configuration

Uses minimal template config (`assets/test-config.json`) with:
- Gateway mode: local
- Model: Ollama cloud (`minimax-m2.5:cloud`)
- No Discord/tokens/secrets

### What's Included
- Gateway config (minimal)
- Ollama cloud model provider
- Agent defaults

### What's Excluded
- Discord tokens/channels
- Production credentials
- Anthropic/OpenAI configs

## Secrets Handling

**NEVER copy to container:**
- Discord bot tokens
- Gateway tokens (use env var)
- Production API keys

**Safe to copy:**
- `auth-profiles.json` (Ollama cloud tokens)

**Env vars:**
- `OPENCLAW_GATEWAY_TOKEN` (fetched from 1Password)

## Troubleshooting

### Container exits immediately
```bash
openclaw-e2e logs
```
- Missing token? Run `openclaw-e2e start`
- Invalid config? Validate JSON

### Permission denied
```bash
openclaw-e2e exec "mkdir -p /home/node/.openclaw/[dir]"
openclaw-e2e exec "chown -R node:node /home/node/.openclaw"
```

### Config version mismatch
```bash
openclaw-e2e stop && openclaw-e2e start
```

## Quick Reference

| Item | Value |
|------|-------|
| Container | `openclaw-dev-test` |
| Port | `18790` |
| Config | `/home/node/.openclaw/openclaw.json` |
| Gateway | `ws://localhost:18789` |

## Examples

### Test a plugin
```bash
openclaw-e2e start
docker cp ./my-plugin openclaw-dev-test:/home/node/.openclaw/workspace/plugins/
docker restart openclaw-dev-test
openclaw-e2e logs
openclaw-e2e stop
```

### API test
```python
import requests
SCANNER_URL = "http://localhost:18790"
resp = requests.post(f"{SCANNER_URL}/scan", json={
    "content": "test",
    "features": {"prompt_guard": True}
})
print(resp.json())
```
