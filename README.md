## v0.5.12.4 — Maintenance recovery preview

**Safe Mode:** Close GameLink completely (including the tray), hold either Shift key while launching until the recovery window appears, or launch `GameLink.exe --safe-mode` (Visual Studio: set the debug argument). Safe Mode opens a standalone recovery window without starting monitoring, notifications or artwork workers. It does not change saved monitoring preferences. Choose Exit to leave maintenance pending, or Cancel maintenance and continue to start normally. Interrupted replacements are rolled back first; if rollback cannot be confirmed, normal startup is blocked. Failed plans are archived beside the executable; `maintenance-report.txt` records diagnostic details (review paths before sharing). No automatic retry is performed. 

New backups write the verified manifest last without deleting a marker or renaming the directory. Restore requires a valid manifest; older incomplete markers are still rejected. Historical import opens source databases explicitly read-only, validates expected columns before scheduling, and inserts historical rows into staged databases using transactions. Semantic achievement deduplication and personal-best reconciliation remain deferred. Close the source application before importing. Test using disposable data.

## v0.5.12.3

Integrated backups now copy directly into a new destination with a backup-incomplete.txt marker, verify hashes, write the manifest and remove the marker last. Incomplete backups are rejected. Failed staging data is retained; migration directory moves retry up to four times. On backup failure, choose Yes to cancel the pending operation and continue with original data. Use a new destination for another backup. Test both artwork options, incomplete restore rejection, existing destination protection and migration rollback using disposable data. Windows runtime validation pending.

## v0.5.12.2

Storage has three internal views. Backup and transfer offer optional artwork; backup defaults to excluding it. Startup displays real file-copy progress. Copies use fresh writable files and cleanup preserves the original exception. Maintenance still requires exit and relaunch. Test read-only artwork, backup with and without artwork, restore, and storage switching using disposable data. Advanced merge, automatic restart and crash journal recovery remain pending.

# v0.5.10.1 incremental update

Steam Insights records newly observed signed-in Steam sessions, including games already running when monitoring begins (observation start, not actual launch). No historical reconstruction or restart session stitching. Cooldowns inherit global → integration → action; Discord inherits global → destination. Zero inherits; 0–3600 whole seconds. Duplicate Streamer.bot action targets share the longest explicit override. Cooldown state is in memory. Existing queued routes retain their action names; live connection changes still require restart. Event cards stretch and use reduced padding. Resume summaries and persistent hold are not implemented in this snapshot.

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

## v0.5.6 — Native Discord evaluation
Settings → Discord: enable, paste a Discord webhook URL, select events and appearance, send a labelled test message, save and restart. Discord works independently of Streamer.bot. Notifications are queued locally per webhook fingerprint; changing webhook does not redirect old messages. Pending payloads and receipts remain on disk. HTTP 429 and transient errors retry; invalid credentials retry slowly and log a warning. Ambiguous network failures can duplicate messages. No historical backfill or manual Discord replay. No live preview yet. Keep webhook URLs private. Existing Streamer.bot Discord scripts should be disabled if sending to the same channel. RA leaderboard notifications do not require Streamer.bot leaderboard forwarding. This is a source evaluation build, not compiled here.

## v0.5.7 — Discord destinations and manual sharing

Settings > Discord supports named webhook destinations with independent automatic event, platform, minimum rarity and RA Hardcore filters. Existing single-webhook settings migrate on load; save and restart to activate changes. Webhook secrets remain DPAPI encrypted. Each destination uses the existing webhook-fingerprint outbox and independent retry state. Removing or changing a webhook leaves its old queue on disk; restoring the same webhook can resume it. Duplicate enabled webhook URLs are rejected.

Optional heading, title and intro templates accept {game}, {achievement}, {leaderboard}, {platform}, {rarity}, {result}. Blank fields retain defaults. Preview uses the same embed builder and illustrative samples; artwork is represented by placeholders, and Discord layout is approximate. Test messages are explicitly labelled. Automatic filters do not apply to deliberate manual shares. Event history > Replay to Discord and unlocked achievement cards > Discord open a destination picker and preview before queueing. Existing Streamer.bot replay is unchanged. Historical tiles use matching event records when available, otherwise cached unlock data; missing historical details are omitted. Manual sharing does not create a gameplay event or change achievement counts. Repeated manual shares are intentional distinct messages. Pending delivery resumes during monitoring. No scheduled digests or tray health changes in this iteration.

## v0.5.8 — usability testing increment
Discord appearance controls now open in a separate designer; changes remain part of the parent Settings draft. Apply updates Discord destinations without restarting. Manual sharing has a fixed footer and bounded content-sized window. Preview uses local event artwork when available and sized visual placeholders otherwise. Storage includes preview artwork usage, cancellable Steam badge repair and preview-only artwork clearing. Diagnostics includes a bounded live activity feed and session debug toggle. Provider configuration, pause/resume, RA repair, full storage breakdown, support bundles and delivery management remain outstanding. Windows compilation not verified.

## v0.5.9 — consolidation increment
- Discord summaries read actual provider duration, count and points fields; RA mode completion and exact session-scoped Insights highlights are included where available. Historical event payloads remain unchanged. Optional per-destination accomplishment-only automatic summaries; manual sharing bypasses it.
- Local RA award signals retained for five minutes and session attribution checks active game/session identity. Late confirmations after session closure remain a limitation.
- Main diagnostics uses a virtualized severity-coloured list with search and level filter; Settings no longer duplicates the activity feed.
- Currently playing uses one or two columns based on available width (760 DIP threshold).
- Steam artwork requests serialized by URL stripe, failed requests cooled down for ten minutes, explicit repair resets cooldown. HTTP failures moved to debug. Missing upstream artwork may remain unavailable.
- Deferred: pause/resume, live Streamer.bot changes, persistent logging preferences, RA and per-game artwork repair, metadata URL investigation, support bundle, automated delivery tests. No Windows compilation performed in the packaging environment.

## v0.5.9.1
Structured theme-aware diagnostic rows, fixed-height-free activity workspace, shared achievement badge repair for Steam and RetroAchievements, game-card context menu, human-readable Discord durations and assembly-derived title. Diagnostics includes a temporary Discord delivery hold and pending file count. Hold is session-only, affects all queued destinations, does not cancel an in-flight request or block direct designer test messages. Restart releases hold automatically. No simulated HTTP errors. Repair covers achievement badges, not headers; completion refresh can reset library navigation.

## 0.5.10 incremental testing snapshot

Adds header/tray monitoring controls, in-memory notification hold, global or destination cooldowns (global takes precedence), and searchable event cards over the loaded history. General settings control global and Streamer.bot cooldown; each Discord destination has its own interval. Zero disables the interval. Direct designer tests bypass pacing. Existing queues remain on disk. Disabled stops providers and suspends delivery; resuming starts providers again. In-flight requests may finish.

Not yet implemented: persistent hold state, resume summaries, explicit session closure on disable, live Streamer.bot configuration, per-action cooldown overrides, persisted cooldown timestamps, full-history paging, integrated delivery attempt cards, support bundles and automated HTTP tests. Windows compilation/runtime not verified. This is an incremental source snapshot, not the complete agreed operational release. Use disposable destinations and retain the validated 0.5.9.1 baseline.


## v0.5.10.2 — reliability increment

Last explicitly selected monitoring mode is saved atomically in monitoring-mode.txt in preview storage; the startup preference applies before a mode has been saved. Invalid mode files restore Held. Successful delivery cooldown timestamps are saved in delivery-timing.json (best effort; no webhook URLs). Automatic Streamer.bot queue recovery skips targets with persisted acceptance receipts; manual replay is exempt. Default Streamer.bot cooldown is now beside routing.

Not implemented: resume summaries, transactional summary replacement, integrated delivery cards, live Streamer.bot routing, Steam session continuity, support bundles. Windows build/runtime not verified. In-flight requests may complete after Hold; remote acceptance before local receipt remains an at-least-once delivery risk.

Testing: restart in each mode; verify Held queues remain held; release and verify cooldown; restart immediately after successful delivery with a long cooldown; verify remaining interval; check existing settings and queues; verify manual replay; verify routing layout in both themes; repeat Steam achievement-to-session association test.


## v0.5.10.3 — queue visibility increment
Cooldowns apply independently to each delivery route. Different Streamer.bot actions may be accepted simultaneously even with the same inherited interval. Use Streamer.bot action queues for cross-action sequencing. Diagnostics > Notification queues displays pending target counts, including isolated Discord destinations. Resume summaries and transactional replacement are not implemented in this increment.

## v0.5.10.5 — queue management
Diagnostics groups notification queues by integration, shows friendly cached action names, pending counts, state and oldest queued timestamp. Click a linked Streamer.bot name to copy its GUID; hover to inspect it. Discord testing hold is now inside Notification queues. Flush discards only the selected route's pending deliveries, not original events or Insights. Streamer.bot entries currently being processed are skipped; Discord flush refuses a busy destination, so retry once idle. Flush does not reset cooldowns. Discord discarded payloads are retained as `.flushed` files and are not automatically re-enqueued; Streamer.bot records flush attempts in history and persists the reduced target list. A disk error may leave a partially completed flush; inspect counts before retrying. Resume summaries and atomic multi-event replacement are not implemented in this increment.

## v0.5.10.5 experimental resume notifications
General Settings offers Individual, Summary only, Both, and No notifications. Individual is the default. A new explicit hold records a persistent start boundary. Resume plans are written before changing durable queue files; startup replays an unfinished plan. Discord automatic messages queued in this version have event sidecars; old outbox messages and manual shares are not consolidated. Existing isolated destinations and pre-hold backlog remain untouched. Summary-only consolidates eligible accomplishment events; other lifecycle and presence events are not consolidated. No notifications suppresses eligible durable automatic entries, not transient presence. Streamer.bot summaries use Lifecycle (and generic if enabled); summary ordering is within each integration, not across integrations. The new event is `monitoring.resumed_summary` (`eventType` in Streamer.bot); use `%summaryText%`, `summaryGamesJson`, `summaryAccomplishmentsJson`, `holdStartedUtc`, `holdEndedUtc`, `holdDurationSeconds`, `summaryAchievementCount`, `summaryAchievementPoints`, `summaryPersonalBestCount`, `summaryFirstEntryCount`, `summaryGameCompletedCount`, `summaryGameMasteredCount`, `summaryGameCount`, `summaryAccomplishmentCount`. Enable Monitoring resume summary on each Discord destination; otherwise individual delivery remains. Event History has a collapsible recorded-attempt overview, not inferred outcomes. Older Discord records and manual shares may lack outcomes. Recovery is file-journal based, not a database transaction; duplicate audit rows are possible on interruption. Do not downgrade while a resume plan is pending. Test with disposable destinations and backed-up preview data.

## v0.5.10.6 — Resume presentation and validation
- Event-specific Discord fields and samples; three resume scenarios use the production summary builder.
- Resume summaries omit unrelated score, rank, description, completion and artwork fields; nonzero accomplishment counts, human duration and per-game breakdown. New rank count included.
- Event History shows recorded attempts as compact cards; not a live per-destination status model.
- Run `dotnet run --project GameLink.Preview.csproj -- --self-test-resume` for isolated journal recovery and payload checks. No live webhook or user storage is used.
- Existing queue scheduling and starter import unchanged. See updated cheat sheet for Lifecycle action integration.
- Windows compilation and runtime tests required; remote exactly-once delivery is not guaranteed.

## 0.5.11 onboarding validation
See QUICKSTART.md and CHANGELOG.md. Existing preview users bypass setup. Standard storage remains in GameLink-WPF-Preview; fresh portable mode uses Data beside the executable. Existing WinForms data remains read-only. Publish with `powershell -NoProfile -ExecutionPolicy Bypass -File .\Publish-Windows.ps1`. This is a validation source release, not a tested public binary.


## v0.5.11.2 — Automatic artwork
Missing library banners and badges are fetched in background batches of up to 12, sequentially, with a ten-minute retry delay. Storage settings control automatic downloads and prefetch. Manual repair includes banners. Test fresh cache, Among Us, locked RA badges, scroll stability, retry after network failure, settings persistence and standalone publishing. Existing production artwork remains read-only.

## v0.5.12 — Offline data maintenance

Exit GameLink completely using the tray Exit command, and exit any legacy instance. The bundled `Manage-Data.ps1` uses the same per-user mutex as the WPF application. Run from PowerShell in the application folder:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Manage-Data.ps1 -Operation Backup -Destination 'D:\Backups\GameLink-2026-12-05'
powershell -NoProfile -ExecutionPolicy Bypass -File .\Manage-Data.ps1 -Operation Restore -Source 'D:\Backups\GameLink-2026-12-05' -Destination 'D:\RestoredGameLink'
powershell -NoProfile -ExecutionPolicy Bypass -File .\Manage-Data.ps1 -Operation SwitchStorage -Mode Portable
powershell -NoProfile -ExecutionPolicy Bypass -File .\Manage-Data.ps1 -Operation SwitchStorage -Mode Standard
powershell -NoProfile -ExecutionPolicy Bypass -File .\Manage-Data.ps1 -Operation ImportLegacy
```

All destination folders must be absent. The script stages and hashes files before publishing the destination, retains the source, and refuses to merge existing stores. Restore defaults to the active data location when Destination is omitted. A restored folder at an arbitrary location is not automatically activated. For a second storage switch, move the old inactive destination aside first; never delete the only copy. If changing the executable location, use Settings to refresh Windows startup registration. Legacy import is intended before first run, or into a separate empty destination: it copies compatible history/Insights SQLite files and caches, not legacy credentials, settings, baselines or notification queues. Legacy portable users may specify their old Data folder with `-Source`. The old application must remain closed during copying. Existing read-only legacy browsing remains available.

Backups include pending notifications, delivery receipts, hold state, settings and account data. Treat backups as private; DPAPI-protected secrets normally require the original Windows account and computer. Restoring an older snapshot can restore notifications that were delivered after that snapshot; use a disposable destination or disconnect integrations before testing recovery. The script does not reconcile external delivery receipts across snapshots. No in-app migration UI or automatic merging is provided in this version.

New achievement badge retrieval bypasses ordinary background deferrals, including game-level deferrals, while respecting known per-image HTTP 429 retry intervals. Valid local artwork is reused; bounded attempts do not prevent notifications if unavailable. Discord still uses remote image URLs rather than uploading local badge attachments. The graphical placeholder is used in the application UI. Windows startup is opt-in in first-run setup.

### 0.5.12.1 storage validation
Use Settings > Storage to schedule maintenance, save settings, exit via tray, then reopen. Test only on disposable copies. Keep the source and recovery folders. Historical import currently merges event and session rows by event ID only; it does not reconcile achievement baselines, personal best caches or artwork. Do not use the old PowerShell switch command with the new storage selector. Restore and use-existing can revive older pending notifications. If startup maintenance fails, inspect recovery folders and remove the storage-maintenance.json plan beside the executable before restarting. Abrupt interruption during folder replacement is not automatically recovered.

## v0.5.13 account-awareness preview
First-run storage offers Standard, Portable and Custom folder. Choose an empty folder or explicitly reuse existing settings. Portable credentials may require re-entry on a different Windows account/computer. Existing settings bypass setup. Safe Mode remains available by holding Shift at launch or running `GameLink.Preview.exe --safe-mode`.

Settings > Accounts lists identities discovered in the loaded history and Insights window. Select a primary account per platform to filter recent accomplishments and Insights; Event History offers an account filter. Account IDs are preserved in historical JSON; missing identities are unassigned. New Steam unlocks and RetroAchievements events include account metadata. Automatic notifications retain the existing all-account behaviour by default; uncheck the all-account option to restrict new automatic delivery to explicitly selected primary accounts. Existing queues and manual replay are unchanged.

This is an incremental preview: account registry is derived from the loaded event window, not a persistent full-database index. Live achievement library still follows the detected Steam and configured RA account. Full account-aware library, automatic primary selection, semantic merge and account-specific import preview are not yet implemented. Do not use this preview as proof of complete cross-account isolation.

## v0.5.13.1 account settings refinement
Accounts now retains observed platform identities in `accounts.json` in the active data folder. This is a derived index, not a replacement for historical event JSON. Steam detection and verified RetroAchievements API identity can populate names without a new unlock. Automatic selection follows detected Steam or an unambiguous known RetroAchievements username; choose an explicit primary to pin it. Historical primary views omit unresolved identities; Event History remains available for inspection. Live achievement library still follows provider accounts. Platform headings use generic symbols, not official logos. Shift during launch or `GameLink.Preview.exe --safe-mode` opens recovery. Existing notification scope defaults are retained.

## v0.5.13.2 — incremental reconciliation preview
Shared radio button foreground follows the theme. Historical event imports skip equivalent unlocks only when platform, account, game, achievement, mode and recorded date match. Insights retain ID-only deduplication. The previous destination recovery folder is retained; last-import-report.txt records inserted and skipped counts. Test using disposable data: both themes, repeated imports, distinct accounts and hardcore modes, unknown identities, unchanged notification queues, and Safe Mode. Full account-specific library, preview and PB reconciliation remain outstanding.

## v0.5.13.3 — isolated import regression
Run `dotnet run --project GameLink.Preview.csproj -- --self-test-import` or `GameLink.Preview.exe --self-test-import`. A selectable report opens before normal startup; close it to return exit code 0 on success or 1 on failure. Tests use temporary fictional SQLite datasets and the production merge method, not live storage, providers or notification workers. Covers account/platform/mode separation, exact-date deduplication, repeated import, unknown identities, source integrity, settings and queue preservation, report counts and invalid source rejection. Different unlock dates are deliberately retained. This is not an end-to-end notification or achievement library test. No setup preview, PB/session reconciliation or full account schema changes in this release.
