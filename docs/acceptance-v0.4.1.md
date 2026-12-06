# AI Notify 0.4.1 validation

The desktop workbench provides activity, session traces, capture and delivery, Hook management, connections and devices, and appearance. Confirmed events can be delivered over a self-hosted Relay to the Android and Wear OS clients.

## Local acceptance

| Area | Verified behavior |
| --- | --- |
| Windows | Clean install, upgrade, rollback and re-upgrade. Native Codex Hook callbacks were checked on every installer phase. |
| Local collection | Codex Desktop's bundled runtime and the standalone CLI were tested with an isolated model. The compatibility Hook group records prompt submission metadata for Grok Build Desktop and Cursor CLI. |
| Delivery | Relay receipts were checked for completion, silent synchronization, and deduplication. Incomplete and failed turns are represented in the trace. |
| Android and Wear OS | The development candidate passed 25 direct, 27 system-pairing and 13 same-Wi-Fi emulator checks. Pairing was exercised across phone restart and reconnect, including backlog recovery. |
| Linux | The Collector and Relay were built on Linux x86-64. A local smoke test exercised the installed shell Hook, offline recovery, and UTF-8 notification payloads. |

The Tauri desktop workbench targets Windows, macOS and Linux. Native desktop installation acceptance for v0.4.1 currently covers Windows. Native macOS and Linux desktop acceptance is pending.

Windows, Android and Wear OS distributions undergo separate signing and exact-artifact verification for release. The emulator report covers development builds and isolated services. Hook authorization and production credentials are left to the operator's deployment.

## Component documentation

- [Desktop workbench and Collector](https://github.com/JerrySkywalker/ai-notify-agent)
- [Android and Wear OS clients](https://github.com/JerrySkywalker/ai-notify-android)
- [Relay protocol](https://github.com/JerrySkywalker/ai-notify-relay/blob/main/docs/protocol.md)
- [GitHub Releases](https://github.com/JerrySkywalker/AINotify/releases)
