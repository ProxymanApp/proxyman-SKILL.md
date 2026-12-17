---
name: "proxyman-mcp-setup"
description: "Connect an AI coding agent to Proxyman MCP. Use when Proxyman is installed but the agent cannot see tools, or when configuring Codex, Claude, Cursor, VS Code, or Copilot and troubleshooting bridge, handshake, or tool-discovery errors."
---

# Proxyman MCP Setup

Configure an agent to talk to Proxyman MCP through Proxyman's bundled stdio bridge.

## Operating Rules

1. This skill is shell-first. MCP tools may not be connected yet.
2. Do not use API-key or direct HTTP MCP configuration. Proxyman MCP uses a local stdio bridge executable.
3. Windowed use needs Proxyman running with Settings > MCP enabled. On supported macOS builds, headless bridge startup can launch it without that switch; `proxyman-cli mcp off` must not lock MCP. Discover availability before promising headless support.
4. Preserve existing MCP server entries in agent config files. Add or update only the `proxyman` entry.
5. Prefer the exact command shown in Proxyman Settings > MCP when the app exposes one.

## Mental Model

Proxyman MCP has two local pieces:

1. The AI agent launches Proxyman's bundled `mcp-server` executable over stdio.
2. The bridge reads `mcp-handshake.json` from Proxyman's app data folder.
3. The bridge forwards tool calls to the running app at `http://127.0.0.1:<ephemeral-port>/mcp` with a bearer token from the handshake file.
4. The bridge belongs to one client session and exits when the client's stdin reaches EOF. The MCP client should launch it again for the next session.

Do not hardcode the HTTP port or token. The app regenerates them.

Common handshake locations:

| Platform/build | Handshake folder |
|----------------|------------------|
| macOS native app | Proxyman Application Support bundle folder, including regular and Setapp bundle IDs |
| Windows Electron app | `%APPDATA%\Proxyman` |
| Linux Electron app | `${XDG_CONFIG_HOME:-$HOME/.config}/Proxyman` |

Do not edit the handshake file. If it is missing or stale, restart Proxyman and re-enable Settings > MCP.

## Step 1: Verify Proxyman Is Installed

### macOS

```bash
if [ -d "/Applications/Proxyman.app" ]; then
  echo "INSTALLED: /Applications/Proxyman.app"
elif mdfind 'kMDItemCFBundleIdentifier == "com.proxyman.NSProxy"' | grep -q "Proxyman.app"; then
  mdfind 'kMDItemCFBundleIdentifier == "com.proxyman.NSProxy"'
else
  echo "NOT_INSTALLED"
fi
```

### Windows (PowerShell)

```powershell
$installed = Get-ItemProperty `
  "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*",
  "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*",
  "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" `
  -ErrorAction SilentlyContinue |
  Where-Object { $_.DisplayName -like "*Proxyman*" }
if ($installed) { "INSTALLED" } else { "NOT_INSTALLED" }
```

### Linux

```bash
if command -v proxyman >/dev/null 2>&1 || ls "$HOME"/Downloads/Proxyman*.AppImage "$HOME"/Downloads/proxyman*.AppImage >/dev/null 2>&1; then
  echo "INSTALLED"
else
  echo "NOT_INSTALLED"
fi
```

If Proxyman is not installed, stop and use `proxyman-download-setup`.

## Step 2: Launch Proxyman And Enable MCP

### macOS

For windowed use, launch Proxyman and wait for its MCP status before verification:

```bash
open -a "Proxyman"
```

For a no-window request on supported macOS builds (public headless support: 26.6.0+), first read `docs://automation/headless` if exposed, otherwise the official [Headless Mode](https://proxyman.com/docs/mcp/headless.md) page. Configure the verified bridge path with `args: ["--headless"]` (Codex TOML: `args = ["--headless"]`). The first tool needing the app starts it; `open_proxyman` accepts `headless: true` and defaults to true with that bridge flag, false otherwise.

Discover live tools first. `open_proxyman` waits for MCP but its `proxy_listening` / `proxy_error` must still be checked. Already-windowed apps are reused, not hidden; `headless: false` shows a headless instance's window. A bridge-started instance quits when unused by all MCP sessions unless its window was opened. A separately shell-started instance has its own lifetime.

Without a usable bridge launch tool, use the installed app binary `/Applications/Proxyman.app/Contents/MacOS/Proxyman --headless` only after verifying its path and user approval, or use the GUI. Do not pass headless arguments via `open -a` to an already running app.

Headless startup records without changing the system proxy. Default allow-all access can expose the listening proxy to the LAN; inspect `get_settings` and agree on access scope before capture. No-UI does not approve macOS prompts: relay any `nextStep`, obtain user action for trust/Helper Tool/Network Extension, and verify status afterward. No-dialog `install_certificate` mode `generate_only` is untrusted and still needs authorized client-specific trust.

### Windows (PowerShell)

```powershell
$candidates = @(
  "$env:LOCALAPPDATA\Programs\Proxyman\Proxyman.exe",
  "C:\Program Files\Proxyman\Proxyman.exe",
  "C:\Program Files (x86)\Proxyman\Proxyman.exe"
)
$proxymanExe = $candidates | Where-Object { Test-Path $_ } | Select-Object -First 1
if ($proxymanExe) { Start-Process $proxymanExe; Start-Sleep 10 }
```

### Linux

```bash
if command -v proxyman >/dev/null 2>&1; then
  nohup proxyman >/dev/null 2>&1 &
else
  nohup "$HOME/Downloads/Proxyman.AppImage" >/dev/null 2>&1 &
fi
sleep 10
```

For windowed use, ask the user to enable Settings > MCP > MCP Server if needed. For headless use the switch need not be on, but a CLI/organization `mcp off` lock must be resolved with authorization. Inspect `get_license_status` when available rather than assuming an activation requirement.

If a bundled `proxyman-cli` is already available, it can persist the same state even while Proxyman is closed. Read `proxyman-cli mcp --help` from that installed build, then use its `mcp on` action only when the user asked to enable MCP. Launch Proxyman afterward before expecting operational MCP calls. Use `proxyman-cli` skill for executable discovery and exact syntax; do not guess flags from this setup guide.

Keep "Redact Sensitive Data Before Sending to AI" enabled unless the user explicitly wants raw headers, cookies, query strings, or bodies sent to the agent.

On Linux AppImage builds, launching Proxyman lets the app copy the packaged MCP bridge into a stable config path and mark it executable. If the bridge path below is missing, enable MCP in Settings, restart Proxyman, and check again.

## Step 3: Resolve The Bridge Executable

### macOS

Regular build:

```bash
BRIDGE_PATH="/Applications/Proxyman.app/Contents/MacOS/mcp-server"
test -x "$BRIDGE_PATH" && echo "$BRIDGE_PATH"
```

If the regular path is missing, search installed Proxyman apps:

```bash
mdfind 'kMDItemCFBundleIdentifier == "com.proxyman.NSProxy" || kMDItemCFBundleIdentifier == "com.proxyman.NSProxy-setapp"' |
while read -r app; do
  candidate="$app/Contents/MacOS/mcp-server"
  [ -x "$candidate" ] && echo "$candidate"
done
```

### Windows (PowerShell)

The Windows Electron app copies `mcp-server.exe` beside `Proxyman.exe`. If no bridge is found, use the exact command from Proxyman Settings > MCP.

```powershell
$exeCandidates = @(
  "$env:LOCALAPPDATA\Programs\Proxyman\Proxyman.exe",
  "C:\Program Files\Proxyman\Proxyman.exe",
  "C:\Program Files (x86)\Proxyman\Proxyman.exe"
)
$proxymanExe = $exeCandidates | Where-Object { Test-Path $_ } | Select-Object -First 1

$bridgeCandidates = @()
if ($proxymanExe) {
  $bridgeCandidates += Join-Path (Split-Path $proxymanExe -Parent) "mcp-server.exe"
}
$bridgeCandidates += @(
  "$env:LOCALAPPDATA\Programs\Proxyman\mcp-server.exe",
  "C:\Program Files\Proxyman\mcp-server.exe",
  "C:\Program Files (x86)\Proxyman\mcp-server.exe"
)

$bridge = $bridgeCandidates | Where-Object { Test-Path $_ } | Select-Object -First 1
if ($bridge) { $bridge } else { "NOT_FOUND: copy the path from Proxyman Settings > MCP" }
```

### Linux

The packaged Linux AppImage copies `mcp-server` into Proxyman's config folder after launch. Prefer that stable copied path.

```bash
CONFIG_HOME="${XDG_CONFIG_HOME:-$HOME/.config}"
BRIDGE_PATH="$CONFIG_HOME/Proxyman/bin/mcp-server"

if [ -x "$BRIDGE_PATH" ]; then
  echo "$BRIDGE_PATH"
else
  echo "NOT_FOUND: launch Proxyman, enable Settings > MCP, restart Proxyman, or copy the path from Settings > MCP"
fi
```

Set `BRIDGE_PATH` to the chosen executable path. It must be the stdio bridge, not the Proxyman app binary.

## Step 4: Detect The Agent Config

Use environment variables first, then parent process, then filesystem markers.

```bash
[ -n "$OPENAI_CODEX" ] && echo "codex"
[ -n "$CLAUDE_CODE_ENTRYPOINT" ] && echo "claude-code"
[ -n "$CURSOR_TRACE_ID" ] || [ "$TERM_PROGRAM" = "cursor" ] && echo "cursor"
[ -n "$VSCODE_PID" ] || [ "$TERM_PROGRAM" = "vscode" ] && echo "vscode"
[ -n "$GITHUB_COPILOT_CLI" ] && echo "copilot-cli"
```

Fallback markers:

```bash
test -d "$HOME/.codex" && echo "codex"
test -d "$HOME/.claude" && echo "claude-code"
test -d "$HOME/.cursor" && echo "cursor"
test -d ".vscode" && echo "vscode"
test -f "$HOME/.copilot/mcp-config.json" && echo "copilot-cli"
test -f "$HOME/Library/Application Support/Claude/claude_desktop_config.json" && echo "claude-desktop"
```

If multiple agents are detected, ask the user which agent they want to configure.

## Step 5: Add The MCP Server

### Codex CLI

Preferred command:

```bash
codex mcp add proxyman -- "$BRIDGE_PATH"
```

Equivalent TOML:

```toml
[mcp_servers.proxyman]
enabled = true
command = "BRIDGE_PATH"
args = []
```

Config file: `~/.codex/config.toml`.

### Claude Code

```bash
claude mcp add proxyman --transport stdio -- "$BRIDGE_PATH"
```

Config file: `~/.claude.json`.

### Claude Desktop

Config file:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Server entry:

```json
{
  "mcpServers": {
    "proxyman": {
      "command": "BRIDGE_PATH",
      "args": [],
      "env": {}
    }
  }
}
```

### Cursor

Config file: `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "proxyman": {
      "command": "BRIDGE_PATH",
      "args": [],
      "env": {}
    }
  }
}
```

### VS Code / GitHub Copilot

Config file:

- macOS: `~/Library/Application Support/Code/User/mcp.json` or workspace `.vscode/mcp.json`
- Linux: `~/.config/Code/User/mcp.json` or workspace `.vscode/mcp.json`
- Windows: `%APPDATA%\Code\User\mcp.json` or workspace `.vscode\mcp.json`

```json
{
  "servers": {
    "proxyman": {
      "command": "BRIDGE_PATH",
      "args": [],
      "env": {}
    }
  }
}
```

### GitHub Copilot CLI

Config file: `~/.copilot/mcp-config.json`.

```json
{
  "mcpServers": {
    "proxyman": {
      "command": "BRIDGE_PATH",
      "args": [],
      "env": {},
      "tools": ["*"]
    }
  }
}
```

When editing JSON or TOML config manually, parse and merge with a real parser when possible. Never replace unrelated `mcpServers` or `servers` entries.

## Step 6: Verify

Restart or reload the agent after changing config.

Verification sequence:

1. Confirm Proxyman is running, or the authorized headless bridge starts it.
2. Confirm windowed Settings > MCP shows the server running, or headless MCP responds without an organization lock.
3. Ask the agent to list MCP tools/resources/prompts if it supports discovery.
4. Call `get_version`.
5. Call `get_proxy_status`.

Successful setup means the agent can see Proxyman tools and `get_version` returns a Proxyman app/bridge response.

Tool availability can vary by platform and build. Treat the live tool list as authoritative. In particular, macOS system proxy control, Apple Terminal/iTerm/Ghostty injection, `.app` Electron injection, and bridge app-control tools are macOS-oriented; do not offer them on Windows or Linux unless that server exposes an applicable schema.

## Troubleshooting

### Free MCP Allowance

Discover read-only `get_license_status`: it returns `mcp_free_tool_calls` (`limit`, `used`, `remaining`) on Free and does not consume the allowance. Pro has no MCP call limit. Low allowance appears as a Free notice; exhaustion is an explicit limit error, not missing-tool/handshake failure. Tell the user; never restart/quit to reset it or activate without authorization. `quit_proxyman` is refused at the limit, and bridge-started headless counts continue across instances used within the last hour. Use `proxyman-license-management` for account actions. If the lookup tool is absent, report the unavailable quota rather than inventing a number.

| Error | Meaning | Action |
|-------|---------|--------|
| `Proxyman is not running or MCP server not started` | Bridge cannot find `mcp-handshake.json`. | Launch Proxyman and enable Settings > MCP. |
| `Invalid handshake file` | Token or port is stale. | Restart Proxyman, then reload the agent. |
| `Cannot connect to Proxyman` | App is closed or MCP server stopped. | Open Proxyman and confirm MCP status. |
| Linux bridge path is missing | The AppImage has not prepared `mcp-server` in the config folder yet. | Launch Proxyman, enable Settings > MCP, restart Proxyman, then check `${XDG_CONFIG_HOME:-$HOME/.config}/Proxyman/bin/mcp-server`. |
| Agent has no Proxyman tools | Config path is wrong or agent was not reloaded. | Re-check `BRIDGE_PATH`, config file, and restart the agent. |
| User sees no traffic after setup | MCP is connected but target capture is not configured. | Use `proxyman-https-capture`, then inspect with `proxyman-traffic-debugging`. |

## Next Step

Once `get_version` and `get_proxy_status` work:

- use `proxyman-traffic-debugging` for the complete MCP operation surface;
- use `proxyman-https-capture` for device, emulator, browser, runtime, and framework routing/trust setup;
- use `proxyman-debugging-tools` for current official feature documentation;
- use `proxyman-cli` for version-matched shell automation.
