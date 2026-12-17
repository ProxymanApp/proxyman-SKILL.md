---
name: "proxyman-traffic-debugging"
description: "Use Proxyman MCP to inspect and debug HTTP, HTTPS, and WebSocket traffic and operate the complete Proxyman MCP surface. Use for flows, API diagnosis, filtering, export, replay, Compose, debugging rules, WebSockets, recording, proxy and certificate control, code generation, or guided setup."
---

# Proxyman Traffic Debugging And MCP Operations

Use Proxyman MCP as a local control plane for the running Proxyman app. Start read-only, identify the relevant captured flow or current state, then make only the change the user requested.

If Proxyman tools are unavailable, use `proxyman-mcp-setup`. If Proxyman is absent, use `proxyman-download-setup`. For target-specific HTTPS configuration, use `proxyman-https-capture`. For current product documentation, use `proxyman-debugging-tools`. For shell automation, use `proxyman-cli`.

## Sources Of Truth

Use this order whenever sources disagree:

1. The connected server's `tools/list`, `resources/list`, and `prompts/list` for available MCP capabilities and exact schemas.
2. Current state returned by Proxyman status/list tools.
3. Built-in MCP resources for version-matched setup, CLI, and scripting guidance.
4. Official live documentation through `proxyman-debugging-tools` for GUI behavior and features beyond the built-in setup index.
5. The bundled references in this skill as an orientation map.

Never invent a tool, enum, parameter, rule ID, flow ID, file path, or command flag. The stdio bridge uses strict schemas.

## Mental Model

- The MCP client uses Proxyman's bundled stdio bridge. Never hardcode a port, token, or private implementation assumption.
- Flow tools read the active session data source, including special sources such as Atlantis when present, not merely the visible filtered rows.
- List/filter results are snapshots. IDs can disappear after a clear, import, or source change; flow numbers restart at 1 on relaunch. Pair pagination cursors with `launch_id`, reject stale identity, and rediscover the intended flow rather than reusing an old number.
- Headless file sessions replace the source read by MCP while live recording continues. Close the file source explicitly to return to live traffic; GUI sessions and imports have different placement behavior.
- Some actions are platform-specific. System proxy, Terminal injection, Electron `.app` injection, and app control are primarily macOS operations. Trust live discovery on Windows and Linux.

## Start Every MCP Session

1. Discover tools, resources, and prompts if the client exposes discovery.
2. Call `get_version` to verify the bridge reaches Proxyman.
3. Call `get_proxy_status` to learn recording state, proxy port, and SSL Proxying state.
4. Use the smallest read operation that establishes the target: `get_flows`, `filter_flows`, a status call, or the relevant list call.
5. Read detail using returned identifiers. Do not infer IDs from names or visible order.
6. Explain any mutation and its effect, obtain consent where required, call it, then verify with a read operation.

For tool selection, read [MCP tool catalog](references/mcp-tool-catalog.md). For multi-step tasks, read [MCP workflows](references/mcp-workflows.md). For Breakpoint, Map Local, Map Remote, Scripting, or overlapping modification rules, read [request and response rules](references/request-response-rules.md). For built-in knowledge, read [MCP resources and prompts](references/mcp-resources-prompts.md).

## Privacy And Consent

Keep **Settings > MCP > Redact Sensitive Data Before Sending to AI** enabled by default. It covers common secret headers, cookies, query values, JWTs, credentials, and secret-like body fields in MCP output.

Redaction does not sanitize the original HAR or Proxyman log written by `export_flows`. Treat exported files as sensitive.

Require explicit user approval immediately before:

- clearing the session, deleting flows/rules/folders/schemas/drafts, resolving a paused breakpoint, closing connections, quitting Proxyman, or uninstalling a certificate/Network Extension;
- sending requests through Repeat or Compose, including checkout or other potentially non-idempotent operations (draft creation is not send approval);
- importing rules with override (export a restorable backup first), changing HTTP mode, or installing/retrying/switching Network Extension capture;
- changing system proxy, certificate trust, recording, SSL Proxying, external proxy, or global debugging-tool state when the user did not already request that exact change;
- running guided automation, Terminal injection, Electron injection, or any action that launches or modifies another app;
- exporting original traffic or sending proxy credentials;
- disabling MCP redaction or revealing raw secrets.

Use an explicit approved destination for exports. Do not claim an export is redacted merely because MCP previews are redacted.

## Operating Pattern

### Inspect And Diagnose Traffic

1. Confirm capture state with `get_proxy_status`.
2. Narrow candidates with `get_flows` or `filter_flows`. Use client/device identity when the user names a source.
3. Inspect representative IDs with `get_flow_detail`; use its Summary metadata, timing, sizes, connection/TLS details, headers, query, cookies, and body preview.
4. Correlate method, URL, status, timing, request sequence, client, and matched debugging tools.
5. Return a verdict: passed, suspicious, failed, or inconclusive, with the flow IDs and observations supporting it.
6. Export or generate code only when the user needs a reproducible artifact.

### Mutate Proxyman Safely

1. Read the current state and capture the relevant IDs.
2. State the smallest proposed change and whether it affects capture, trust, traffic, disk, or another app.
3. Use the exact live schema. Omit optional fields only when the tool documents patch semantics.
4. Verify the returned object and call the matching list/status/detail tool.
5. Report changed IDs and an exact rollback action when one exists.

### Handle A Tool Error

1. Read the full MCP error; schema and validation errors are designed to be actionable.
2. Refresh live discovery after an app update or a `tool not found` result.
3. Re-list flows or rules when an ID is stale.
4. Correct the smallest invalid field; do not weaken the user's requested scope.
5. If the capability is not exposed, route to the GUI or `proxyman-cli` and say that MCP cannot perform it in this build.

## Critical Semantics

- `get_flows`/`filter_flows` return at most 500 results per page. Page with `order: "oldest"`, `after_id: "0"`, then returned `next_after_id` and `launch_id` while `has_more`. Body previews can truncate; use `query_flow_body` for a JSON subset, `diff_flows` for two raw messages, or an approved export for complete archival data.
- `get_flow_filter`/`set_flow_filter` affect the selected tab's UI, not `get_flows`/`filter_flows`; criteria-based bulk actions search the whole session.
- `filter_flows` can filter on `client`; prefer it when distinguishing device, simulator, Atlantis, or app sources.
- Use `list_rules` for Breakpoint, Map Local, Map Remote, Block List, Scripting, Allow List, Network Condition, and DNS Spoofing. Reverse Proxy has its own list tool.
- Create/update operations use returned IDs. Updates preserve IDs.
- Successful rule CRUD, rule toggles, and global feature toggles refresh the corresponding open Proxyman lists/editors. Deleting the rule currently being edited closes that editor.
- Rule methods support uppercase `QUERY`; use `ANY` only for all methods. Set `include_paths` deliberately because defaults differ by rule type.
- Creating Scripting, Allow List, Network Condition, DNS Spoofing, or Reverse Proxy enables the associated feature. Verify other feature state with `list_tool_status`.
- Only one Network Condition can be active at a time.
- Network Condition profile names and supported scope come from the live schema. Do not invent custom bandwidth values when it exposes presets only.
- A Map Local literal-response update should send `response_body`, `status_code`, and `content_type` together.
- Discover `list_pending_breakpoints` and `resolve_breakpoint`: target one current pause ID and phase, never `all: true` for a single response. `execute` sends with edits; `cancel` sends the original; `abort` drops/errors. “Without sending the original” must never become `cancel`. See the [pause workflow](references/mcp-workflows.md#resolve-one-paused-response).
- The reviewed MCP Map Local surface creates literal or captured-flow responses, not arbitrary file/directory rules. Both `create_map_remote` and `update_map_remote` expose `preserve_original_url`: keep the original URL in captured flows and subsequent rule matching while traffic still goes to `to_url`. Creation defaults to false; omit on update to keep the current setting. This differs from `preserve_host`, which retains the HTTP Host header. Discover the fields live; if absent, use the exact supported GUI or version-matched CLI option rather than substituting Host preservation.
- For overlapping Map Local, Map Remote, Scripting, and Breakpoint rules, verify the ordered Debugging Tools summary instead of assuming every matching rule runs.
- External proxy changes should send a complete setting for the selected kind; omitted values are not reliably patch-preserved. Ask before passing credentials.
- Compose IDs are in-memory. `send_compose_http` is HTTP-only; WebSocket URLs are rejected.
- `repeat_flows` sends captured requests again; `create_compose_http_from_flow` prepares an editable draft. Neither authorizes a send. Repeat is sequential, max 20; after 150 seconds only retry items explicitly reported not sent, never the whole batch.
- Protobuf has schema import/list/delete, rule create/update, and `decode_protobuf_body` tools; import descriptor sets (`.desc`), not `.proto`. TLS key logging settings are exposed by `get_settings`/`update_settings`; key logs contain session secrets and require explicit user authorization.
- WebSocket payload previews are limited and redacted. `close_websocket_session` applies only to an active Compose-created WebSocket session.
- Scripting handlers must use Proxyman's positional signatures. Read `docs://scripting/snippet-code` before non-trivial script generation.
- `get_proxyman_cli_help` only returns safe, version-matched help. It never executes an operational CLI command.
- Settings must be discovered with `get_settings` before `update_settings`: validate allowed values, writability and `applies`. Network/port changes can close connections or restart the proxy. `mcp.redact_sensitive_data` is read-only through MCP; only the user changes it in Settings.
- Network Extension status distinguishes accepted installation, `installed`, `captureEnabled`, `captureActive`, approval and restart requirements. Relay `nextStep`; never approve OS prompts for the user.
- `get_http_version_mode` describes preference, not actual HTTP/2 use. Inspect client-facing versions, recorded upstream version/ALPN and trailers separately; switching mode closes active connections.
- Check `get_license_status` for Free call limits; never quit/restart to evade a limit or lose captured traffic.

## Expected Result

Finish with:

- what was inspected or changed;
- the relevant flow/rule/draft IDs;
- evidence from the verification read;
- privacy, export, or platform limitations;
- a rollback or next diagnostic step when appropriate.

Do not claim traffic is complete when capture state, time window, client source, or preview truncation makes the result inconclusive.

## Troubleshooting

- Handshake missing: launch Proxyman and enable Settings > MCP, or use `proxyman-mcp-setup`.
- Invalid handshake/401: restart Proxyman and reload the MCP client.
- No flows: check recording, target proxy routing, root trust, SSL Proxying, client source, and target-specific setup with `proxyman-https-capture`.
- HTTPS remains opaque: inspect certificate status and SSL Proxying includes/excludes before changing either.
- Localhost is absent: many clients bypass system proxy; use the Reverse Proxy workflow or the target's explicit proxy configuration.
- VPN blocks device capture: use the Atlantis decision path for supported iOS apps.
- Automation fails: check visible OS permission prompts, target availability, certificate state, and required user consent before retrying.
