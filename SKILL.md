---
name: openclaw-e2e
description: Spin up an isolated OpenClaw Docker container for end-to-end testing of plugins and skills.
metadata:
  {
    "openclaw":
      {
        "emoji": "🧪",
        "requires": { "bins": ["docker"] },
        "install": [],
      },
  }
---

# openclaw-e2e

Spin up an isolated OpenClaw Docker container for end-to-end testing of plugins and skills.

## Why use this?

- Test changes safely without affecting production
- Isolate plugin/skill testing from main OpenClaw instance
- Verify functionality works in a clean environment

## Prerequisites

- Docker installed and running
- Access to 1Password for gateway token
- OpenClaw Docker image: `openclaw-dev:local`

## Quick Start

```bash
# Start a test container
openclaw-e2e start

# Check status
openclaw-e2e status

# Run commands inside
openclaw-e2e exec "ls -la ~/.openclaw"

# Stop and cleanup
openclaw-e2e stop
```

## Commands

### start

Creates a minimal config, starts the container, sets up directories, and copies auth profiles for Ollama cloud models.

```bash
openclaw-e2e start
```

**What it does:**
1. Fetches gateway token from 1Password
2. Creates minimal config from template (no production secrets)
3. Starts container `openclaw-dev-test` on port 18790
4. Creates required directories
5. Copies auth profiles for cloud model access

### stop

Stops and removes the test container.

```bash
openclaw-e2e stop
```

### status

Shows container status, port, and config info.

```bash
openclaw-e2e status
```

### exec \<command\>

Runs a command inside the container.

```bash
openclaw-e2e exec "ls -la ~/.openclaw"
openclaw-e2e exec "cat ~/.openclaw/openclaw.json"
```

### logs

Shows container logs.

```bash
openclaw-e2e logs
```

## Configuration

### Template Config

The skill uses a minimal template config that includes:
- Gateway mode (local)
- Ollama cloud model (`minimax-m2.5:cloud`)
- No Discord/tokens/secrets

**Location:** `templates/test-config.json`

### What's Included

- ✅ Gateway config (minimal)
- ✅ Model provider config (Ollama cloud only)
- ✅ Agent defaults

### What's Excluded

- ❌ Discord tokens/channels
- ❌ Gateway auth tokens (use env var)
- ❌ Any production credentials
- ❌ Anthropic/OpenAI configs

## Handling Secrets

### NEVER copied to container:

- Discord bot tokens
- Gateway tokens (use env var)
- Any production API keys

### Safe to copy:

- Auth profiles (`auth-profiles.json`) — contains Ollama tokens for cloud models

### Using env vars:

- Gateway token: `OPENCLAW_GATEWAY_TOKEN` (fetched from 1Password)

## Mounting Test Code

### For plugins:

```bash
docker run -v /path/to/plugin:/home/node/.openclaw/workspace/plugins/my-plugin ...
```

### For skills:

```bash
docker run -v /path/to/skills:/home/node/.openclaw/workspace/skills ...
```

**Note:** After mounting new code, restart the container:

```bash
docker restart openclaw-dev-test
```

## Troubleshooting

### Container exits immediately

Check logs:
```bash
openclaw-e2e logs
```

Common issues:
- Missing gateway token? Run `openclaw-e2e start` again
- Invalid config? Validate JSON format

### Permission denied errors

```bash
openclaw-e2e exec "mkdir -p /home/node/.openclaw/[missing-dir]"
openclaw-e2e exec "chown -R node:node /home/node/.openclaw"
```

### Config version mismatch

> Config was last written by a newer OpenClaw (2026.2.X); current version is Y.Y.Y

Use matching OpenClaw version or recreate config:
```bash
openclaw-e2e stop
openclaw-e2e start
```

### Missing auth for cloud models

Ensure auth profiles were copied:
```bash
openclaw-e2e exec "cat ~/.openclaw/agents/test/agent/auth-profiles.json"
```

## Quick Reference

| Item | Value/Command |
|------|---------------|
| Container name | `openclaw-dev-test` |
| Host port | `18790` |
| Config path | `/home/node/.openclaw/openclaw.json` |
| Gateway URL | `ws://localhost:18789` |
| Scanner URL | `http://localhost:18790/scan` |

## Examples

### Test a new plugin

```bash
# 1. Start test container
openclaw-e2e start

# 2. Mount your plugin
docker cp ./my-plugin openclaw-dev-test:/home/node/.openclaw/workspace/plugins/

# 3. Restart to load plugin
docker restart openclaw-dev-test

# 4. Check logs
openclaw-e2e logs

# 5. Test your plugin
openclaw-e2e exec "your-plugin-command"

# 6. Cleanup
openclaw-e2e stop
```

### Run API tests

```python
import requests

SCANNER_URL = "http://localhost:18790"

response = requests.post(f"{SCANNER_URL}/scan", json={
    "content": "test content",
    "features": {"prompt_guard": True},
    "scan_tier": 1
})
print(response.json())
```
