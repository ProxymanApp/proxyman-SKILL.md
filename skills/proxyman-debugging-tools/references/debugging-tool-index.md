# Proxyman Debugging Tool Index

Snapshot: public docs and MCP contracts for macOS 26.7.0 build 260700, CLI 1.11.0, reviewed 2026-12-17. Fetch `https://proxyman.com/docs/llms.txt`, the linked `.md` page, and live interface discovery before claiming current behavior.

Interface cells are routing hints:

- **MCP** lists known operations; confirm them with `tools/list`.
- **CLI** names a likely command family; confirm it with version-matched help.
- **GUI only** means no matching MCP/CLI action was found in the reviewed surfaces, not that future builds cannot add one.

## Proxyman For iOS App

The standalone Proxyman for iOS app is a separate product surface. The reviewed desktop Proxyman MCP does not remotely control its Map Local or Breakpoint UI, so use the current iOS documentation and do not imply desktop MCP parity.

| Feature | Official page | Automation boundary |
|---|---|---|
| On-device VPN/certificate capture | [Proxyman for iOS](https://proxyman.com/docs/proxyman-ios/vpn-and-proxyman-certificate) | iOS app GUI; no reviewed desktop MCP action |
| Map Local for iOS | [Map Local for iOS](https://proxyman.com/docs/proxyman-ios/map-local-for-ios) | iOS app GUI |
| Breakpoint for iOS | [Breakpoint for iOS](https://proxyman.com/docs/proxyman-ios/breakpoint-for-ios) | iOS app GUI |
| iOS app tutorial | [Tutorial for iOS](https://proxyman.com/docs/proxyman-ios/tutorial-for-ios) | iOS app GUI |
| Map Local tutorial | [Map Local tutorial](https://proxyman.com/docs/proxyman-ios/tutorial-for-ios/map-local-for-ios-tutorial) | iOS app GUI |
| Breakpoint tutorial | [Breakpoint tutorial](https://proxyman.com/docs/proxyman-ios/tutorial-for-ios/breakpoint-for-ios-tutorial) | iOS app GUI |

## Capture, Inspect, Filter, And Export

| Feature | Official page | MCP | CLI |
|---|---|---|---|
| Proxy Helper/System Proxy | [Proxy Setting Tool](https://proxyman.com/docs/basic-features/proxy-setting-tool) | `get_system_proxy_status`, `set_system_proxy` | `proxy`, `proxy-host` |
| Request/Response viewer and Summary | [Request / Response Previewer](https://proxyman.com/docs/basic-features/request-response-viewer) | `get_flows`, `filter_flows`, `get_flow_detail` | `export-log` for files |
| Connection Log | [Connection Log](https://proxyman.com/docs/basic-features/connection-log) | `get_flow_detail` for recorded connection/TLS metadata; not raw packet/frame capture | no dedicated CLI command |
| SSL decryption scope | [SSL Proxying](https://proxyman.com/docs/basic-features/ssl-proxying) | SSL list/enable/disable/toggle tools | `rules ssl-proxying` |
| Bypass proxy list | [Bypass Proxy List](https://proxyman.com/docs/basic-features/bypass-proxy-list) | `get_settings`, `update_settings` for discovered writable keys | no dedicated CLI family |
| Import/export traffic | [Import / Export](https://proxyman.com/docs/basic-features/import-export) | `export_flows`, `open_session_file`, `close_session_file` (headless) | `export-log` |
| Content filtering | [Content Filter](https://proxyman.com/docs/basic-features/content-filter) | `filter_flows` | export filters vary by help |
| Multiple/custom filters | [Multiple Filters](https://proxyman.com/docs/advanced-features/multiple-filters), [Custom Filters](https://proxyman.com/docs/advanced-features/custom-filters) | `filter_flows` queries data; `get_flow_filter` / `set_flow_filter` change selected-tab view only | export filters from leaf help |
| Copy as | [Copy as](https://proxyman.com/docs/basic-features/copy-as) | `get_flow_as`, `export_flow_curl`, `generate_code` | `export-log`, depending on goal |
| Code Generator | [Code Generator](https://proxyman.com/docs/advanced-features/code-generator) | `generate_code` | GUI only in reviewed CLI |
| Save session | [Save Session](https://proxyman.com/docs/advanced-features/save-session) | `save_session` for native session; `export_flows` for HAR/log | `export-log` |
| Clear session | [Clear Session](https://proxyman.com/docs/advanced-features/clear-session) | `clear_session` | `clear-session` |
| Charles log conversion | [Charles Proxy Converter](https://proxyman.com/docs/advanced-features/charles-proxy-converter) | GUI only in reviewed MCP | GUI only |
| Diff | [Diff](https://proxyman.com/docs/advanced-features/diff) | `diff_flows` (two IDs, request/response); GUI/manual details if absent | no dedicated CLI command |
| Swagger/OpenAPI export | [Swagger OpenAPI](https://proxyman.com/docs/advanced-features/swagger-openapi) | GUI only in reviewed MCP | verify installed help |
| Publish to Gist/share | [Publish to Gist](https://proxyman.com/docs/advanced-features/publish-to-gist), [Share Log online](https://proxyman.com/docs/team-workspace/share-log-online) | no reviewed publishing action | GUI only |

### Workspace, Analysis, And Presentation Tools

Fetch the current page for GUI steps. MCP also exposes `list_previewer_tabs` / `set_previewer_tab`, `list_custom_columns` / `update_custom_column`, `query_flow_body`, `annotate_flows`, `save_flows`, `pin_flows`, `export_rules` / `import_rules` and `save_flow_body` for relevant rows below. Inspect schemas instead of assuming full GUI parity; export before override imports and confirm deletion/overwrite. No dedicated CLI families exist for these viewer actions.

| Feature | Official page |
|---|---|
| Multiple Tabs | [Multiple Tabs](https://proxyman.com/docs/basic-features/multiple-tabs) |
| Horizontal/Vertical/Window layout | [Workspace Layout](https://proxyman.com/docs/basic-features/horizontal-vertical-layout) |
| Split View | [Split View](https://proxyman.com/docs/basic-features/split-view) |
| Custom Previewer Tab | [Custom Previewer](https://proxyman.com/docs/basic-features/custom-previewer-tab) |
| Custom Header Column | [Custom Header Column](https://proxyman.com/docs/basic-features/custom-header-column) |
| Regular expressions | [Regex](https://proxyman.com/docs/basic-features/regex) |
| Filter JSON Response | [Filter JSON Response](https://proxyman.com/docs/basic-features/filter-json-response) |
| Highlight and comments | [Highlight and Comment](https://proxyman.com/docs/basic-features/highlight-by-color-and-add-comment) |
| Settings import/export | [Import / Export Settings](https://proxyman.com/docs/basic-features/import-export-settings) |
| Multipart Form-Data | [Multipart Previewer](https://proxyman.com/docs/basic-features/multipart-form-data-previewer) |
| JSONPath | [JSONPath](https://proxyman.com/docs/basic-features/jsonpaths) |
| JQ | [JQ](https://proxyman.com/docs/basic-features/jq) |
| Customize Toolbar | [Customize Toolbar](https://proxyman.com/docs/basic-features/customize-toolbar) |
| Localization | [Localization](https://proxyman.com/docs/basic-features/localization) |
| Quick Preview | [Quick Preview](https://proxyman.com/docs/basic-features/quick-preview) |
| Command Palette | [Command Palette](https://proxyman.com/docs/basic-features/command-palette) |

## Replay And Request Construction

| Feature | Official page | MCP | CLI |
|---|---|---|---|
| Repeat | [Repeat](https://proxyman.com/docs/advanced-features/repeat) | `repeat_flows`; authorize exact state-changing sends; read [replay workflow](replay-and-routing.md#compose-and-repeat) | no dedicated CLI command |
| Edit & Repeat | [Edit & Repeat](https://proxyman.com/docs/advanced-features/edit-and-repeat) | `create_compose_http_from_flow`, update, send; read [replay workflow](replay-and-routing.md#compose-and-repeat) | verify installed help |
| Compose | [Compose new Request](https://proxyman.com/docs/advanced-features/compose) | all HTTP Compose tools; read [replay workflow](replay-and-routing.md#compose-and-repeat) | GUI only in reviewed CLI |
| WebSocket | [WebSocket](https://proxyman.com/docs/advanced-features/websocket) | list/read/close supported sessions | GUI only in reviewed CLI |

Do not claim Repeat and Compose are identical. Use the GUI page when exact interaction, history, or WebSocket compose behavior matters.

## Request/Response Modification Rules

For choosing among Breakpoint, Map Local, Map Remote, and Scripting, plus detailed matching, GUI steps, interface limits, interaction order, verification, and troubleshooting, read [request and response modification](request-response-modification.md).

| Feature | Official page | MCP | CLI |
|---|---|---|---|
| Breakpoint | [Breakpoint](https://proxyman.com/docs/advanced-features/breakpoint) | rule CRUD plus `list_pending_breakpoints` / `resolve_breakpoint` | `breakpoint` toggles/opens; `rules breakpoint` CRUD only |
| Breakpoint templates | [HTTP Message Templates](https://proxyman.com/docs/advanced-features/breakpoint-templates) | GUI only in reviewed MCP | GUI only |
| Map Local file/response | [Map Local](https://proxyman.com/docs/advanced-features/map-local) | create literal/from flow, update/list/toggle/delete | `maplocal`, `rules map-local` |
| Map Local directory | [Map Local Directory](https://proxyman.com/docs/advanced-features/map-local-directory) | confirm live schema; reviewed MCP is response/file-rule oriented | verify `rules map-local` help |
| Map Remote | [Map Remote](https://proxyman.com/docs/advanced-features/map-remote) | create/update/list/toggle/delete | `map-remote`, `rules map-remote` |
| Block List | [Block List](https://proxyman.com/docs/advanced-features/blacklist) | create/update/list/toggle/delete | `block-list`, `rules block-list` |
| Allow List | [Allow List](https://proxyman.com/docs/advanced-features/whitelist) | create/update/list/toggle/delete | `allow-list`, `rules allow-list` |
| No Caching | [No Caching](https://proxyman.com/docs/advanced-features/no-caching) | `toggle_no_caching`, `toggle_tool` | `no-caching` |
| Scripting | [Scripting](https://proxyman.com/docs/scripting/script) | create/update/list/toggle/delete; read snippet resource first | `scripting`, `rules scripting` |

For advanced scripting, use the same Scripting MCP rule operations only when the live script contract supports the requested code. The supporting feature itself can remain GUI/runtime-specific.

| Scripting topic | Official page |
|---|---|
| async/await Request | [async/await Request](https://proxyman.com/docs/scripting/async-await-request) |
| Addons | [Addons](https://proxyman.com/docs/scripting/addons) |
| Built-in JS Libraries | [Built-in JS Libraries](https://proxyman.com/docs/scripting/built-in-js-libraries) |
| npm packages | [Use npm install](https://proxyman.com/docs/scripting/use-npm-install) |
| Custom Addons | [Write your own Addons](https://proxyman.com/docs/scripting/write-your-own-addons) |
| Canonical snippets | [Snippet Code](https://proxyman.com/docs/scripting/snippet-code) |
| WebSocket payload modification | [Modify WebSocket Messages](https://proxyman.com/docs/scripting/modify-websocket-messages) — read-only hook by default; explicit opt-in, reconnect and verify |
| Environment variables | [Environment Variables](https://proxyman.com/docs/scripting/environment-variables) |

MCP validates canonical Proxyman handlers but does not replace this full scripting documentation.

## Routing, Network, And Protocol Tools

| Feature | Official page | MCP | CLI |
|---|---|---|---|
| External Proxy | [External Proxy](https://proxyman.com/docs/advanced-features/external-proxy) | get/set complete protocol setting | `external-proxy` |
| Reverse Proxy | [Reverse Proxy](https://proxyman.com/docs/advanced-features/reverse-proxy) | list/create/update; deletion/toggle via live rule surface if exposed; read [routing workflow](replay-and-routing.md#reverse-proxy) | `reverse-proxy`, `rules reverse-proxy` |
| SOCKS Proxy | [SOCKS Proxy](https://proxyman.com/docs/advanced-features/socks-proxy) | external SOCKS upstream setting; Proxyman SOCKS listener details are GUI/docs-specific | verify installed help |
| Network Conditions | [Network Conditions](https://proxyman.com/docs/advanced-features/network-throttling) | create/list/update and global tool state; read [throttling workflow](replay-and-routing.md#network-conditions) | `network-condition`, `rules network-condition` |
| DNS Spoofing | [DNS Spoofing](https://proxyman.com/docs/advanced-features/dns-spoofing) | create/list/update/toggle/delete | `dns-spoofing`, `rules dns-spoofing` |
| Access Control | [Access Control](https://proxyman.com/docs/advanced-features/access-control) | `get_settings` / `update_settings` for discovered writable keys | no dedicated CLI family |
| HTTP/2 policy | [HTTP/2](https://proxyman.com/docs/basic-features/http2) | `get_http_version_mode`, `set_http_version_mode`; inspect actual client/upstream protocols | `http-version status` / `http-version set` |
| Network Extension (Beta) | [Network Extension](https://proxyman.com/docs/advanced-features/network-extension) | status/install/enable/retry/uninstall tools; approval and `captureActive` matter | `network-extension` |

## Certificates, Encodings, And Specialized Protocols

| Feature | Official page | MCP | CLI |
|---|---|---|---|
| Default root certificate | target platform page plus SSL troubleshooting | status/install/uninstall | GUI normally; CLI custom-root command is a separate feature |
| Custom server/client certificates | [Custom Certificates](https://proxyman.com/docs/advanced-features/custom-certificates) | GUI only in reviewed MCP | `custom-cert` |
| Custom root import/trust | [Custom Certificates](https://proxyman.com/docs/advanced-features/custom-certificates) | GUI only in reviewed MCP | `install-root-cert` where supported |
| Protobuf | [Protobuf](https://proxyman.com/docs/advanced-features/protobuf) | schema import/list/delete, rule create/update, `decode_protobuf_body`; read [decoding workflow](protocol-decoding-and-key-logging.md#protobuf) | `rules protobuf`; descriptor import is separate |
| GraphQL | [GraphQL](https://proxyman.com/docs/advanced-features/graphql) | flow detail and GraphQL operation filters on supported rule schemas | no separate family found |
| TLS Key Logging | [TLS Key Logging](https://proxyman.com/docs/advanced-features/tls-key-logging) and [safe workflow](protocol-decoding-and-key-logging.md#tls-key-logging) | `get_settings` / `update_settings` for discovered `tls_key_logging.*` keys, only on request | no dedicated CLI command |

## Troubleshooting Index

Fetch the exact page for the symptom. MCP's built-in setup index directly covers VPN, localhost, and third-party-library cases; use public docs for the rest.

| Symptom | Official page |
|---|---|
| VPN conflict | [Proxyman does not work with VPN apps](https://proxyman.com/docs/troubleshooting/proxyman-does-not-work-with-vpn-apps) |
| Remote iOS/Android device cannot connect | [Remote device connection](https://proxyman.com/docs/troubleshooting/my-ios-devices-couldnt-connect-to-proxyman-via-proxy) |
| iOS 16/17 proxy issue | [iOS device issues](https://proxyman.com/docs/troubleshooting/ios-16-devices-issues) |
| HTTPS/SSL error | [SSL Error](https://proxyman.com/docs/troubleshooting/get-ssl-error-from-https-request-and-response) |
| Localhost missing | [Localhost server](https://proxyman.com/docs/troubleshooting/couldnt-see-any-request-from-localhost-server) |
| Node/Python/Ruby/Go traffic missing | [Runtime traffic missing](https://proxyman.com/docs/troubleshooting/i-could-not-see-any-http-traffic-from-my-nodejs-python-or-ruby-scripts) |
| `.local` traffic missing | [`.local` requests](https://proxyman.com/docs/troubleshooting/.local-doesnt-appear-in-proxyman) |
| No traffic at all | [No traffic](https://proxyman.com/docs/troubleshooting/i-couldnt-see-any-traffics-on-proxyman) |
| Third-party network library missing | [Third-party libraries](https://proxyman.com/docs/troubleshooting/couldnt-see-any-requests-from-3rd-party-network-libraries) |
| Breakpoint raw-message edit | [Breakpoint raw message](https://proxyman.com/docs/troubleshooting/breakpoint-modify-request-response-by-raw-message) |
| App icon cannot change | [App icon](https://proxyman.com/docs/troubleshooting/could-not-change-proxyman-app-icons) |
| Lost data after update | [Lost data](https://proxyman.com/docs/troubleshooting/lost-data-after-updating-proxyman-app) |
| High memory/unresponsive app | [Memory and responsiveness](https://proxyman.com/docs/troubleshooting/proxyman-consumes-too-much-ram-and-unresponsive) |

## Other Official Product Pages

The live index also includes [Overview](https://proxyman.com/docs/index), [Changelog](https://proxyman.com/docs/changelog), [Raycast](https://proxyman.com/docs/raycast), [official SKILL.md](https://proxyman.com/docs/skill-md), [Security Compliance](https://proxyman.com/docs/security-compliance), and [Team Workspace](https://proxyman.com/docs/team-workspace/team-workspace). These are not all debugging actions, but they complete the reviewed documentation snapshot and can affect product/setup answers.

For windowless automation, read [Headless Mode](https://proxyman.com/docs/mcp/headless); permissions still require the user, and not every GUI view has a headless equivalent.

## Always Use This Mapping Pattern

1. Fetch the current page.
2. Discover current MCP tools and installed CLI help.
3. Read state before change.
4. Apply the narrowest supported change.
5. Generate traffic that exercises it.
6. Verify through detail/list/status evidence.
7. Document rollback.
