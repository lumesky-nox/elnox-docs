# Security

Keep approvals enabled, grant the agent only the tools and accounts it needs, and avoid exposing user data in diagnostic reports. See [Webapp authentication](../webapp-auth.md#one-owner-per-elnox) before giving another person access.

## Dangerous Command Approval

Where the active backend and approval policy enforce command checks, Elnox checks for known risky patterns. Keep approval controls enabled; they are not a sandbox.

### Approval Modes

The approval system supports three modes, configured via `approvals.mode` in `~/.elnox/config.yaml`:

```yaml
approvals:
  mode: smart                     # smart | manual | off
  timeout: 300                    # seconds to wait for user response (default: 300)
  cron_mode: deny                 # deny | approve — what cron jobs do when they hit a dangerous command
  single_query_mode: deny         # deny | approve — what single-query (-q) sessions do on a dangerous command
  unattended_mode: deny           # deny | approve — what webhook/API sessions and turns Elnox starts itself do on a dangerous command
  mcp_reload_confirm: true        # /reload mcp asks before invalidating the MCP tool cache
  destructive_slash_confirm: true # /clear, /new, /reset, /undo prompt before discarding state
```

## TLS certificate trust

Elnox initializes the platform verifier through `truststore`. Windows uses
its certificate store, macOS uses its system trust services, and Linux uses
the OpenSSL system trust paths. If initialization fails, Elnox logs the
failure and falls back to OpenSSL defaults.

For a corporate TLS proxy, install its root through your organization's
operating-system trust procedure. Elnox' provider resolver no longer selects
trust through `ELNOX_CA_BUNDLE` or the old CA-environment-variable ladder.
Sandboxed subprocesses can have their own separate CA configuration.

A custom provider can declare `ssl_ca_cert` for its endpoint. That bundle
replaces platform trust for chat, model metadata, and model catalog probes.
A missing file produces a warning and falls back to platform trust.
`ssl_verify: false` disables certificate verification and is unsafe for
untrusted networks. Do not use it as a permanent fix for a missing corporate root.

Provider HTTP clients keep proxy configuration separate from certificate
selection. A stale ambient CA-file path cannot prevent those clients from
starting. PM index credentials are sent only to their exact HTTPS origin;

## Credentials and MCP

Keep secret values out of configuration examples and source control. Scope API keys to the service and server that need them. Review the command or URL before adding an [MCP server](features/mcp.md), and enable only the tools you intend to use.
