# Proxyman MCP Tool Catalog

Public contract snapshot: macOS 26.7.0 build 260700 (CLI 1.11.0). Discover tools live: these 119 names are a routing map, not permission or a substitute for exact input schemas.

R/D/I/O columns are explicit annotation flags: R = readOnlyHint, D = destructiveHint, I = idempotentHint, O = openWorldHint; yes means explicitly true, no means absent or false. No D does not mean safe: replay sends requests, exports disclose original data, and settings/rules alter behavior. Confirm exact target, scope and values before consequential operations. `filter_flows`, `export_flow_curl`, and `generate_code` are non-mutating but not advertised R. Only `report_bug` advertises O; it sends immediately and requires the user’s explicit report request and approved sanitized text/email.

| Tool | R | D | I | O | Use |
|---|---|---|---|---|---|
| `list_rule_folders` | yes | no | no | no | List every folder, including empty and nested folders, for a debugging tool. |
| `create_rule_folder` | no | no | no | no | Create a folder, optionally inside a parent folder. |
| `rename_rule_folder` | no | no | yes | no | Rename a folder without changing its ID or contents. |
| `delete_rule_folder` | no | yes | no | no | Delete a folder. |
| `toggle_rule_folder` | no | no | yes | no | Enable or disable a folder without changing its individual rules or global tool switch. |
| `get_version` | yes | no | no | no | Get the current Proxyman macOS app version and build number. |
| `report_bug` | no | no | no | yes | Send a Proxyman bug report to the Proxyman team. |
| `get_proxyman_cli_help` | yes | no | no | no | Read version-matched proxyman-cli --help without contacting the running Proxyman app or executing an operational command. |
| `get_proxy_status` | yes | no | no | no | Get current proxy status including recording state, port number, SSL proxying status, and global HTTP version mode. |
| `get_http_version_mode` | yes | no | no | no | Get the global HTTP mode: http1_only or prefer_http2. |
| `set_http_version_mode` | no | yes | yes | no | Set the global HTTP mode. |
| `get_network_extension_status` | yes | no | no | no | Read Network Extension installation from macOS and capture state from Proxyman without changing either. |
| `install_network_extension` | no | yes | no | no | Install or update the bundled Network Extension without enabling capture. |
| `uninstall_network_extension` | no | yes | no | no | Uninstall Network Extension, stop capture, close existing provider connections, and remove its saved configurations. macOS may require approval or a restart. |
| `set_network_extension_enabled` | no | yes | no | no | Enable or disable Network Extension capture, which also takes traffic from apps that ignore proxy settings. |
| `retry_network_extension` | no | yes | no | no | Retry a previously requested Network Extension installation or capture after resolving its error. |
| `get_flows` | yes | no | no | no | Get recent HTTP/HTTPS flows from Proxyman's active session data source, including the GUI-equivalent client name, local client PID, remote-device identity, comment, color, and custom Previewer tab names when available. |
| `get_flow_detail` | yes | no | no | no | Get detailed information about a specific flow, including local client PID or remote-device identity, the GUI Summary-tab metadata (timing, sizes, connection, TLS, certificate, and debugging rules), exact headers, separate requestTrailers/responseTrailers, body preview, query params, cookies, request/response custom Previewer tabs, comment, and color. |
| `get_flow_timing` | yes | no | no | no | Get the timing chart data Proxyman draws for requests. |
| `get_traffic_overview` | yes | no | no | no | Get the Overview report of the selected tab's session: the same numbers as Proxyman's Overview screen. |
| `list_rules` | yes | no | no | no | List all active debugging rules with their IDs. |
| `get_ssl_proxying_list` | yes | no | no | no | Get the current SSL Proxying configuration including enabled status and include/exclude domain lists. |
| `list_websocket_sessions` | yes | no | no | no | List WebSocket sessions visible to MCP, including whether each flow currently has an active Compose WebSocket session. |
| `get_websocket_messages` | yes | no | no | no | Read messages from a WebSocket flow. |
| `get_system_proxy_status` | yes | no | no | no | Get current macOS system proxy override status from Proxyman shared app configuration. |
| `create_breakpoint` | no | no | no | no | Create a new breakpoint rule to pause and inspect/modify requests or responses matching a URL pattern. |
| `create_map_local` | no | no | no | no | Create a Map Local rule to return a custom literal response for matching requests instead of forwarding to the server. |
| `create_map_local_from_flow` | no | no | no | no | Create a Map Local rule from a captured flow's actual response stored in Proxyman. |
| `create_map_remote` | no | no | no | no | Create a Map Remote rule to redirect requests from one URL to another. |
| `create_blacklist` | no | no | no | no | Create a Blacklist rule to block requests matching a URL pattern. |
| `create_scripting_rule` | no | no | no | no | Create a Proxyman Scripting rule with JavaScript tailored to the user's requirement. |
| `enable_ssl_proxying` | no | no | yes | no | Enable SSL Proxying for a specific domain to decrypt HTTPS traffic. |
| `close_websocket_session` | no | yes | no | no | Close an active Compose-created WebSocket session by flow ID. |
| `create_compose_http` | no | no | no | no | Create a new in-memory HTTP Compose draft. |
| `create_compose_http_from_flow` | no | no | no | no | Create a new in-memory HTTP Compose draft initialized from a captured flow. |
| `get_compose_http` | yes | no | no | no | Get the current state of an in-memory HTTP Compose draft. |
| `update_compose_http` | no | no | no | no | Patch an in-memory HTTP Compose draft. |
| `send_compose_http` | no | no | no | no | Send an in-memory HTTP Compose draft using the current global HTTP mode and return the flow Proxyman captured for it: flow_id is the row in the flow list and works with get_flow_detail. |
| `delete_compose_http` | no | yes | no | no | Delete an in-memory HTTP Compose draft. |
| `set_system_proxy` | no | no | yes | no | Enable or disable macOS system proxy override via the same app behavior as the UI toggle. |
| `disable_ssl_proxying` | no | no | yes | no | Remove a domain from the SSL Proxying include or exclude list. |
| `toggle_ssl_proxying_domain` | no | no | yes | no | Enable or disable SSL Proxying for a specific domain without removing it. |
| `delete_rule` | no | yes | no | no | Delete a debugging rule by its ID and type. |
| `toggle_rule` | no | no | yes | no | Enable or disable a single debugging rule by its ID and type. |
| `update_breakpoint` | no | no | no | no | Update an existing breakpoint rule's properties. |
| `update_map_local` | no | no | no | no | Update an existing Map Local rule's properties. |
| `update_map_remote` | no | no | no | no | Update an existing Map Remote rule's properties. |
| `update_blacklist` | no | no | no | no | Update an existing Blacklist rule's properties. |
| `update_scripting_rule` | no | no | no | no | Update an existing Scripting rule's properties. |
| `update_reverse_proxy` | no | no | no | no | Update an existing Reverse Proxy entry's properties. |
| `create_allow_list` | no | no | no | no | Create an Allow List (whitelist) rule to only show matching traffic. |
| `update_allow_list` | no | no | no | no | Update an existing Allow List (whitelist) rule. |
| `create_network_condition` | no | no | no | no | Create a Network Condition rule to simulate slow or lossy networks for matching URLs. |
| `list_network_conditions` | yes | no | no | no | List all Network Condition (throttling) rules with their IDs. |
| `update_network_condition` | no | no | no | no | Update an existing Network Condition rule. |
| `clear_session` | no | yes | no | no | Clear all captured flows from the current session. |
| `toggle_recording` | no | no | yes | no | Start or stop recording HTTP traffic. |
| `export_flow_curl` | no | no | no | no | Export a captured HTTP request as a cURL command that can be run in the terminal. |
| `export_flows` | no | no | no | no | Export captured HTTP/HTTPS flows to a HAR (HTTP Archive) or ProxymanLogv2 (Proxyman native) file on disk, with no 500-flow cap. |
| `filter_flows` | no | no | no | no | Filter captured HTTP/HTTPS flows using advanced filter criteria, including the local client app or remote-device nickname/IP. |
| `get_certificate_status` | yes | no | no | no | Get the status of Proxyman's root certificate (installed, trusted, expired, etc.), its PEM path (certificate_path, for NODE_EXTRA_CA_CERTS or SSL_CERT_FILE) and spki_sha256 (for Chromium's --ignore-certificate-errors-spki-list). |
| `install_certificate` | no | no | yes | no | Install the Proxyman root CA certificate. automatic adds and trusts it (macOS asks for the user's password). manual opens Keychain Access for the user. generate_only creates the CA if missing or expired and adds it to the login Keychain untrusted, with no dialog (headless): clients that trust certificate_path themselves (NODE_EXTRA_CA_CERTS, SSL_CERT_FILE, curl --cacert) or spki_sha256 (Chromium --ignore-certificate-errors-spki-list) are decrypted; Firefox needs run_guided_setup firefox. |
| `uninstall_certificate` | no | yes | no | no | Remove the Proxyman root CA certificate from the Keychain and clean up certificate files. |
| `inject_terminal` | no | no | no | no | Launch a terminal app with Proxyman proxy environment variables injected via AppleScript, enabling HTTPS traffic capture from NodeJS, Ruby, Python, Go, and other CLI tools. |
| `get_terminal_manual_command` | yes | no | no | no | Get a bash source command that can be pasted into any terminal to manually set proxy environment variables for capturing HTTPS traffic. |
| `answer_setup_question` | yes | no | no | no | Answer setup questions such as how to capture HTTPS from iOS, Android, browsers, runtimes, localhost, VPN, Atlantis, Flutter, React Native, and similar targets. |
| `search_docs` | yes | no | no | no | Find setup, troubleshooting and debugging tool guides with their official documentation links. |
| `list_setup_workflows` | yes | no | no | no | List the supported setup workflows Proxyman MCP can guide users through. |
| `list_popular_workflows` | yes | no | no | no | List popular setup workflows using Proxyman's curated fallback ranking. |
| `open_proxyman_screen` | no | no | yes | no | Open a specific Proxyman guide or setup screen in the running macOS app. |
| `run_guided_setup` | no | no | no | no | Run a safe existing one-click automation in Proxyman for browsers or Android emulators. |
| `list_reverse_proxies` | yes | no | no | no | List configured Reverse Proxy entries with their IDs. |
| `create_reverse_proxy` | no | no | no | no | Create a Reverse Proxy entry so a localhost or custom local port can be routed through Proxyman. |
| `generate_code` | no | no | no | no | Generate code from a captured HTTP flow in any of 18+ languages/frameworks. |
| `create_dns_spoofing` | no | no | no | no | Create a DNS Spoofing rule to redirect a hostname to a different IP address. |
| `list_dns_spoofing` | yes | no | no | no | List all DNS Spoofing rules with their IDs and enabled status. |
| `update_dns_spoofing` | no | no | no | no | Update an existing DNS Spoofing rule's hostname, remote address, or enabled state. |
| `get_external_proxy` | yes | no | no | no | Get the current External Proxy (upstream proxy) configuration for HTTP, HTTPS, SOCKS, and PAC. |
| `set_external_proxy` | no | no | yes | no | Configure an External Proxy (upstream proxy) setting for a specific protocol kind. |
| `toggle_no_caching` | no | no | yes | no | Toggle the No Caching feature which strips cache-related headers from requests and responses. |
| `inject_electron` | no | no | no | no | Launch an Electron app with Proxyman proxy configuration injected for HTTPS traffic capture. |
| `toggle_tool` | no | no | yes | no | Enable or disable an entire debugging tool/feature in Proxyman (e.g., breakpoint, map_local, scripting, blacklist, etc.). |
| `list_tool_status` | yes | no | no | no | List the enabled/disabled status of all Proxyman debugging tools and features. |
| `open_proxyman` | no | no | yes | no | Launch Proxyman if it is not running and wait until its MCP server answers. headless true starts it with no window, Dock or menu bar icon: the proxy records and every MCP tool works, and the instance quits once no MCP session uses it. headless false on a running headless instance shows its window. |
| `quit_proxyman` | no | yes | no | no | Quit the Proxyman macOS application. |
| `list_pending_breakpoints` | yes | no | no | no | List requests and responses paused by Breakpoint rules and waiting in Proxyman's Breakpoint window. |
| `resolve_breakpoint` | no | yes | no | no | Finish a paused breakpoint, like the Execute, Cancel and Abort buttons. execute sends it with any edits (pass url, method, headers, set_headers, remove_headers or body for a request; status_code, headers or body for a response); cancel sends the original unedited message; abort drops the connection or returns the status set by breakpoint.abort_behavior. |
| `get_settings` | yes | no | no | no | Read Proxyman's app settings: proxy port, LAN access, system proxy at launch, bypass list, SOCKS5, access control, certificates, TLS key logging, recording, memory cleanup, Breakpoint/Scripting/Compose options, appearance and privacy. |
| `update_settings` | no | no | yes | no | Change one or more Proxyman settings by key, e.g. {"proxy.port": 9091, "appearance.theme": "dark"}. |
| `get_license_status` | yes | no | no | no | Read whether Proxyman Pro is active: edition (direct or Setapp), expiry, update window and remaining days. |
| `repeat_flows` | no | no | no | no | Send captured requests again, like Repeat in the request list (max 20, one after another, for at most 150 s per call: requests not started by then are reported as not sent, so repeat only those again). |
| `annotate_flows` | no | no | yes | no | Comment on, highlight or strike through flows, like the Comment and Highlight menu items. |
| `get_flow_as` | yes | no | no | no | Return flows as text, like the Copy menu: url, curl, httpie, raw (raw request and response), request_headers, response_headers, request_body, response_body (pretty-printed), csv or markdown (table). |
| `query_flow_body` | yes | no | no | no | Run a jq filter on a flow's JSON body, e.g. .data.items[] \| .id. |
| `save_flow_body` | no | no | yes | no | Save a flow's decoded request or response body to a file, like Export > Response Body. path is a new file, or a folder for an automatic name. |
| `save_session` | no | no | yes | no | Save the selected tab's whole session (requests, pins, saved requests) as a .proxymansessionv2 file, like File > Save Session. |
| `open_session_file` | no | no | no | no | Open a .proxymansession, .proxymansessionv2, .proxymanlog, .proxymanlogv2, .har, .chlsj or .chlz file in Proxyman, like File > Open. |
| `close_session_file` | no | no | yes | no | Headless only: stop reading the file open_session_file opened, so get_flows and the other flow tools read the live session again. |
| `export_rules` | no | no | yes | no | Export the rules of every debugging tool (Map Local, Map Remote, Breakpoint, Scripting, Block/Allow List, SSL Proxying, Network Conditions, Reverse Proxy, DNS Spoofing, Protobuf) to a JSON file in the proxyman-cli format. |
| `import_rules` | no | yes | no | no | Import a rules file made by export_rules or proxyman-cli export into the running app. append keeps existing rules; override replaces every tool's rules. |
| `list_ios_simulators` | yes | no | no | no | List booted iOS Simulators (name, UDID, runtime) from xcrun simctl. |
| `install_ios_simulator_certificate` | no | no | yes | no | Install and trust the Proxyman root certificate on every booted iOS Simulator, or for Xcode Previews, like the iOS Simulator setup screen. |
| `get_flow_filter` | yes | no | no | no | Read the filter of the request list the user is looking at: protocol (all, http, https, websocket, http1, http2), content types, status code classes and the text filter rules. combination is and, or, or mixed: in mixed, each rule after the first has an operator (and / or) joining it to the rule above, and AND is applied before OR. get_flows and filter_flows ignore this filter. |
| `set_flow_filter` | no | no | yes | no | Change what the user sees in the request list, like the filter bar and the text filter (⌘F). |
| `delete_flows` | no | yes | no | no | Delete requests from the selected tab, like Delete in the request list: they disappear from every folder (All, apps, domains, pins) and their open connections close. |
| `diff_flows` | yes | no | no | no | Compare two flows like the Diff window: a unified diff of their raw requests or responses (headers and pretty body), with added and removed line counts. |
| `pin_flows` | no | no | yes | no | Pin the domains of flows to the Pinned folder in the sidebar, like Pin in the request list. |
| `save_flows` | no | no | no | no | Save requests into the Saved folder (kept on disk across sessions), or into one of its subfolders, like Save this Request. |
| `list_custom_columns` | yes | no | no | no | List the request list's custom columns (headers, query keys, jq and JSONPath values from bodies), with whether each is shown and whether it is built in. |
| `update_custom_column` | no | no | yes | no | Add a custom column to the request list (shown at once), show or hide one, or remove one you added, like the Custom Column window. name is a header name, query key, jq filter or JSONPath, depending on source. |
| `list_previewer_tabs` | yes | no | no | no | List the tabs of the request and response panels (JSON, Treeview, Summary, Timing, Connection Log, custom tabs and more) and the built-in tabs that can be added. |
| `set_previewer_tab` | no | no | yes | no | Add or remove a built-in tab of the request or response panel (tab), or show or hide one of your custom tabs (custom_tab), like the + menu of the panels. |
| `list_protobuf_schemas` | yes | no | no | no | List the Protobuf schema files (.desc) imported in Tools > Protobuf and the message types they define, for create_protobuf_rule. |
| `import_protobuf_schema` | no | no | yes | no | Import a Protobuf descriptor set (.desc) into Proxyman, like the + button of Protobuf > Schemas, so its message types decode bodies. |
| `delete_protobuf_schema` | no | yes | no | no | Remove an imported Protobuf schema file. |
| `create_protobuf_rule` | no | no | no | no | Create a Protobuf rule: requests matching url are decoded with message_type (and responses with response_message_type when set). |
| `update_protobuf_rule` | no | no | yes | no | Change a Protobuf rule. |
| `decode_protobuf_body` | yes | no | no | no | Decode a flow's Protobuf or gRPC body to JSON text, like the Protobuf tab. |
| `list_devices` | yes | no | no | no | List where the selected tab's traffic comes from: apps on this Mac, iOS Simulators, remote devices (iPhone, Android, other computers using the proxy over Wi-Fi) and Atlantis devices, each with a flow count. |

## Verification and scope

Read the corresponding inventory/status after mutations; a successful call does not prove captured traffic behavior. See [workflows](mcp-workflows.md) for pause resolution, replay consent, pagination, source switching, and rule-folder scope; see [request/response rules](request-response-rules.md) for matching and edits.

Read `docs://automation/agent-control` for row actions, settings, backups and Protobuf; `docs://automation/headless` for file sessions; `docs://http2/overview` before protocol changes; `docs://network-extension/overview` before capture installation or switching. If absent in discovery, use the exact GUI operation or version-matched CLI help only if that operation is supported; never simulate it by sending traffic or changing another setting.
