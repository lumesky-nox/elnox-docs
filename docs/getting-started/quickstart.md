# Elnox quickstart

Start here if you already have a working Elnox checkout or installation. This guide does not provide an installer or updater.

## Choose a provider

Run `elnox model` and follow its setup prompts. Use the [model providers guide](../integrations/providers.md) for API-key, Codex, or custom endpoint setup. For an isolated [agent profile](../user-guide/profiles.md), use `elnox -p <name> model` instead.

## Start a chat

Run `elnox chat`, send a simple prompt, and check that the selected model replies. From a new terminal, `elnox chat --continue` resumes the newest matching session in the current workspace. See [Sessions](../user-guide/sessions.md) for other ways to reopen a chat.

## If something does not work

Check that you selected the intended profile and provider. `elnox config path` shows the active config file. `elnox doctor` can help diagnose problems; it may perform network checks. See [Configuration](../user-guide/configuration.md), [CLI commands](../reference/cli-commands.md), and [Session storage recovery](../user-guide/session-storage-recovery.md).
