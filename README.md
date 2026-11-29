# GameLink WPF Preview v0.5
.NET 10 Windows WPF. Build: `dotnet build GameLink.Preview.csproj`; run: `dotnet run -c Release`.

Daily-driver settings milestone, based on validated v0.4.1. Exit production GameLink before monitoring, especially before enabling automatic startup. Preview writes only to `%AppData%\GameLink-WPF-Preview`; production browsing remains read-only. No automatic production settings or queue import. Settings saved atomically, passwords and RA keys protected with Windows DPAPI CurrentUser. Save and restart to apply changes to running services. First run auto-monitor and delivery are disabled. Delivery disabled records no-route events, not a deferred backlog. Existing pending preview events retain their destinations; enabling delivery resumes them. Connection test uses GetActions and does not execute actions. Automatic monitoring can start even when Streamer.bot is offline; retry timer reconnects. Steam offline recovery options restored; first scan still establishes baseline. Do not run multiple instances.

## Test
1. Save credentials, routes, RA options and auto-monitor; restart and confirm fields persist. Inspect settings.json for encrypted fields, not plaintext secrets.
2. Test connection and action discovery; assign generic or individual action IDs. Verify notifications using existing actions.
3. Start with Streamer.bot offline; generate events, reconnect and verify delivery. Test restart with pending events. Acknowledgement loss can cause duplicate delivery.
4. Test Steam offline recovery disabled, individual and summary; verify no historic flood on first scan.
5. Confirm RA leaderboard and presence forwarding switches and existing Insights behaviour.
6. Confirm production settings and databases unchanged.

## Limitations
Windows build/runtime not tested in authoring environment. Settings changes require restart. Tray, Windows login startup, replay UI, manual library hiding, full settings parity, production migration, report export and personal record import remain outstanding. Preview history and analytics retain prior limitations. No new event contract changes intended.

## Preview v0.5.1 — Streamer.bot onboarding
Settings includes an optional starter pack (Streamer.bot 1.0.7+), copy/import-file export and an offline HTML variable reference. Import manually before connection discovery; the original pack is bundled byte-for-byte. Fill starter routes is explicit and does not enable delivery or save. Verify discovered IDs before saving. Generic routing is selected by that helper to avoid duplicate notifications. Existing settings are unchanged unless saved. The reference is inherited from v0.4.2 with preview scope noted; review event contracts and starter pack on each release. No automatic import or execution.

Testing: copy the pack and import in Streamer.bot 1.0.7+, export and compare the file, open the HTML offline, verify action discovery and starter routes, test both themes and confirm existing settings are unchanged when skipping setup. Windows build/runtime not verified here.

## Preview v0.5.2
Separate single-instance settings window with category navigation and fixed footer. Action routes retain IDs internally, display cached names, and expose a copy-link button. Discover resolves saved IDs; starter helper queries actual imported actions, preferring original ID then unique exact name, preserving routing mode. Unmatched routes are retained. Button and combo templates use theme resources. Theme choice saved via settings. Monitoring changes still require restart. Tray/startup and full control styling deferred. Test existing settings, imported actions with changed IDs, missing/renamed actions, offline names, clipboard, both themes, DPI and settings cancel/apply. Windows build/runtime not verified.

## Preview v0.5.2.1 — build hotfix
Explicit WPF markup items and removal of redundant ProtectedData package reference. Extract to a fresh folder; run dotnet build GameLink.Preview.csproj. If rebuilding in an existing folder, close Visual Studio and delete bin and obj first. Windows markup compilation has not been verified.

## Preview v0.5.2.2 — layout hotfix
Button hover and combo item selection no longer change border thickness. Route editors retain a single editable name field with a fixed-width arrow-only action picker and GUID copy button. The picker list uses action names, and selection clears the picker display while retaining the assigned name and ID. Test repeated hover, manual name to discovered action, repeated selection, clipboard, and both themes at multiple DPI settings. Windows compilation and runtime not verified.

## Preview v0.5.3 — visual library and Insights
Achievement detail cards now show cached badges, descriptions, known dates and rarity, with spoiler reveal/hide, copy and search/filter controls. Missing artwork uses a placeholder; no new badge downloads are initiated by browsing. Insights adds session counts and chronological submission charts (raw score units), with ranked results only when comparison direction is known. Technical observations remain collapsed. Normal saved-link status labels are hidden; discovery warnings remain visible. Monitoring engines unchanged. Background/tray work and historical progression remain deferred. Windows compilation and visual testing required.

## Preview v0.5.3.1 — presentation refinement
- Compact achievement header and cards, responsive columns at approximately 350 DIP per column, no selection chrome. Search hints and clear buttons for library and detail.
- Session graphs have raw-score axes, numbered submissions, gridlines, hover tooltips with formatted score and local timestamp, and a session-best step line only when comparison direction is known.
- RA library counts derive from earned dates when the cached achievement list matches the advertised total; hardcore counts towards overall softcore completion. Partial lists retain API counts. No changes to forwarded events.
- Test at 924 × 729 DIP, narrower and wider widths, both themes, 100–200% DPI, hidden reveal/copy, large libraries, RA counts, charts with equal scores and unknown direction.
- Remaining: formatted chart axes, time-based plotting, cross-session records, game-level leaderboard summaries, virtualization and tray. Windows build/runtime not verified in packaging environment.

## Preview v0.5.3.2 — achievement showcase
- Independent game and achievement sort preferences saved atomically in `view-sorts.json` in preview storage. Recent play uses available recorded lifecycle events, not Steam lifetime playtime. Unknown values sort last; lifetime most-played is not offered yet.
- Reveal all and Hide all apply to the current game; spoilers reset when leaving its detail view. Hidden names and rarity are not used for sorting until revealed.
- Cached header artwork, completion percentages, consistent Hardcore unlocked labels, theme-aware crimson Hardcore text and rarity accents on earned cards only.
- Fixed border dimensions, bounded decoded badge cache, debounced achievement search and attempted scroll offset restoration. WrapPanel remains nonvirtualized.
- Test at 926×720 and 1264×720 DIP, both themes including live theme switching, all sorts and restart persistence, missing dates/rarity, reveal/hide, narrow header and Revolution Idle. Monitoring, delivery and Insights unchanged.

## Preview v0.5.3.3 — achievement scaling
- Achievement details use a recycling VirtualizingStackPanel of responsive rows. Only realised rows create cards; changing width within a column count does not regroup. Search remains debounced; sorting and spoiler operations regroup data. Scroll offset is restored approximately, not by achievement identity.
- Settings > Achievements restores rarity thresholds, inline validation and defaults. Invalid edits cannot be saved; invalid persisted ranges fall back to defaults without rewriting the file. Apply updates active provider settings and visible cards; other monitoring settings still require restart.
- Test Revolution Idle opening, resizing, clearing search, scrolling, sorting, reveal/hide, theme switching and memory. Verify thresholds in both themes and new events; existing history is unchanged. Windows build/runtime not verified in this environment.

## Preview v0.5.4 — everyday usability evaluation
- Strict rarity input (0.01–99, two decimal places, descending), live colour distribution and inline validation. Invalid persisted thresholds recover to defaults.
- Tray open/settings/exit, close/minimise options, start minimised, per-user startup registration, single instance per Windows session and window bounds persistence.
- Simplified header, monitoring/delivery status, recent accomplishments, manual hide/show library filter. Unknown Steam titles remain visible; automatic classification is not yet implemented.
- Manual replay from history using active routing; explicit confirmation, no presence replay. Rejected archive management and delivery-attempt UI are not yet restored.
- Pause/resume, support bundle, migration and full 0.4.2 parity remain outstanding. Preview data remains isolated; exit production before enabling monitoring.
- Windows build/runtime not verified in preparation environment. Test startup from a stable executable path, tray exit, duplicate launch, rarity invalid inputs and restart, hidden game persistence, replay on a test action.

## v0.5.5 — beta baseline candidate (internal evaluation)
- Controller icon in executable, window and tray; connector green when monitoring, grey when stopped, yellow when delivery reconnects, red on monitoring startup failure. Not a comprehensive platform health indicator.
- Native DWM theme chrome, with fallback on older Windows.
- Library visibility selector aligned; hide/restore refreshes the existing view.
- Accomplishments show recorded event type, cached artwork, available score/rank/description, and current rarity thresholds. Missing historical fields are omitted. No new network requests.
- Local delivery attempt history accessible from Event History.
- Still outstanding: safe pause/resume, automatic application classification, rejected archive management, support bundle, migration/onboarding and standalone beta packaging. Not a public-ready parity release.
