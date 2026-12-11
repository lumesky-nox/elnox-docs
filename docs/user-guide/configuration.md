# Elnox Agent Configuration

Elnox keeps settings and state in its active profile home. To find the exact file for the current profile, run `elnox config path`. Configure inference with [Model providers](../integrations/providers.md).

## Directory Structure

```text
~/.elnox/
├── config.yaml     # Settings (model, terminal, TTS, compression, etc.)
├── .env            # API keys and secrets
├── auth.json       # OAuth provider credentials
├── SOUL.md         # Primary agent identity (slot #1 in system prompt)
├── memories/       # Persistent memory (MEMORY.md, USER.md)
├── skills/         # Agent-created skills (managed via skill_manage tool)
├── cron/           # Scheduled jobs
├── sessions/       # Gateway sessions
└── logs/           # Logs (treat as private and review before sharing)
```

## Managing Configuration

```bash
elnox config              # View current configuration
elnox config edit         # Open config.yaml in your editor
elnox config get KEY      # Print a resolved value
elnox config set KEY VAL  # Set a specific value
elnox config unset KEY    # Remove a user-set value
elnox config check        # Check for missing options and stale saved selections
elnox config migrate      # Interactively add missing options

# Examples:
elnox config get model
elnox config set model anthropic/claude-opus-4
elnox config set terminal.backend docker
elnox config unset terminal.backend
```

> [!TIP]
> The `elnox config set` command automatically routes values to the right file — every `UPPER_SNAKE` name (`OPENROUTER_API_KEY`, `DISCORD_HOME_CHANNEL`, `TELEGRAM_GROUP_ALLOWED_USERS`, `ELNOX_TIMEZONE`, …) is an environment variable and is saved to `.env`, never to `config.yaml`; dotted settings go to `config.yaml`. Any other `UPPER_SNAKE` name is saved to `.env` as-is (it is exported to the process environment for plugins and skills); names on the env writer's denylist (`ELNOX_YOLO_MODE`, `PATH`, …) are refused. A known key written under the wrong prefix (`gateway.discord.foo`, where `discord.foo` is itself a known key) is refused with a did-you-mean before anything is written; pass `--force` to write it anyway. Any other unknown path under a known section (a typo such as `agent.max_turnz`, or a runtime-read key with no seeded default) is written together with a did-you-mean notice, since the schema alone cannot tell the two apart. `elnox config get` on such a path prints the value from your file together with a stderr notice that Elnox may not read it, so a leftover key cannot silently pass for a live setting.

## Configuration Precedence

Settings are resolved in this order (highest priority first):

1. **CLI arguments** — e.g., `elnox chat --model anthropic/claude-sonnet-4` (per-invocation override)
2. **`~/.elnox/config.yaml`** — the primary config file for all non-secret settings
3. **`~/.elnox/.env`** — fallback for env vars; **required** for secrets (API keys, tokens, passwords)
4. **Built-in defaults** — hardcoded safe defaults when nothing else is set

> [!NOTE]
> **Rule of Thumb**
> Secrets (API keys, bot tokens, passwords) go in `.env`. Everything else (model, terminal backend, compression settings, memory limits, toolsets) goes in `config.yaml`. When both are set, `config.yaml` wins for non-secret settings.

### Credentials written by Elnox

When Elnox itself writes a credential for a config field, the value goes to the agent's `.env` and `config.yaml` gets only a reference to it. This covers `elnox config set` on these fields, the dashboard / desktop model and auxiliary pickers, and the `elnox model` custom-endpoint and auxiliary flows:

| Field | Saved in `.env` as | `config.yaml` stores |
|---|---|---|
| `model.api_key` (`elnox config set`) | `ELNOX_MODEL_API_KEY` | `${ELNOX_MODEL_API_KEY}` |
| `model.api_key` for a custom endpoint picked in the dashboard | `ELNOX_CUSTOM_<HOST>[_<PORT>][_<PATH>]_<HASH>_API_KEY` | `${...}` |
| `auxiliary.<task>.api_key` | `AUXILIARY_<TASK>_API_KEY` | `${AUXILIARY_<TASK>_API_KEY}` |
| `delegation.api_key` | `ELNOX_DELEGATION_API_KEY` | `${ELNOX_DELEGATION_API_KEY}` |
| a new `custom_providers` entry | `ELNOX_CUSTOM_<HOST>[_<PORT>][_<PATH>]_<HASH>_API_KEY` | `key_env: <that name>` |
| `custom_providers.<N>.api_key` (`elnox config set`) | the entry's `ELNOX_CUSTOM_..._API_KEY` (an entry without a `base_url` uses its name: `ELNOX_PROVIDER_<NAME>_<HASH>_API_KEY`) | `${...}` |
| `providers.<name>.api_key` (`elnox config set`), a dashboard Custom Endpoints entry | `ELNOX_PROVIDER_<NAME>_<HASH>_API_KEY` | `${...}` |

The path segment is only added when it is something other than `/v1`. A plugin task key that is not all lowercase (`My_Task`) also gets `_<HASH>`, so it never shares a variable with `my_task`. `<HASH>` is 8 hex characters derived from the exact endpoint URL (or provider name), so endpoints whose names look alike, such as `my-host.com` and `my.host.com`, never share a variable. Elnox refuses to overwrite a variable that another endpoint in `config.yaml` already reads with a different key. A value you type as a reference (`elnox config set model.api_key '${MY_KEY}'`) is stored as you typed it. These variables are always stripped from terminal and subprocess environments, even when `env_passthrough` lists them or `inherit_credentials` is on. With a remote config backend, which does not share `.env` between hosts, values are stored as given.

A running gateway re-reads `.env` at the start of every turn, so its next message uses a newly saved key without a restart. A process that read `.env` only at startup and is not driven by gateway turns picks the key up after `/reload` or a restart; until then, an auxiliary task whose key was just saved sends the unexpanded `${VAR}` text as the key.

Inline credentials already in `config.yaml` still work and are not migrated, but they are discouraged. Prefer a credential prompt or a locally edited, protected `.env` file. Do not paste real values into commands that may be saved in shell history.

## Environment Variable Substitution

You can reference environment variables in `config.yaml` using `${VAR_NAME}` syntax:

```yaml
auxiliary:
  vision:
    api_key: ${GOOGLE_API_KEY}
    base_url: ${CUSTOM_VISION_URL}

delegation:
  api_key: ${DELEGATION_KEY}
```

Multiple references in a single value work: `url: "${HOST}:${PORT}"`. If a referenced variable is not set, the placeholder is kept verbatim (`${UNDEFINED_VAR}` stays as-is) and a warning is logged. Bare `$VAR` is not expanded.

Under a multiplexed multi-agent gateway, references in an agent's `config.yaml` resolve against **that agent's** `.env` (its secret scope), not the shared process environment — a `${MATRIX_ACCESS_TOKEN}` in agent B stays unresolved (kept verbatim, warning logged) unless B defines the variable itself. This holds wherever B's config is loaded inside the multiplexer: routed gateway turns, B's adapter startup, and B's cron jobs. Single-agent runs are unchanged. See What is isolated per agent for the full list.

A local `elnox chat` / TUI session served by the gateway resolves these references, `provider_routing` and `prefill_messages_file` when the gateway creates the session, from its agent's current `config.yaml` and `.env`. Edits to them apply to the next new session without a gateway restart, and open sessions keep their creation-time values. A gateway restart doesn't re-read them either: a session restored after a restart keeps the routing and prefill path stored with it, and reads the prefill file's contents again, from that stored path, the first time it needs them. On the agent the gateway was launched with, a variable you remove from `.env` still resolves to the value loaded at gateway start, because a miss falls back to the process environment; restart the gateway to drop it.

Cursor-style SecretRef syntax is also accepted: `${env:VAR_NAME}` resolves exactly like `${VAR_NAME}` (the `env:` prefix is stripped), so MCP or provider snippets copied from Cursor / Claude configs work unchanged in both `config.yaml` and the `mcp_servers` block. Other SecretRef sources (`${file:...}`, `${vault:...}`, `${bitwarden:...}`) are **not** resolved inline — external secret backends inject their values into the environment at startup via the `secrets:` block, so reference them as `${env:NAME}` instead; unknown prefixes warn once and stay verbatim.

For AI provider setup (OpenRouter, Anthropic, custom endpoints, self-hosted LLMs, fallback models, etc.), see [AI Providers](../integrations/providers.md).

## Memory Configuration

```yaml
memory:
  memory_enabled: true
  user_profile_enabled: true
  memory_char_limit: 2200   # ~800 tokens
  user_char_limit: 1375     # ~500 tokens
  write_approval: false     # true = require approval for memory-tool writes
```

With `memory.write_approval: true`, writes made through the `memory` tool need your approval before they land: interactive CLI turns prompt inline; messaging sessions and the background self-improvement review stage the write for `/memory pending` → `/memory approve <id>` / `/memory reject <id>` review. Toggle at runtime with `/memory approval on|off`. See [Controlling memory writes](./features/memory.md#controlling-memory-writes-write_approval).
