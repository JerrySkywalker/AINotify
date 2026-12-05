# Source index

The AINotify Agent reference uses commit [`d56ce1d6ed887f90b839cc7d03649eec4b7143f5`](https://github.com/JerrySkywalker/ai-notify-agent/commit/d56ce1d6ed887f90b839cc7d03649eec4b7143f5). These links use that revision so the reference stays reproducible. The [interaction guide and screenshots](README.md) describe the corresponding screens.

| Area | Source |
| --- | --- |
| Desktop build and architecture | [Desktop README](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/README.md) |
| Sidebar, activity, settings, and appearance | [App.svelte](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/App.svelte) |
| Sessions, event list, timeline, and inspector | [TraceWorkbench.svelte](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/TraceWorkbench.svelte) and [trace-view.ts](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/trace-view.ts) |
| Capture and delivery matrix and batch controls | [CaptureSources.svelte](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/CaptureSources.svelte) and [capture_catalog.rs](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/src/capture_catalog.rs) |
| Hook management and native source names | [CodexHooks.svelte](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/CodexHooks.svelte) and [codex_lifecycle.rs](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/src/codex_lifecycle.rs) |
| Relay retention configuration and cleanup | [RelayManagement.svelte](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/RelayManagement.svelte) |
| Typography, color, and responsive layout | [app.css](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/app.css) and [i18n.ts](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/i18n.ts) |
| Tauri bridge and native window layout | [bridge.ts](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src/bridge.ts), [commands.rs](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src-tauri/src/commands.rs), and [window_chrome.rs](https://github.com/JerrySkywalker/ai-notify-agent/blob/d56ce1d6ed887f90b839cc7d03649eec4b7143f5/desktop/src-tauri/src/window_chrome.rs) |
