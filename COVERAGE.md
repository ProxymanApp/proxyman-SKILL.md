# Proxyman Skill Coverage

Reviewed on 2026-08-21 against the Proxyman source tree and the live official documentation index.

See [routing evaluations](EVALS.md) for direct, indirect, incomplete, safety, and non-trigger cases.

## Requirement Checklist

| Requirement | Primary skill | Coverage |
|---|---|---|
| Every macOS App Settings tab | `proxyman-app-settings` | General, Workspace, Appearance, Privacy, Tools, GitHub, Products, MCP, and Advanced; every reviewed visible control/action, build and license gates, shared/disabled settings, external/account effects, GUI/MCP/CLI boundaries, verification, restart behavior, and rollback. |
| Root/custom certificates, diagnostics, and destructive recovery | `proxyman-certificates-recovery` | Generated CA automatic/manual installation and trust; custom root/server/client role selection, formats, matching, replacement, GUI/MCP/CLI boundaries, passphrase handling, live-connection interruption, Copy Debug Info, Debug Mode, Reset Network Proxy, Help Advanced folders/actions, exact Factory Reset scopes, external backups, and post-reset verification. |
| Entire Proxyman MCP and all current actions | `proxyman-traffic-debugging` | All 70 reviewed tools, 15 static resources, one resource template, five prompts, exact annotation sets/safety, workspace flow semantics, common workflows, verification, and errors. |
| Fetch docs for debugging tools and provide step-by-step GUI/MCP/CLI guidance | `proxyman-debugging-tools` | Live `llms.txt` discovery, direct Markdown fetch, official citations, capability mapping, all 119 official pages explicitly linked in the reviewed snapshot, GUI-only boundaries, verification, and rollback. |
| Deep Breakpoint, Map Local, Map Remote, and Scripting workflows | `proxyman-debugging-tools`, `proxyman-traffic-debugging`, `proxyman-cli` | Tool-selection criteria, matching defaults, full GUI/MCP/CLI boundaries, literal/captured/file/directory mapping, Host/TLS routing, Breakpoint interaction, script body/runtime/platform rules, multi-tool selection order, positive/negative verification, rollback, and failure triage. |
| Atlantis, Protobuf, Network Conditions, Compose/Repeat, TLS Key Logging, and Reverse Proxy | existing capture/debugging/traffic/CLI skills | Purpose and selection boundaries, detailed GUI workflows, exact MCP/CLI parity limits, verification, rollback, Atlantis integration/troubleshooting, Protobuf descriptor/message setup, replay semantics, throttling scope, Reverse Proxy mapping, and source-grounded TLS-key/Wireshark handling. |
| License activation, unlink, revoke, transfer, seats, and License Manager | `proxyman-license-management` | GUI/CLI/portal routing, key secrecy, remote-device removal, local-vs-remote verification, corporate proxy, and failure triage. |
| Complete `proxyman-cli` use | `proxyman-cli` | Version-matched help, all 23 reviewed top-level families, all 11 unified rule families/CRUD, imports/exports, logs, certificates, license, proxy/MCP state, safety, and execution reporting. |
| HTTPS capture for common devices, runtimes, and frameworks | `proxyman-https-capture` | All 28 indexed device/automatic/Atlantis/Windows setup pages linked in the snapshot; macOS/Windows/Linux, Apple devices/simulators/tvOS/watchOS, Android physical/emulator with adb/Magisk, browsers, Node/Python/Ruby/Go/Java/Rust, React Native/Flutter, Docker/WSL, Electron, Next.js, HTTP clients, VPN/Atlantis, and localhost. |
| Install and connect prerequisites | `proxyman-download-setup`, `proxyman-mcp-setup` | Desktop installation, bridge discovery/configuration, managed MCP state, handshake lifecycle, verification, and routing into specialist skills. |

## Evidence Reviewed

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

The package targets at least 90% of ordinary Proxyman setup, App Settings, certificate/recovery, capture, traffic-debugging, automation, and license-management requests by routing agents to live product discovery.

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
5. Recheck the official Atlantis repositories and the TLS Key Logging app source/UI while its public page remains incomplete.
6. Recheck License and License Manager behavior without freezing price/seat/term facts.
7. Re-inventory `Preferencer`, every preference controller/view, and the Preferences storyboard; update tab/build differences and only claim automation exposed by the live MCP/CLI.
8. Re-audit certificate controllers/services, Help > Advanced wiring, and `AppDebugger` before changing trust, matching, diagnostics, or Factory Reset claims.
9. Re-run every skill validator, local-link check, source-to-catalog counts, and `git diff --check`.
