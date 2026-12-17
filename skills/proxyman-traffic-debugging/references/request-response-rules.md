# Breakpoint, Map Local, Map Remote, And Scripting Through MCP

Use this reference when the user wants the agent to operate these rule families through Proxyman MCP. The connected server's live schemas remain authoritative.

## Choose The Rule Family

| Desired outcome | MCP route | Important boundary |
|---|---|---|
| Pause and resolve a matching request/response | `create_breakpoint`, `list_pending_breakpoints`, `resolve_breakpoint` | Global Breakpoint must be on; resolve a specific current pause ID, phase and approved action. |
| Reuse a captured response | `create_map_local_from_flow` | Requires a current flow with the response still available in Proxyman memory. |
| Return a literal status/body/content type | `create_map_local` | Reviewed MCP does not select arbitrary local files or directories. |
| Route a request to another server | `create_map_remote` | Confirm destination, TLS, and Host behavior; this changes which system receives the request. |
| Apply conditional or repeatable JavaScript | `create_scripting_rule` | Read the Scripting resource first and verify runtime behavior on traffic. |

If the user asks for a local file/directory, Breakpoint template, npm installation, environment permission, or an option absent from the live schema, route to the exact GUI operation or supported version-matched CLI instead of approximating it. Discover pause resolution tools before deciding whether MCP can finish a paused message.

## Establish State Before Any Mutation

1. Call `get_version`, `get_proxy_status`, `list_tool_status`, and `list_rules` for the relevant family.
2. Locate and inspect a representative flow with `get_flows`/`filter_flows` and `get_flow_detail` where one exists.
3. Record the exact URL, method, client, GraphQL operation, existing matched tools, and the feature/rule enabled state.
4. Explain the proposed rule scope and effect. Use the exact live schema and the smallest mutation.
5. Re-list the returned ID, confirm global feature state, send a fresh positive request, and inspect its detail.
6. Test a nearby negative URL when a broad wildcard, regex, or Include subpaths setting could affect unrelated traffic.

Do not create a duplicate rule merely because an existing rule is disabled. Update or enable the exact existing ID when it represents the requested behavior.

## Shared Matching Semantics

Set method, URL, subpaths, wildcard/regex mode, and optional GraphQL operation deliberately. In the reviewed schema, new-rule subpath defaults are:

| Rule | `include_paths` default |
|---|---:|
| Breakpoint | `true` |
| Map Local | `false` |
| Map Remote | `true` |
| Scripting | `false` |

Treat this table as a reviewed snapshot. Set `include_paths` explicitly whenever it changes the requested scope. Use uppercase `QUERY` only for an exact GraphQL-over-HTTP query method rule; use `ANY` only when all methods should match.

Creating Scripting rules auto-enables the global Scripting feature in the reviewed server. Breakpoint, Map Local, and Map Remote creation may leave their global feature disabled, so read `list_tool_status` and enable only the requested feature when needed.

## Breakpoint Workflow

1. Confirm whether the user wants request, response, or both phases and whether they can interact with the Proxyman window.
2. Inspect existing Breakpoint rules and global Breakpoint state.
3. Call `create_breakpoint` with a narrow URL and explicit method/subpath scope. Set `enable_request` and `enable_response` to the requested phases; do not rely on both defaulting on.
4. Verify the returned ID with `list_rules` and enable the global feature only if necessary.
5. Trigger fresh traffic only with permission to send it. Call `list_pending_breakpoints`; select the exact request or response item, checking method, URL and response `flow_id`.
6. Follow [Resolve One Paused Response](mcp-workflows.md#resolve-one-paused-response): one pause `id`, never `all: true` for a single target. `execute` forwards approved edits; `cancel` sends the original unedited message; `abort` drops/errors. Replacing the response uses execute with edits; sending nothing uses abort. Obtain confirmation for the exact action and values.
7. Verify the target is no longer pending and inspect the resulting captured flow. Rule creation alone is not task completion.

If resolution tools are missing, use the GUI for the precise action. Headless has no window; do not forward the original, replay, disable the rule or bulk-resolve as a substitute. Read `docs://automation/agent-control` for header replacement versus patches, phase-specific fields, and the multipart request-body restriction.

If the request never pauses, verify normal-proxy rather than Atlantis traffic, global/rule state, method, URL, subpaths, match mode, GraphQL operation, and that the request is new. Narrow an overbroad rule before asking the user to resume traffic.

## Map Local Workflows

### From A Captured Response

1. Confirm the flow ID is current and inspect its request plus response metadata/body preview. The app-side create operation reuses the full in-memory response even when MCP preview text is truncated.
2. Use `create_map_local_from_flow`. By default it reuses the flow URL, method, response headers/body/type, and GraphQL operation where available.
3. Provide URL/method/subpath overrides only when the user wants a broader or different match. Pass an empty GraphQL operation only when intentionally clearing it.
4. Re-list the rule, confirm global Map Local state, resend, and compare status, headers, body type/content, and Debugging Tools metadata with the source flow.

### From Literal Content

1. Confirm exact status, Content-Type, and response body. Do not silently treat arbitrary text as JSON.
2. Use `create_map_local` with all three response fields explicit even when values match defaults.
3. Re-list, confirm global state, resend, and verify client decoding as well as visible body text.

For a literal-response update, send `response_body`, `status_code`, and `content_type` together. The reviewed implementation rebuilds the response file and omitted response fields can fall back to defaults. Matching-only updates may omit unchanged response fields.

The reviewed MCP does not configure a local file or directory path. If the user needs file/directory mapping, use current GUI guidance or `proxyman-cli rules map-local` help and verify that the path exists on the Proxyman host.

## Map Remote Workflow

1. Inspect the source flow and record its current scheme, host, port, path, query, method, Host header, TLS details, and server destination.
2. Inspect existing Map Remote rules and global state to avoid an overlapping redirect.
3. Use `create_map_remote` with explicit `from_url` and `to_url`. Set method, `include_paths`, `preserve_host`, `preserve_original_url`, and GraphQL operation deliberately.
4. Default `preserve_host` to false unless the target upstream explicitly expects the original Host. Routing to one host while sending another Host can be intentional virtual-host behavior, but it can also cause rejection.
5. Re-list, confirm global Map Remote state, and send a fresh request.
6. Inspect the flow's Debugging Tools/Map URL, final request URL and Host, connection destination, TLS/certificate details, and response.

Both `create_map_remote` and `update_map_remote` expose `preserve_original_url`. Set it to true to retain the original URL in captured flows and subsequent rule matching while routing traffic to `to_url`. It defaults to false on creation; omit it on update to preserve the current setting. `preserve_host` separately retains the original HTTP Host header and does not substitute for URL preservation. Discover both fields in the connected schema; if `preserve_original_url` is absent, use the exact supported GUI option or consult version-matched CLI help instead of approximating the requested behavior.

For HTTP-to-HTTPS, HTTPS-to-HTTP, or WebSocket mapping, confirm the live schema accepts the URL forms and verify the actual connection. A rule-list entry alone does not prove protocol, SNI, certificate, or WebSocket handshake success.

## Scripting Workflow

1. Read `docs://scripting/snippet-code` or use `write_scripting_rule` before generating non-trivial code.
2. Decide whether the script needs request, response, or both phases and whether it should be a Mock Response. Generate only the necessary handlers.
3. Use the canonical positional signatures:

   ```javascript
   async function onRequest(context, url, request) {
     return request;
   }

   async function onResponse(context, url, request, response) {
     return response;
   }
   ```

4. Keep `context` and `url` read-only. Mutate `request`/`response`, use fields from the live resource, and return the correct object on every normal path.
5. Match body changes to Content-Type: JSON/form objects, text strings, and binary `Uint8Array` are not interchangeable. Use `rawBody` for diagnosis, not as a writable replacement.
6. Call `create_scripting_rule` with explicit phase booleans, match scope, and Mock Response state. Fix validation errors rather than weakening the script contract.
7. Re-list the rule, confirm global state, send a fresh matching request, inspect the result, and ask the user to check the Proxyman Scripting console when runtime behavior differs.

Successful creation or validation does not prove runtime data shapes, file availability, async results, addon compatibility, or intended upstream behavior. Verify on authorized traffic.

### Advanced Scripting Boundaries

- **Mock Response:** set the live `is_mock_response` field when the response must be synthesized without contacting upstream. Verify that behavior, not only the returned rule.
- **Async HTTP:** current public docs use `$http` on macOS and Axios on Windows/Linux. The inline request has a documented timeout and bypasses Proxyman/other debugging tools.
- **Files:** `bodyFilePath` and file APIs resolve on the Proxyman host. Confirm authorization and existence; MCP rule creation does not create the file.
- **Environment:** the user must grant script environment access in Proxyman. Never log or return secret environment values.
- **npm/addons:** MCP does not install packages. Proxyman runs JavaScriptCore, so Node built-ins/native modules and incompatible ESM-only packages are not supported merely because npm installed them.
- **WebSocket:** `async function onWebsocket(context, url, request, response, message)` is read-only after forwarding by default. Editing, dropping or sending requires `modify_websocket_messages: true`; read the resource for the exact contract and reconnect after adding the rule. Do not claim an existing connection uses the new hook.
- **Multipart/binary:** fetch current versioned docs before generating code and test the actual body type.

## Multi-Rule Interaction

Do not infer a fixed multi-rule chain from matching patterns or rule creation order. Map Local and Scripting Mock Response can avoid an upstream request; Map Remote chooses a different destination. Inspect the Debugging Tools summary and observable URL, headers, body and destination on fresh authorized traffic. When combining rules, verify a positive and nearby negative match before relying on the chain; do not promise undocumented ordering.

## Update, Disable, Delete, And Roll Back

- Use `list_rules` and the exact ID. Update only documented patch fields, except for the Map Local literal-response field group described above.
- Use `toggle_rule` to preserve a rule while testing it off. Verify the individual state and global feature state separately.
- Record the original rule before update so rollback can restore its fields. Do not assume a second update with omitted fields restores defaults.
- Obtain immediate confirmation before `delete_rule`, pass the exact live `rule_type`, call it once, and verify absence.
- After cleanup, send another request to ensure the temporary behavior is gone and adjacent traffic is unaffected.

## Failure Triage

| Symptom | Check first |
|---|---|
| Rule exists but does not match | Fresh flow, global/rule state, method, URL, subpaths, wildcard/regex, GraphQL operation, normal proxy versus Atlantis. |
| Wrong rule affects the flow | Debugging Tools order, overlapping patterns, selection priority, and whether Map Remote changed the URL used by later matching. |
| Map Local returns defaults | Literal update field group, Content-Type/body, or stale captured-flow ID. |
| Map Remote returns TLS/host error | Destination scheme/port, Host preservation, connected IP, SNI/certificate, upstream availability. |
| Script validates but does nothing | Enabled phase, return path, runtime body type, Scripting console, Mock Response state, file/env/addon prerequisite. |
| Breakpoint rule created but task is unfinished | Check global/rule state, trigger authorized traffic, list pending items and resolve only the approved target; use GUI if resolution tools are absent. |
