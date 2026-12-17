---
name: "proxyman-app-settings"
description: "Inspect, explain, audit, and safely change Proxyman macOS App Settings. Use when a user asks where a preference lives, what it does, why it is locked or ineffective, or requests a settings change or review. Do not use for individual debugging-tool rules."
---

# Proxyman App Settings

Guide the current Proxyman macOS Settings window without treating every preference as an MCP or CLI operation.

## Select The Relevant Reference

- Read [General, Appearance, and Privacy](references/general-appearance-privacy.md) for certificates, proxy port/startup behavior, layout, theme/editor display, analytics, or crash reporting.
- Read [Workspace, Tools, and Integrations](references/workspace-tools-integrations.md) for Team Workspace, Map Local/Scripting defaults, copy/export preferences, GitHub Gist, Products, or MCP.
- Read [Advanced](references/advanced.md) for the Proxy Helper Tool, time format, window/resource behavior, update notifications, proxy restoration, or app language.

Read more than one reference only when the request spans those tabs.

## Establish The Actual UI

This skill's bundled catalog is a reviewed macOS snapshot. Before giving exact current instructions:

1. Identify the installed Proxyman version, distribution, and platform when available.
2. Discover the live MCP tools. When available, use read-only `get_settings` (optional `category` or `keys`) before opening the Settings window; use the GUI for missing or unsupported controls.
3. When product behavior or documentation may have changed, fetch `https://docs.proxyman.com/llms.txt`, follow the selected `.md` link, and cite the corresponding public page. Do not invent a documentation URL.
4. Account for build differences. The reviewed Setapp build omits Workspace and changes some Products destinations.

Do not claim the Windows or Linux Settings UI matches this macOS catalog unless the installed build confirms it.

## Handle A Settings Request

1. Restate the desired outcome and identify the owning tab and control.
2. Read the current value before changing it. For audits, report current, recommended target, consequence, and any restart requirement separately.
3. Check whether the control is unavailable because of license, build, organization/CLI policy, current certificate state, or a genuinely disabled/coming-soon implementation.
4. Explain material side effects before the change. Obtain confirmation immediately before certificate/private-key export or deletion, trust-store changes, helper-tool install/removal, GitHub authorization/removal, public sharing, disabling AI redaction, or exposing script environment variables.
5. Apply only the requested setting through the interface actually exposed by the installed build.
6. Verify by reopening the tab or observing the independent effect described in the relevant reference. A click or saved checkbox alone is not sufficient when runtime behavior is testable.
7. State how to restore the previous value. Record the prior value first when a change affects routing, trust, external sharing, or privacy.

Ordinary reversible display preferences do not need extra confirmation when the user already asked for the change.

## Interface Boundary

The macOS 26.7.0 public MCP contract exposes `get_settings` and `update_settings`. Read `docs://automation/agent-control` and discover the live schema first; older/missing tools require GUI fallback, not guessed keys.

- `get_settings` returns each key's value, type, allowed values, `writable`, and `applies`. Read-only discovery does not authorize a write.
- `update_settings` takes `{"settings": {"key": value}}`. It validates the whole batch before writing and reverts earlier writes if a write fails: the batch applies fully or not at all. This does not eliminate side effects: proxy-port changes restart the proxy, network changes close connections, and `next_launch` settings require an approved restart.
- Discover keys/allowed values from the running app, retain old values for rollback, and read back the requested keys after an authorized change. `mcp.redact_sensitive_data` is read-only over MCP; only the user changes it in Settings.
- `list_custom_columns` reads displayed custom-column state. `update_custom_column` requires `action` (`add`, `enable`, `disable`, `remove`) and `name`, with optional `source`; removing a column requires an exact approved target.
- For panel tabs, use `list_previewer_tabs` / `set_previewer_tab` after schema discovery.

Specialized overlaps remain:

- MCP can inspect/install/uninstall the generated root certificate, but it does not expose every General certificate action.
- MCP can read system/proxy status and change current system-proxy or External Proxy state; use discovered settings for startup preferences and proxy-port changes.
- `proxyman-cli mcp on|off` controls the MCP organization/CLI lock and persisted server state; discover installed help before use.
- `proxyman-cli export` and `import` operate only on the configuration scope documented by the installed command. Do not assume they serialize every tab.
- Use GUI for preferences not returned as writable by `get_settings`; do not assume every tab/control has an MCP equivalent.

Route generated/custom certificate lifecycle, Debug Mode, Reset Network Proxy, and Factory Reset to `proxyman-certificates-recovery`; live traffic/rule operations to `proxyman-traffic-debugging`; exact shell automation to `proxyman-cli`; MCP client connection work to `proxyman-mcp-setup`; and per-rule feature guidance to `proxyman-debugging-tools`.

## Response Shape

For guidance or an audit, report:

```text
Tab > control
Current state (if observed)
What it changes
How to change it
How to verify
Restart / license / build limitation
Risk and rollback (when material)
Official docs (when available)
```

Say when no dedicated public documentation exists; use the installed UI and reviewed source behavior instead of stretching an unrelated page into evidence.
