# AINotify Desktop UI reference for v0.4.1-dev.20

This reference describes the desktop workbench and shows how a notification reaches the phone and watch. [Source index](SOURCE-INDEX.md) links to the exact Agent revision. The screenshots show synthetic test sessions, an isolated Relay, and Android and Wear OS emulators.

## Desktop workbench

The collapsible sidebar keeps six destinations available. Activity tracks delivery and links back to the matching session. Sessions and traces shows the execution history. Capture and delivery controls which events to collect and deliver. Hooks manages supported client integrations. Connection and devices handles Relay settings and enrollment. Appearance controls language, theme, and accent.

The trace view can stay in the main window or open in a separate window. Select a client to narrow the session list, and then select a session. Time and event filters share a row. The vertical event list and horizontal timeline scroll inside the window. The event inspector starts collapsed and opens when more detail is needed.

Capture and delivery rows identify the client, normalized event, native event name, available capture methods, and whether the source is ACP or a client-specific adapter. Select rows to apply a batch change. A Stop observation can appear while the native terminal state is still pending.

| Screen | What to look for |
| --- | --- |
| [Session trace](screenshots/desktop-session-trace.png) | Client and session selection, time and event filters, and a collapsed inspector |
| [Delivery receipt](screenshots/desktop-delivery-receipt.png) | Capture, queue, Relay confirmation, event ID, and a link to the session trace |
| [Relay retention](screenshots/desktop-relay-retention.png) | Policy limits and a cleanup preview before applying the policy |
| [Device enrollment](screenshots/desktop-enrollment-collapsed.png) | On-demand phone enrollment below the Relay setup |

## Phone and Wear OS

The phone can link to the watch and display the result when the watch applies a setting. The watch asks the user to confirm the link. Notifications and replies use separate surfaces so the user can open the full reply when needed.

| Screen | What to look for |
| --- | --- |
| [Phone settings applied to Wear](screenshots/phone-watch-settings.png) | The watch confirms the applied revision on the phone |
| [Wear confirmation](screenshots/wear-confirm-link.png) | Approve or decline on the watch before linking |
| [Phone completion notification](screenshots/phone-completion-notification.png) | The Android notification shade shows a test completion |
| [Wear reply preview](screenshots/wear-replacement-relay.png) | A preview and a separate control to read the full reply |
