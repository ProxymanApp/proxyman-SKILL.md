# Proxyman Skill Coverage

Public-contract refresh reviewed on 2026-12-17 for macOS 26.7.0 build 260700 / CLI 1.11.0. The earlier 2026-08-21 source-based audit is preserved separately below; it is not a current implementation certification.

See [routing evaluations](EVALS.md) for direct, indirect, incomplete, safety, and non-trigger cases.

## Requirement Checklist

| Requirement | Primary skill | Coverage |
|---|---|---|
| Every macOS App Settings tab | `proxyman-app-settings` | General, Workspace, Appearance, Privacy, Tools, GitHub, Products, MCP, and Advanced; every reviewed visible control/action, build and license gates, shared/disabled settings, external/account effects, GUI/MCP/CLI boundaries, verification, restart behavior, and rollback. |
| Root/custom certificates, diagnostics, and destructive recovery | `proxyman-certificates-recovery` | Generated CA automatic/manual installation and trust; custom root/server/client role selection, formats, matching, replacement, GUI/MCP/CLI boundaries, passphrase handling, live-connection interruption, Copy Debug Info, Debug Mode, Reset Network Proxy, Help Advanced folders/actions, exact Factory Reset scopes, external backups, and post-reset verification. |
| Entire reviewed Proxyman MCP surface | `proxyman-traffic-debugging` | 119 discovered tools, 19 static resources, one resource template, five prompts and exact annotation sets; paused resolution, flow identity/cursors, Diff/JQ, folders, replay, archive/headless sources, exports and disclosure boundaries. |
| Fetch docs for debugging tools and provide step-by-step GUI/MCP/CLI guidance | `proxyman-debugging-tools` | Live `llms.txt` discovery, direct Markdown fetch, official citations, capability mapping, all 125 indexed pages linked across the package, missing-capability boundaries, verification, and rollback. |
| Deep Breakpoint, Map Local, Map Remote, and Scripting workflows | `proxyman-debugging-tools`, `proxyman-traffic-debugging`, `proxyman-cli` | Tool-selection criteria, matching defaults, full GUI/MCP/CLI boundaries, literal/captured/file/directory mapping, Host/TLS routing, Breakpoint interaction, script body/runtime/platform rules, observable matched-tool behavior, positive/negative verification, rollback, and failure triage. |
| Atlantis, Protobuf, Network Conditions, Compose/Repeat, TLS Key Logging, and Reverse Proxy | existing capture/debugging/traffic/CLI skills | Purpose and selection boundaries, detailed GUI workflows, exact MCP/CLI parity limits, verification, rollback, Atlantis integration/troubleshooting, Protobuf descriptor/message setup, replay semantics, throttling scope, Reverse Proxy mapping, and source-grounded TLS-key/Wireshark handling. |
| License activation, unlink, revoke, transfer, seats, and License Manager | `proxyman-license-management` | GUI/CLI/portal routing, key secrecy, remote-device removal, local-vs-remote verification, corporate proxy, and failure triage. |
| Complete reviewed `proxyman-cli` use | `proxyman-cli` | Version-matched help, all 26 top-level commands and 11 rule groups, 77 rule action help paths, HTTP policy, Network Extension, Factory Reset, imports/exports, logs, certificates, license, safety, and execution reporting. |
| HTTPS capture for common devices, runtimes, and frameworks | `proxyman-https-capture` | All 28 indexed device/automatic/Atlantis/Windows setup pages linked in the snapshot; macOS/Windows/Linux, Apple devices/simulators/tvOS/watchOS, Android physical/emulator with adb/Magisk, browsers, Node/Python/Ruby/Go/Java/Rust, React Native/Flutter, Docker/WSL, Electron, Next.js, HTTP clients, VPN/Atlantis, and localhost. |
| Install and connect prerequisites | `proxyman-download-setup`, `proxyman-mcp-setup` | Desktop installation, bridge discovery/configuration, managed MCP state, handshake lifecycle, verification, and routing into specialist skills. |

## Public Evidence Reviewed — 2026-12-17

- Complete paginated MCP discovery: 119 tools with annotations, 19 resources, one resource template and five prompts with required/optional arguments. Annotation counts: read-only 40, destructive 16, idempotent 28, open-world 1; flags are not permission grants.
- Read-only version metadata and CLI root/rules/leaf help: macOS 26.7.0 build 260700 / CLI 1.11.0, 26 top-level commands and 11 rule groups.
- Official [documentation index](https://proxyman.com/docs/llms.txt): 125 indexed pages; linked automation, headless, HTTP/2, Network Extension, Scripting and setup contracts, plus official Atlantis sources.
- Every skill was audited, including unchanged references and agent metadata. Existing controls and historical implementation details without a public delta were retained, not re-certified from private sources.
- `EVALS.md` retains the upstream routing-table format and adds current/missing-capability regressions, including Map Remote original-URL versus Host preservation. Synthetic retrieval/application evaluations and static inventory checks do not constitute runtime testing of every operation.
- No captured traffic, private app sources, device access, installation, settings/rule changes, replay, or publication were used for this refresh. Advertised capabilities remain distinct from tested behavior.

## Historical Evidence — 2026-08-21

The following is the prior audit's evidence record, retained as dated context only. No private source inspection was performed for the 2026-12-17 refresh. Current public discovery supersedes its old interface counts and automation limitations.

- `NSProxy/mcp-server/MCPServer.swift`: tool schemas, annotations, resources, prompts, strict validation, CLI help, and bridge behavior.
- `NSProxy/ProxymanCore/ProxymanCore/Core/Services/MCPHTTPServer/MCPSetupKnowledgeBase.swift`: target workflows, built-in setup index, Android automation, Magisk consent/revert, and CLI guidance.
- `ToolService.swift`, `HTTPHandler.swift`, `ExchangeHandler.swift`, and flow debugging-tool metadata: Map Local/Remote/Scripting/Breakpoint selection, composition, request/response execution order, mock/local upstream bypass, and observable tool ordering.
- `NSProxy/ProxymanCore/ProxymanCore/Core/Services/TLSKeyLogging/TLSKeyLoggingService.swift`, TLS configuration factory, GUI, and tests: key-log scope, file/folder behavior, persisted state, output evidence, and GUI-only boundary.
- app-side MCP provider/source-list code: active workspace/sidebar flow collection, deduplication, saved/imported/Atlantis/remote sources, and client metadata.
- `NSProxy/proxyman-cli/main.swift`, `RuleCommandCLI.swift`, and license CLI implementation: top-level commands, rule families, MCP state, and activation/unlink semantics.
- `Preferencer.swift`, the Preferences storyboard, all nine preference controllers/SwiftUI views, and their backing configuration/services: exact tab order, current controls, persistence, license/build gates, external destinations, disabled/coming-soon behavior, and observable side effects.
- certificate dashboard/custom-certificate controllers, `CertificateService`, `CustomCertificatesService`, `CertificateImporter`, `RootCertificateManager`, `AppDebugger`, Help-menu wiring, and certificate CLI commands: root trust/import behavior, server/client roles and matching, live-connection closure, diagnostic state, reset scopes, backup deletion, and interface boundaries.
- `https://docs.proxyman.com/llms.txt`, current Breakpoint/Map Local/Map Remote/Scripting pages, and the official Atlantis repositories: 119 official pages at review time plus current modification workflows, instrumentation integration, and limits.
- `EVALS.md`: direct, incomplete, safety, and negative routing cases covering all Settings tabs and the requested advanced features, including feature-specific execution and failure boundaries for Breakpoint, Map Local, Map Remote, and Scripting.

## Coverage Boundary

The package routes ordinary Proxyman setup, App Settings, certificate/recovery, capture, traffic-debugging, automation, and license-management requests to live product discovery. This audit does not establish a measured percentage of user-request coverage.

It intentionally does not:

- hardcode every MCP schema or CLI flag when the running/installed build can provide exact versioned data;
- claim MCP/CLI parity for GUI-only features;
- automate authenticated License Manager actions without a documented API;
- bypass certificate pinning or root physical devices by default;
- guarantee platform-specific actions when the live server/build does not expose them;
- treat the bundled MCP setup knowledge base as the complete public documentation site.

## Maintenance Checklist

When the product changes:

1. Compare MCP `tools/list` with the tool catalog and add/remove entries and workflow semantics.
2. Compare resources/prompts discovery with the resources reference.
3. Compare `proxyman-cli --help` and `rules --help` with the CLI catalogs.
4. Re-fetch `llms.txt`; update only routing snapshots because the skill must still fetch live pages at use time.
5. Recheck official Atlantis sources and public TLS Key Logging/settings contracts; use the installed UI where discovery lacks a capability.
6. Recheck License and License Manager behavior without freezing price/seat/term facts.
7. Re-inventory public Settings metadata and installed UI controls; preserve dated historical claims when no accessible current source can verify them.
8. Recheck public certificate/recovery docs and version-matched CLI help before changing trust, matching, diagnostics, or Factory Reset claims.
9. Re-run every skill validator, local-link check, source-to-catalog counts, and `git diff --check`.
