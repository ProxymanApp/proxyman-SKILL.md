# Proxyman MCP Workflows

Use the connected tool schemas for inputs. These workflows define sequencing, evidence, and rollback.

## Inspect A Feature Or Regression

1. Read `get_proxy_status`.
2. Define the expected endpoint, client, method, behavior, and time window.
3. Use `get_flows` for recent host/method/status narrowing or `filter_flows` for header/body/client criteria.
4. Inspect representative `flow_id` values with `get_flow_detail`.
5. Compare request order, status, timing, payload, client metadata, and matched debugging tools.
6. Report passed, suspicious, failed, or inconclusive. State missing capture or truncated previews explicitly.

## Diagnose Missing Traffic

1. Call `answer_setup_question` with the exact target and symptom.
2. Check recording/port with `get_proxy_status`.
3. Check trust with `get_certificate_status` and host coverage with `get_ssl_proxying_list`.
4. Verify target routing separately from trust.
5. For localhost, use explicit proxying or Reverse Proxy.
6. For iOS plus VPN, evaluate Atlantis.
7. Before automation/injection, explain changes and obtain consent.
8. Generate a known request, find it by host/client, and inspect detail.

## Create A Rule From Traffic

For Breakpoint, Map Local, Map Remote, or Scripting, follow the deeper matching, interface-boundary, composition, and failure guidance in [request and response rules](request-response-rules.md).

1. Find and inspect the target flow.
2. Choose the narrowest matching URL, method, paths, and optional GraphQL operation.
3. For a captured response mock, prefer `create_map_local_from_flow`.
4. For literal custom content, use `create_map_local` with explicit response fields.
5. For redirect, blocking, visibility, throttling, DNS, or scripting, use the dedicated create tool.
6. Verify the returned ID through its inventory and confirm global feature state.
7. Test a new request and inspect `matched_tools` in detail.

## Update, Toggle, Or Delete A Rule

1. List the correct family; Reverse Proxy has a separate list.
2. Select the exact returned ID and confirm ambiguous names with the user.
3. For update, send only documented patch fields. Map Local literal responses are the exception: send body, status, and content type together.
4. For toggle, preserve the rule and verify its enabled state.
5. For delete, obtain immediate confirmation, delete once, and verify it is absent.

Typical `rule_type` values include `breakpoint`, `maplocal`, `mapremote`, `blacklist`, `scripting`, `whitelist`, `reverse_proxy`, `network_condition`, and `dns_spoofing`. Use the live schema for the current enum.

## Apply A Network Condition

1. Read `list_network_conditions` and record feature state, existing rules, and the active condition.
2. Choose the narrowest URL scope unless the user explicitly requested system-wide throttling.
3. Use a profile from the live schema. Do not invent custom bandwidth, latency, or loss fields when only presets are exposed.
4. Create or update by exact ID. Only one condition can be active in the reviewed behavior.
5. Generate several comparable requests and verify both listed state and observed timing/behavior.
6. Restore the prior active condition or disable/delete the test condition according to the requested cleanup; confirm before deletion.

## Write A Scripting Rule

Use [request and response rules](request-response-rules.md#scripting-workflow) for Mock Response, body types, advanced runtime boundaries, interaction with other rules, and runtime verification.

1. Read `docs://scripting/snippet-code` or use the `write_scripting_rule` prompt.
2. Use only the necessary canonical handlers:
   - `async function onRequest(context, url, request)` ending in `return request;`
   - `async function onResponse(context, url, request, response)` ending in `return response;`
3. Treat headers as mutable key-value objects; use documented request/response fields.
4. Avoid one-argument handlers: the first positional argument is `context`.
5. Create/update and fix the app's validation error rather than weakening the script.
6. Verify inventory and a matched flow.

## Compose, Edit & Repeat, And Replay HTTP

Use `repeat_flows` for Repeat or `create_compose_http_from_flow` for an editable draft. Preparing a draft does not send it. Without explicit approval to send, stop after inspection/preparation, especially for checkout, payment, account changes or other non-idempotent requests. Explain destination, method, count and side effects before approval.

1. Create a blank draft or seed from a confirmed flow.
2. Read it back before edits.
3. Update using the live schema for method, URL, header objects, and UTF-8 body text.
4. Only after send approval, call `send_compose_http` and inspect the returned captured flow.
5. Compare response with the expected behavior.
6. Delete unused drafts only with confirmation.

`QUERY` can carry `body_text`. HTTP Compose does not send WebSocket URLs.

For Repeat, pass confirmed current IDs (max 20), inspect source/new flow IDs and compare with `diff_flows`. Requests run sequentially for at most 150 seconds per call; retry only the items explicitly reported not sent. WebSocket requests are skipped. Never automatically retry a failed or timed-out checkout: it may already have reached the server.

## Resolve One Paused Response

1. Discover both `list_pending_breakpoints` and `resolve_breakpoint`. Read `list_tool_status`: rules pause only when the Breakpoint tool is on. A pending list can report `breakpoint_tool_enabled: false`.
2. List pending items; choose exactly one `phase: "response"` by URL, method and its captured `flow_id`. Use the returned pause `id`, not a flow ID or rule ID. If ambiguous, clarify the target before mutation.
3. Decide the requested outcome: `execute` forwards the message with approved edits; `cancel` forwards the original unedited message; `abort` drops the connection or returns the configured 503/429 behavior. To replace a response without sending the original, use `execute` with the approved response changes. To send nothing, use `abort`, not `cancel`.
4. Confirm the exact ID, phase, action and edits immediately before resolution. Call with one `id`; omit `all` (never `all: true` for one pause). Edits require `action: "execute"` and a single ID. `headers` replaces all headers; `set_headers`/`remove_headers` patch by name. Request URL/method and response `status_code` are phase-specific; multipart request bodies cannot be edited. Invalid edits change nothing.
5. Re-list pending items to verify that only the target resolved; inspect its resulting flow. Executed requests become new flows, so rediscover them. Never infer completion merely from a created rule.

If either resolution capability is absent, use the GUI's exact action; headless has no breakpoint window, so explain the missing route. Do not toggle the rule/tool, replay, resume unrelated pauses or forward the original as a substitute. Do not claim resolution until observed.

## Page, Rediscover, And Select A Source

- For all matches, use `order: "oldest"`, `after_id: "0"`, then returned `next_after_id` plus `launch_id` while `has_more`; narrow with client/PID, host, method and request-start `since`/`until`. Protocol constraints are ANDed outside advanced filter expressions.
- After relaunch, numeric IDs restart at 1. Reject an old ID/cursor even if the number exists again. Rediscover using URL, method, client, timing and payload evidence, inspect detail, and retain the new launch identity. Prior traffic may be gone unless saved or imported.
- `export_flows` has no 500-flow cap and accepts criteria directly, all ANDed. With no criteria it exports the whole session. A stale export launch cursor resets to the first flow and returns `cursor_reset: true`: do not label that output “only new flows.” Bulk row mutations instead reject stale `launch_id` without changes.
- No export matches means `flow_count: 0` and no file. Re-export `in_flight_flow_ids` once their responses finish. Exported original traffic is not MCP-redacted; approve scope and destination first.
- GUI `get_flow_filter`/`set_flow_filter` affect only the selected tab's view; API queries ignore them. Bulk criteria search the whole session, not filtered rows. Pass explicit IDs instead of relying on GUI selection; headless has no selection.
- `delete_flows` requires IDs or criteria, never implicit selection; max 500, removes from all folders and closes connections, but preserves Saved requests. `annotate_flows` caps at 500; save/pin at 100. Too many matches is an error with no changes. Confirm destructive scope first.
- `open_session_file` supports session/log/HAR/Charles files. In GUI, session placement can be a new/current tab; logs/HAR join the current sidebar. Headless, placement is ignored and the file becomes the single MCP source, replacing a prior file while live recording continues. `close_session_file` returns to live traffic only headless; with a window switch/close tabs. Do not confuse imported data with a new live request.

## Rule Folders, Backups, And Presentation

- Discover folders with `list_rule_folders` for `maplocal`, `mapremote`, `breakpoint` or `scripting`, including empty/nested folders. Create/rename by returned identity. A folder toggle gates its contents without changing individual rule flags or the global tool switch; verify all three levels.
- `delete_rule_folder` on a nonempty folder requires an explicit mode: `keep_rules` promotes contents to the parent; `delete_rules` deletes the whole subtree. Confirm exact folder, descendants and mode; never infer deletion permission from a request to organize rules.
- `export_rules` backs up all tool families; `import_rules` `append` preserves existing rules, `override` replaces all families. Export a restorable backup and obtain approval before override.
- `annotate_flows` supports comment, color or strikethrough (one style at a time). `pin_flows` pins domains; `save_flows` persists requests. These are mutations, not diagnostic reads.
- `get_flow_as` returns redacted text when MCP redaction is on; `query_flow_body` runs jq over JSON (max 100 results); `diff_flows` compares raw requests/responses and flags `approximate` for very large changed blocks. Treat truncation/approximation as a limitation.
- `save_flow_body`, `save_session` and `export_rules` never overwrite. Paths must be new files or folders within supported home (not Library), temporary, Shared or Volumes locations; no hidden components, resolving symlinks. Approve sensitive writes.
- Custom columns and previewer tabs have dedicated list/update tools; presentation changes do not alter API filtering.

## Inspect WebSocket

1. List sessions and select by returned flow ID.
2. Read messages with direction `all`, `client`, or `server` and choose whether to include ping/pong and payload preview.
3. Correlate direction, opcode/type, ordering, timing, and truncation.
4. Close only when it is an active Compose-created session and the user confirms.

## Configure SSL Proxying

1. Read certificate status and the existing SSL list.
2. Choose the narrowest exact host or wildcard such as `*.example.com`.
3. Explain that enabling interception changes HTTPS handling for matching traffic.
4. Apply the exact requested action.
5. Verify the same pattern in `get_ssl_proxying_list` and inspect a new HTTPS flow.
6. Roll back using the exact same pattern.

## Configure External Proxy

1. Read `get_external_proxy`.
2. Identify exactly one kind: HTTP, HTTPS, SOCKS, or PAC.
3. Ask before sending credentials.
4. Send a complete setting for the selected kind; do not rely on omitted fields being preserved.
5. Read state again and verify an outbound flow.
6. Roll back to the recorded original setting.

## Reverse Proxy For Localhost Or Inbound Capture

1. Read existing reverse proxies and choose an unused local listener.
2. Confirm local port, remote host/port, protocol, and whether TLS is involved from the live schema/docs.
3. Decide whether to preserve Host. A mismatched preserved Host can be rejected by the upstream.
4. Create the entry and verify its ID/state.
5. Point the client at the local listener and produce a known request.
6. Inspect the captured flow and confirm the intended upstream/TLS behavior.
7. Disable/delete the entry only according to the user's requested cleanup.

## Export Or Generate A Reproduction

- cURL/code: confirm one flow, then use `export_flow_curl` or `generate_code`. Review redaction before sharing.
- HAR/Proxyman log: confirm selection, format, and explicit destination. Warn that original data on disk is not MCP-redacted. Verify the file.
- Generated code is a starting representation; it may need local secret injection and environment-specific TLS/proxy setup.

## Guided Setup And Injection

1. Discover workflows and read the matching built-in resource.
2. Confirm the target app/device/profile and prerequisites.
3. Explain processes/settings that will be launched, restarted, injected, or modified.
4. Obtain consent, run once, and surface any visible OS permission prompt.
5. Verify with a target-generated request and client metadata.
6. Use the documented revert workflow where one exists.

Android Google Play emulator Magisk automation has additional consent and rollback requirements in the HTTPS capture skill.
