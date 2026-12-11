# Slash commands

Type `/` in chat to see commands available on that surface. Elnox’s interactive CLI and supported messaging surfaces draw from a shared command registry, but not every command appears everywhere. See [CLI commands](cli-commands.md) for commands run from your terminal.

## Sessions

| Command | Description |
|---|---|
| `/new [name]` (alias: `/reset`) | Start a fresh session. Supply a name to help find it later. |
| `/history` | Show conversation history (respects `/timestamps`) |
| `/title` | Set a title for the current session (usage: /title My Session Name) |
| `/resume [name\|id\|number]` | The one way back into an earlier conversation. Bare `/resume` lists recent sessions (classic CLI: a numbered table, then type a number; TUI: the session switcher overlay); `/resume <name, id or number>` switches to it. In the TUI, `/resume new` starts another live session immediately. In the classic CLI this is refused while a turn is running — the CLI shares one agent across sessions, so switching mid-turn would file the rest of the running turn under the other session. |
| `/compress [here [N] \| focus topic]` | Manually compress conversation context (flush memories + summarize). `/compress here [N]` summarizes everything except the most recent N exchanges (default 2), kept verbatim — pick your own compression boundary. A focus topic narrows what a full summary preserves. |
| `/quit` | Exit the CLI (also: `/exit`). |

## Configuration and usage

| Command | Description |
|---|---|
| `/config` | Show current configuration |
| `/model [model-name]` | Show or change the current model. Supports: `/model claude-sonnet-4`, `/model provider:model` (switch providers), `/model custom:model` (custom endpoint), `/model custom:name:model` (named custom provider), `/model custom` (auto-detect from endpoint), OpenRouter account presets (`/model @preset/<slug>` or `/model <model>@preset/<slug>` — presets are account-scoped, so they skip the public model-listing check), and user-defined aliases (`/model fav`, `/model grok` — see [Custom model aliases](#custom-model-aliases)). Flags: `--global` persists the change to config.yaml; `--session` forces session-only; `--once` applies to the next turn only; `--refresh` re-fetches the provider's model list; `--provider <name>` switches backend (session-only unless `--global`); `--reasoning <level>` sets the reasoning effort (`none`, `minimal` … `ultra`) in the same step and with the same scope as the pick; `/model --runtime [auto\|codex_app_server\|on\|off]` toggles the optional Codex app-server runtime for OpenAI/Codex models and named custom providers that are also defined in `~/.codex/config.toml`: `auto` (default) uses Elnox' standard chat completions; `codex_app_server` hands eligible turns to a `codex app-server` subprocess for native shell, apply_patch, ChatGPT subscription auth, and migrated Codex plugins. Effective on next session. `/model reset` (no flags) drops this session's pick and goes back to `config.yaml`'s model without losing the conversation. A plain `/model <name>` is session-only unless `model.persist_switch_by_default: true` is set — except when no `model.default`/`model.provider` is configured yet, in which case the first pick persists so the agent gets a real default. The same rule governs the desktop composer picker. **Interactive picker:** running `/model` with no arguments opens the provider→model picker; on the model list you can **type to fuzzy-filter** the models (e.g. type `grok` to narrow to matching models), Backspace to trim the filter, Esc to clear it (or close the picker). Selection always resolves to one concrete model — the filter only narrows the list, it never guesses. After the model, a third step offers the reasoning effort for that model (or **Keep current effort**); it is skipped when the catalog says the route has no reasoning control. **Note:** `/model` can only switch between already-configured providers. To add a new provider, exit the session and run `elnox model` from your terminal. **Cost note:** switching models mid-conversation resets the prompt cache — the cache key includes the model, so your next turn re-reads the entire conversation at full input price instead of the ~75%-discounted cached rate. Expected and unavoidable, but worth knowing on long sessions. |
| `/personality` | Set a predefined personality. `/personality none` (or `default` / `neutral`) clears the overlay and returns to base behavior. |
| `/profile` | Show active agent name and home directory |
| `/usage` | Show token and usage details available for the session. |

## Tools and memory

| Command | Description |
|---|---|
| `/toolsets` | List available toolsets |
| `/memory [pending\|approve\|reject\|approval]` | Review pending memory writes staged by the write-approval gate (`memory.write_approval`) and toggle the gate. See [Controlling memory writes](../user-guide/features/memory.md#controlling-memory-writes-write_approval). |
