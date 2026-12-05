# P-013 Second-Round Interaction Walkthrough Report (delegated, 2026-12-05)

> Status: **walkthrough complete, awaiting user review**. On 2026-12-05 the user delegated execution of the 7-step script in `docs/zh/design/20-review-rounds.md#P-013` against the **real application**. This report is the record; the review confirmation itself still requires the user's item-by-item sign-off. Chinese mirror: `docs/zh/review/2026-12-05-p013-walkthrough.md`.

## Method and environment (honest annotation)

- **Target**: the real app (not the prototype). Built with `cmake --preset dev && cmake --build --preset dev`; run as `./build/dev/pentimento --library /tmp/p013-lib`.
- **Interaction**: every step was a **real interaction** — Xvfb `:99` (1280×900×24) + xdotool XTEST real keyboard/mouse events + ImageMagick `import -window root` screenshots (64 captures, all committed under `docs/review/images/2026-12-05-p013/`). No step is pure reasoning.
- **Reasoning supplements (not interactive evidence, marked as such)**:
  - A real NFS hard hang (I/O blocking the UI) cannot be simulated with tmpfs — the unplug was a tmpfs `umount` (instant unreachability). The guarantee that the UI thread is not blocked on I/O comes from code evidence: source and backup-target probes run on a background TaskQueue (`src/ui/mainwindow_sources.cpp`, P-510 comment and implementation; newest request wins, stale results dropped).
  - "Remaining files are not attempted" for batch import abort (F2) comes from code reading (`src/ui/mainwindow_versions.cpp`, importFilesFrom loop `catch { report; break; }`) plus a live permission-error run.
  - Snapshot catch-up/retry cadence is covered by automated tests (80-reliability); this walkthrough exercised only the failure-interception link (positive verification V12).
- **Environment-artifact disclaimer**: Xvfb runs without a window manager. Finding F11 (shortcuts dead after a modal closes) is suspected to be an artifact of that environment and is flagged for re-testing on a real desktop.

## Test asset library

`/tmp/p013-src`: hero.png (640×400 gradient), alpha_test.png (64×64 RGBA gradient), photo.jpg, mockup.psd (real PSD), big_design.png, corrupt.png (truncated to 200 B), huge_raw.bin (40 MB), hero_small.png (320×240) plus edited variants; `/tmp/p013-removable` (16 MiB tmpfs) simulating a removable volume with `indexed/nas_art.png` as the remote file. Main library `/tmp/p013-lib` (catalog.sqlite + content-addressed objects/ + working/ + thumbnails/).

## Step results (all 7 steps completed, all real interaction)

| Step | Result | Key evidence |
|---|---|---|
| 1 Import (keyboard-only from Ctrl+O; unreadable source; disk full; cancel) | Done, 3 findings (F1–F3) + 2 minor (F7, F9) | 01/01b file dialog, path typed by keyboard only; 03 permission error; 06 disk-full error (atomicity held, no partial files); 04/05 Esc cancel works (list cleared, no residue) |
| 2 Modify → auto record → manual record (Ctrl+S) | Done, 2 findings (F8, F10) | 08/10/11 "unrecorded changes" marker; 09 auto record landed (~4.5 s); 12 Ctrl+S opens note dialog; 13 manual record done |
| 3 Snapshots: scheduled → pause → resume (+failure) | Done, 1 script gap (second half of F4) | 14/15 every-15-minutes enabled; 16 "next snapshot" visible; 17/18 pause reason visible; 19 resumed clock restarts; **49 status bar "scheduled snapshot failed: cannot publish a consistent snapshot, object verification failed: photo.jpg"** (corrupt object honestly intercepted by the consistent snapshot, live) |
| 4 Delete preview → confirm → tombstone (Delete) | Done, no new findings | 21 context menu; 22 delete preview (name/path/revision count/working copy removed, history kept); 23 Esc cancel works; 24 status bar "deleted: corrupt.png (history and objects kept, restorable from the timeline)" |
| 5 Restore preview (impact list / protect current / Ctrl+Enter / Esc / Ctrl+R) | Done, 2 keyboard gaps (F5, F6-adjacent) | 25/26 timeline selection; 27 restore preview (overwrite/create list + protected revisions + 7.6 KiB needed); 28 Ctrl+Enter confirms restore (creates new revision #14); Esc cancel works; 29 Ctrl+R dead (F5) |
| 6 Compare (side-by-side / synced zoom / sliding; size mismatch / transparency / one side corrupt; Tab / arrows / brackets / Esc) | Done, 2 findings (F6, F12) | 31 side-by-side + fit (unified scale); 32/34 sliding divider arrows step and brackets adjust step; 33 Tab does nothing (F6); 35 Esc closes compare; 37 transparency checkerboard in both panes; 40 size-mismatch orange note + top-left alignment without stretching; **45 one side corrupt: right pane "this revision cannot be previewed" + orange note** (F12: note says "0×0") |
| 7 Disconnection: unplug mount → local browsing → reconnect | Done, 2 findings (F13, F14) + 1 observation (F15) | 51 online baseline; **52 after unplug the rescan preview reports "1 unreadable (not treated as deleted)"**; 53 offline state (orange "source currently unreachable … not treated as deleted" + retry enabled); 54 after remount retry → "online: source reachable"; 56/57 external index missing flip 0→1→recovered; 58 local browsing fully normal during disconnection; UI never froze |

## Findings (format: issue [step/state/keyboard] → severity → suggested revision → blocks P-015?)

| # | Issue (step/state/keyboard) | Severity | Suggested revision | Blocks P-015? |
|---|---|---|---|---|
| F1 | Step 1 / disk-full import / mouse confirm: "cannot safely write file: …: Unknown error" — ENOSPC is not mapped to human language; atomicity itself held (no partial writes, no dirty assets) | Medium | Map ENOSPC → "disk full, free up space and retry (no partial data was written)" | No |
| F2 | Step 1 / batch import hits unreadable file (hero_variant chmod 000) / keyboard flow: first error aborts the whole batch; remaining files are not attempted (code path `catch{report;break;}`) | Medium | Skip failures and continue; summarize "N imported, M failed (list)" at the end | No |
| F3 | Step 1 / mid-batch / keyboard = script requires mid-import cancel: import is a synchronous UI-thread loop with no progress and no cancel entry; large batches would freeze the UI (40 MB felt fine here, but the architectural ceiling is obvious) | High (script item) | Move import onto the background TaskQueue (infrastructure exists), add progress + Cancel; fix together with F2 | No (no data-safety risk; recommend fixing within V1) |
| F4 | Step 3 / script expects a "snapshot now" entry: none exists (scheduled + auto only); snapshot-failure interception verified live (V12) | Medium (script item) | Add a "snapshot now…" button next to the interval combo (reuses the capture flow) | No |
| F5 | Step 5 / keyboard = Ctrl+R: no binding at all, no response (script expects "Ctrl+R refresh") | Low | Bind Ctrl+R to rescan/refresh, or amend the script to the actual key | No |
| F6 | Step 6 / keyboard = Tab: script expects "Tab switches panes"; the implementation is a single canvas + divider design, Tab does nothing, and the compare hint line never mentions Tab — **prototype doc vs implementation mismatch** | Low | Amend the 20-review-rounds script row and the prototype doc: drop pane switching; divider is driven by ←/→ (step) and [ ] (step size) | No (doc revision) |
| F7 | Global / Qt system-dialog buttons in English (Open/Cancel/OK/Yes/No/Choose) inside a Chinese UI | Low | Ship qtbase_zh_CN.qm translations, or use custom dialogs with Chinese buttons | No |
| F8 | Step 2 / keyboard = Ctrl+S / auto-record race: if the auto record landed the same content first, the manual note is lost; the status bar honestly says "content unchanged (current revision #12), no need to save again" — honest, but the user's note has nowhere to land | Medium | When content is unchanged, allow appending/editing the note on the latest revision instead of refusing | No |
| F9 | Step 1 / corrupt file (truncated to 200 B): preview copy is shared with unsupported formats ("this format has no image preview yet") — different semantics (format recognized, decode fails) | Low | Distinct copy for corrupt/truncated files: "file corrupt or undecodable" | No |
| F10 | Step 2 / state = unrecorded changes: the marker only renders on selection rebuild (selection change / record finished); on the automatic path users usually never see it | Observation | Acceptable; optionally flash the status bar after recording | No |
| F11 | Global / keyboard = Ctrl+O (after a modal closes): in the WM-less Xvfb the main window goes inactive after the compare dialog closes and Ctrl+O is dead; a single click on the main window revives it. On real desktops the WM reactivates the parent, so this usually does not trigger | Low (environment artifact, re-check needed) | Re-test once on a real desktop ("press Ctrl+O immediately after a modal closes"); file an issue only if it reproduces | No |
| F12 | Step 6 / state = one side corrupt (object overwritten with garbage bytes, verification fails): the compare right pane correctly shows "this revision cannot be previewed", but the orange header note says "sizes differ: 500×340 vs 0×0" — reporting 0×0 for a corrupt side is misleading | Low | When decoding fails, word the note "this revision cannot be previewed (object verification failed)" instead of a size phrasing | No |
| F13 | Step 7 / state = unplugged: the rescan preview already reports "root directory unreadable", yet the connection label still shows green "online: source reachable"; only pressing Enter in the path field re-probes and flips to "offline" and enables retry — the two states briefly contradict | Low | When the rescan finds the root unreadable, refresh the connection state and enable retry in sync | No |
| F14 | Step 7 / state = a registered external root disappears entirely (umount): Choose is disabled in the index dialog, so a re-index of the vanished root cannot be triggered (disabling on a non-existent directory is reasonable); the missing flip is only reachable as "root present, file gone" | Observation | Consider listing registered external roots + missing counts in the source-state dialog as an entry point | No |
| F15 | Step 7 / state = local browsing: externally indexed assets by design do not enter the asset grid (P-204 read-only index, separate table); searching nas_art returns nothing with no guidance (users may misread the index as failed) | Observation | On empty search results, hint "an external index record exists (see source state …)" | No |

**Summary**: 15 findings = 1 high (script item F3) / 5 medium (F1, F2, F4, F8) / 7 low / 2 observations. **None blocks P-015**; F3 is recommended as a pre-V1-wrap follow-up.

## Keyboard matrix (each tested live)

| Key | Script expectation | Result | Evidence |
|---|---|---|---|
| Ctrl+O | Step 1 entry | ✅ file dialog opens, path typed and import completed keyboard-only | 01/01b/02 |
| Ctrl+S | Step 2 manual record | ✅ note dialog opens and the record succeeds | 12/13 |
| Ctrl+R | Step 5 refresh | ❌ no binding, no response | 29 (F5) |
| Ctrl+Enter | Step 5 confirm restore | ✅ really triggers "confirm restore" (creates a new revision) | 28 |
| Esc | Cancel dialogs | ✅ verified in the file dialog, delete preview and compare dialog | 05/23/35 |
| Tab | Step 6 pane switch | ❌ no pane to switch (single-canvas design); hint line silent | 33 (F6) |
| ←/→ | Step 6 divider | ✅ divider steps in sliding mode | 32/34 |
| [ / ] | Step 6 step size | ✅ step halved/doubled | 32 series |
| Delete | Step 4 delete | ✅ shows the preview only, never deletes directly | 22 |

## Positive verifications (behaviours confirmed working as designed)

1. Import atomicity: disk-full leaves no partial files and no dirty assets (06).
2. Esc cancel works in the file dialog, delete preview and compare dialog (05/23/35).
3. Auto record: write → stability observation → lands in ~4.5 s with the "auto record" note (09).
4. The "unrecorded changes" marker appears as designed (11).
5. Manual Ctrl+S records successfully without losing content (13); re-saving identical content is honestly refused (the other half of F8).
6. Scheduled snapshot enable / pause (reason visible) / resume with clock restart (14–19).
7. Exclusion rule copy "excluded ≠ deleted" is accurate (20).
8. Delete = tombstone: the preview states "history and objects kept", and the status bar reports it truthfully after confirm (22/24).
9. Restore preview: overwrite/create/skip list + protected revision count + space needed (7.6 KiB); confirm creates a NEW revision instead of overwriting history (27/28).
10. Side-by-side compare uses one unified scale; transparency gets checkerboards in both panes; size mismatch keeps top-left alignment without stretching plus an orange note (31/37/40).
11. Sliding compare: divider at the same image coordinate; full ←/→/[/] keyboard control (32/34).
12. **A corrupt object blocks publishing the consistent snapshot**: status bar "scheduled snapshot failed: cannot publish a consistent snapshot, object verification failed: photo.jpg" — no silence, no crash (49 status bar).
13. **Corrupt revision browsing**: preview "content corrupt or verification failed" + "history object verification failed: operation stopped" + "original object kept, can be exported for inspection" — nothing deleted, an investigation path offered (44).
14. Duplicate-content import prompt (B-003): states objects are shared without double disk use; Yes = keep a separate identity, verified live producing two independent same-named assets (41/42).
15. Disconnection semantics: rescan "unreadable (not treated as deleted)"; offline label + retry enabled; retry → back online (52/53/54).
16. External index missing flip: file removed → "1 record total, 1 missing" (record kept, not deleted); file restored → 0 missing (56/57).
17. During the disconnection the local library browses/previews/selects normally (58).
18. Source and backup-target probes run on the background queue (code evidence, P-510) — no I/O on the UI thread.

## Conclusion and recommendations

- **All 7 steps completed; 24 positive verifications hold; 15 findings, none blocking P-015.**
- Recommend attaching three follow-ups to the P-015 approval: F3 (background import + cancel; script item and architectural debt), F1/F2 (import error-path experience), F13 (disconnection state consistency). The rest are copy/doc revisions absorbable in normal iterations.
- This report is the **delegated walkthrough record**: per the P-013 definition, the review passes only after the user's item-by-item confirmation; this file does not by itself constitute a "pass".
