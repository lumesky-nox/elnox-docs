# MCP (Model Context Protocol)

This guide covers native MCP client setup. For settings and OAuth behavior, see the [MCP configuration reference](../../reference/mcp-config-reference.md).

Python dependency commands on this page use a
PM-prepared source checkout.
After a dependency change, reactivate the checkout and restart Elnox.

MCP lets Elnox Agent connect to external tool servers so the agent can use tools that live outside Elnox itself — GitHub, databases, file systems, browser stacks, internal APIs, and more.

If you have ever wanted Elnox to use a tool that already exists somewhere else, MCP is usually the cleanest way to do it.

> [!TIP]
> **Coming from Claude Code?**
> The `mcpServers` block in your `~/.claude.json` maps to `mcp_servers` in Elnox' `config.yaml` — and `elnox import-agent claude-code` (from the `agent-importers` plugin) migrates it, along with skills and instructions. See Import from Other Agents.

## What MCP gives you

- Access to external tool ecosystems without writing a native Elnox tool first
- Local stdio servers and remote HTTP MCP servers in the same config
- Automatic tool discovery and registration at startup
- Utility wrappers for MCP resources and prompts when supported by the server
- Per-server filtering so you can expose only the MCP tools you actually want Elnox to see

## Quick start

1. Use a prepared Elnox installation and a trusted MCP server. The example below uses `npx`, which can download and execute a package. Review the package or substitute a locally installed server you trust.

2. Add an MCP server to `~/.elnox/config.yaml`:

```yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"]
```

3. Start Elnox:

```bash
elnox chat
```

4. Ask Elnox to use the MCP-backed capability.

For example:

```text
List the files in /home/user/projects and summarize the repo structure.
```

Elnox will discover the MCP server's tools and use them like any other tool.

## Adding a server from the command line

`elnox mcp add` connects to a server, lists its tools, lets you pick which
ones the agent sees, and saves the result to `config.yaml`:

```bash
elnox mcp add deepwiki --url https://mcp.deepwiki.com/mcp             # remote, no auth
elnox mcp add linear --url https://mcp.linear.app/mcp --auth oauth    # remote, browser OAuth
elnox mcp add filesystem --command npx --args -y @modelcontextprotocol/server-filesystem /home/user/projects
```

With `--auth oauth`, Elnox runs the OAuth sign-in before it lists the tools. The [OAuth reference](../../reference/mcp-config-reference.md#oauth-21-authentication) describes the supported settings.
Otherwise an HTTP server asks whether it needs authentication; yes prompts for
a bearer token, stored in `~/.elnox/.env` as `MCP_<NAME>_API_KEY` with only a
`${VAR}` reference in `config.yaml`. `--env
KEY=VALUE` passes environment variables to a stdio server, and `--args` must
come last.

If the server cannot be reached, Elnox offers to save it disabled so you can
fix the problem and run `elnox mcp test <name>` later. Start a new session,
or run `/reload mcp`, to load a newly added server into a running session.

Once a server is configured you can also ask in chat to enable it or to
authorize it again. The agent calls `manage_connections` with an `mcp: true`
target. For an OAuth server a setup card appears in the desktop app (a
dialog), the terminal UI (`elnox --tui`, a callout above the composer) and
the classic CLI (a panel). The card shows the authorization link; Elnox never
opens the browser by itself: click **Open in browser** on the desktop, or
press Enter in the terminal. Over SSH the card tells you how to reach the
callback port or paste the redirected URL. In messaging apps there is no card;
the agent relays the link.

> [!NOTE]
> **The MCP catalog was removed**
> Earlier releases shipped a catalog of reviewed MCP servers, installed with
> `elnox mcp install <name>`. Servers you installed that way are ordinary
> `mcp_servers` entries in `config.yaml` and keep working unchanged.
> `elnox mcp install`, `elnox mcp catalog` and `elnox mcp picker` now only
> print the `elnox mcp add` command to use instead.

### Tool selection

After the connection succeeds, Elnox lists every tool the server exposes and
asks `Enable all N tools? [Y/n/select]`. `select` opens a checklist:

```
Select tools for 'linear' (SPACE toggle, ENTER confirm)
  [x] find_issues       Find issues matching a query
  [x] get_issue         Get a single issue
  [x] create_issue      Create a new issue
  [ ] delete_workspace  Delete a Linear workspace
  ...
```

Submit the checklist with ENTER. The checked tools are saved in
`mcp_servers.<name>.tools.include`, even if every box is checked. Answer `Y`
at the initial prompt instead to leave the filter unset. For servers with very
large surfaces, edit `mcp_servers.<name>.tools.exclude` in `config.yaml`
instead: a block-list of names and glob patterns keeps tools the server adds
later enabled.

### Updating tool selection later

```bash
elnox mcp configure linear
```

Reopens the same checklist with your current selection pre-checked. Use this
when you want more tools enabled, or when the server has added new tools that
you want to opt into.

### Runtime `${ENV_VAR}` substitution

Inside a server's `command`, `args`, `url` and `headers`, `${VAR}`
placeholders are resolved at server-connect time from environment variables
(which include everything in `~/.elnox/.env`). Use this to keep a secret out
of `config.yaml`, or to reference a value configured elsewhere, e.g.
`${HOME}/foo` or `${MY_PROVIDER_TOKEN}`.

Cursor-style context variables are also substituted (case-sensitive):
`${userHome}` (home directory), `${workspaceFolder}` (session workspace
root), `${workspaceFolderBasename}`, and `${pathSeparator}` / `${/}`
(the OS path separator). See the
[MCP config reference](../../reference/mcp-config-reference.md) for details.

### n8n's official MCP server

n8n's official MCP server connects directly to your n8n Cloud or self-hosted
instance over HTTP with browser OAuth. No local bridge or n8n API key is
required.

1. Ask an owner or admin to enable **Settings > Instance-level MCP** in n8n.
2. Open **Connect** and copy the full **Server URL** ending in
   `/mcp-server/http`, not the editor URL. Older versions show the endpoint
   directly on the MCP settings page.
3. Add it with that URL:

   ```bash
   elnox mcp add n8n-official --url https://your-instance.app.n8n.cloud/mcp-server/http --auth oauth
   ```

4. Complete browser OAuth. If needed, run `elnox mcp login n8n-official` or use
   **Authorize** on the configured server in Desktop or the dashboard.
5. Review tools with `elnox mcp configure n8n-official`, then start a new session or
   use `/reload mcp`.

The Elnox backend must be able to reach the URL. n8n controls permissions
and workflow exposure; some tools modify or run workflows. See
[n8n's connection guide](https://docs.n8n.io/connect/connect-to-n8n-mcp-server/).

Existing installations of the retired third-party `n8n` bridge keep their
`mcp_servers` configuration, credentials, installed files and selected tools,
and continue to load as configured MCP servers. Nothing migrates them to
n8n's official server.

### Servers that need your own OAuth app (no DCR)

Some vendors run their remote MCP behind OAuth but do **not** offer Dynamic
Client Registration — every client must be an app the user pre-registers in
the vendor's developer console. Asana's V2 server
(`https://mcp.asana.com/v2/mcp`) is one example: the retired V1
`https://mcp.asana.com/sse` server accepted any client; V2 does not.

Register an app in the vendor's console, put its Client ID and Client secret
in the agent's `~/.elnox/.env` (for example `ASANA_CLIENT_ID` and
`ASANA_CLIENT_SECRET`), and reference them from `config.yaml`:

```yaml
mcp_servers:
  asana:
    url: https://mcp.asana.com/v2/mcp
    auth: oauth
    oauth:
      client_id: "${ASANA_CLIENT_ID}"
      client_secret: "${ASANA_CLIENT_SECRET}"
      redirect_host: localhost      # the vendor matches the redirect URL exactly
      redirect_port: 27890          # register http://localhost:27890/callback on the app
```

Then run `elnox mcp login <name>` and restart (or `/reload mcp`) the session
or gateway that should expose the tools. The dashboard / Desktop **Authorize**
button works too: because the client is pre-registered with a pinned
`redirect_port`, Elnox keeps the registered loopback callback
(`http://localhost:27890/callback`) instead of the dashboard's own callback
URL — so the browser you approve in must run on the same machine as the Elnox
process. For a remote host, use `elnox mcp login` over SSH port-forwarding.

### GitHub

Elnox's bundled `github/*` skills driving the `gh` CLI are the GitHub
integration: GitHub's hosted MCP requires each client to bring its own OAuth
app (generic dynamic client registration is rejected). On Desktop, GitHub
mentions offer the `github-auth` skill when `gh` isn't signed in yet.

## Two kinds of MCP servers

### Stdio servers

Stdio servers run as local subprocesses and talk over stdin/stdout.

```yaml
mcp_servers:
  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "***"
```

Use stdio servers when:
- the server is installed locally
- you want low-latency access to local resources
- you are following MCP server docs that show `command`, `args`, and `env`

### HTTP servers

HTTP MCP servers are remote endpoints Elnox connects to directly.

```yaml
mcp_servers:
  remote_api:
    url: "https://mcp.example.com/mcp"
    headers:
      Authorization: "Bearer ***"
```

Use HTTP servers when:
- the MCP server is hosted elsewhere
- your organization exposes internal MCP endpoints
- you do not want Elnox spawning a local subprocess for that integration

HTTP and SSE servers honor the standard proxy settings: `HTTPS_PROXY` / `HTTP_PROXY` / `ALL_PROXY` (a `socks://` alias is normalized to `socks5://`, and a value without a scheme such as `proxy.corp:3128` is read as `http://proxy.corp:3128`, as `curl` reads it), then the OS proxy (Windows registry, macOS system settings), with `NO_PROXY` hosts — including CIDR ranges and `*.example.com` patterns — connecting directly.

### OAuth-authenticated HTTP servers

Most hosted MCP servers (Cloudflare, Linear, Sentry, Atlassian, Asana, Figma, Stripe, …) require OAuth 2.1 instead of a static bearer token. Set `auth: oauth` and Elnox handles discovery, client identification, PKCE, token exchange, refresh, and step-up auth via the MCP Python SDK.

Elnox identifies itself with a [Client ID Metadata Document](../../reference/mcp-config-reference.md#client-identification-cimd-and-dcr) on servers that support one, and falls back to Dynamic Client Registration on those that don't. Both are automatic; there is nothing to configure.

## Basic configuration reference

Elnox reads MCP config from `~/.elnox/config.yaml` under `mcp_servers`.

### Common keys

| Key | Type | Meaning |
|---|---|---|
| `command` | string | Executable for a stdio MCP server |
| `args` | list | Arguments for the stdio server |
| `env` | mapping | Environment variables passed to the stdio server |
| `cwd` | string | Working directory for the stdio server process. Default: the session working directory when one is pinned (ACP/gateway sessions, `terminal.cwd`), else the Elnox process directory |
| `url` | string | HTTP MCP endpoint |
| `headers` | mapping | HTTP headers for remote servers |
| `client_cert` | string \| list | Client certificate for mTLS — a combined PEM path, or `[cert, key]` / `[cert, key, password]` |
| `client_key` | string | Client private-key PEM path (when separate from `client_cert`) |
| `identity_header` | mapping | Optional per-user identity header for HTTP/SSE servers — `{name, value_from: static\|profile, value}` |
| `timeout` | number | Tool call timeout |
| `connect_timeout` | number | Initial connection timeout (also bounds the MCP `initialize` handshake) |
| `lazy` | bool | If `true`, register the server's tools from the schema cache at startup and only start/connect it on the first tool call (default `false`). Needs one prior live connect to fill the cache. |
| `idle_timeout_seconds` | number | Recycle a stdio server after this many seconds without a tool call (`0` = never, default). The server restarts transparently on the next tool call. |
| `max_lifetime_seconds` | number | Recycle a stdio server after this total age (`0` = never, default). Restarts transparently on next use. |
| `enabled` | bool | If `false`, Elnox skips the server entirely |
| `supports_parallel_tool_calls` | bool | If `true`, tools from this server may run concurrently |
| `events` | bool | If `true`, register the experimental MCP events tools for this server (default `false`). See MCP Events |
| `single_instance` | bool | If `true`, this stdio server must have exactly one live child system-wide (a single-writer datastore). A second Elnox context that finds the resource already held parks quietly — no timed self-probe — and is revived by an explicit reconnect (`/reload mcp` or `elnox mcp` refresh) once the owning instance exits. |
| `tools` | mapping | Per-server tool filtering and utility policy |

### Minimal stdio example

```yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
```

### Recycling memory-heavy stdio servers

Browser-based MCP servers (e.g. `@playwright/mcp`) keep a full Chromium
resident after their first tool call — hundreds of MB that never get
released. Opt in to automatic recycling and the server is torn down after
the idle/lifetime limit, then restarted transparently the next time one of
its tools is called (its tools stay registered the whole time):

```yaml
mcp_servers:
  playwright:
    command: "npx"
    args: ["-y", "@playwright/mcp@latest", "--headless"]
    idle_timeout_seconds: 900     # recycle after 15 min without a tool call
    max_lifetime_seconds: 86400   # and at least once a day regardless
```

### Minimal HTTP example

```yaml
mcp_servers:
  company_api:
    url: "https://mcp.internal.example.com"
    headers:
      Authorization: "Bearer ***"
```

## Security model

### Stdio env filtering

For stdio servers, Elnox does not blindly pass your full shell environment.

Only explicitly configured `env` plus a safe baseline are passed through. This reduces accidental secret leakage.

### Config-level exposure control

The new filtering support is also a security control:
- disable dangerous tools you do not want the model to see
- expose only a minimal whitelist for a sensitive server
- disable resource/prompt wrappers when you do not want that surface exposed
