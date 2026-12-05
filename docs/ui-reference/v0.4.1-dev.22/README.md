# AINotify Desktop sidebar reference for v0.4.1-dev.22

The Windows main window places the sidebar toggle in the title bar, directly above the navigation icons. The title bar shows only the toggle arrow on the left. The page heading identifies the current section.

![Expanded sidebar on Sessions and traces](media/sidebar-expanded.png)

![Collapsed sidebar on the same page](media/sidebar-collapsed.png)

[Watch the six-second recording](media/sidebar-toggle.mp4) · [Narrow window expanded](media/sidebar-narrow-expanded.png) · [Narrow window collapsed](media/sidebar-narrow-collapsed.png) · [Source index](SOURCE-INDEX.md)

## Interaction

- The toggle and the navigation icons use the same left column. A 220 ms width transition reveals or clips labels while their opacity changes. Rapid repeated toggles reverse from the current position.
- The main window stays fixed. The content area takes the space released by the sidebar. Collapsing the sidebar preserves the current page, session and filters.
- Tab moves through the title-bar and navigation controls. Enter and Space activate the toggle. Icon-only controls keep accessible names. The width transition is disabled when the system requests reduced motion.

## Windows evidence

The screenshots show the same Windows client, window and page using an isolated local-model test conversation. The approved preview sampled 263 Win32 frames and 474 WebView layout frames at 144 DPI. The toggle and all six navigation icons stayed at X = 26 CSS pixels. The Win32 outer rectangle remained 1627 × 1063 physical pixels during the full-size animation. A separate 480 × 420 CSS-pixel test covered narrow-window layout, keyboard navigation and reduced motion. The H.264 recording captures the live WebView2 composition, including expansion, collapse and quick reversals.

The dev.22 NSIS payload was then tested on Windows with the same fixture. A further 264 Win32 frames and 460 WebView frames confirmed the same axis, unchanged window rectangle, and accessibility checks. The media above are the original approved preview captures.
