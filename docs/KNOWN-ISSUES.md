# Known issues

Hacks, fragile areas, gaps and things worth refactoring, **ranked by risk to a live show** (highest first). Nothing here has been fixed; this is a list to choose from. Each item says where it is, what goes wrong, and what a fix would look like.

When you fix one, delete its entry in the same commit. When you find one, add it here.

Last audited: 2026-11-23, `main` at `8b662f4`. Line numbers are from that audit.

---

## Could affect a show

### 1. All audio is decoded into memory, and nothing is ever evicted while a show is open

- **Where:** `crates/engine/src/core.rs` `struct Asset` (line 135: `raw` and `edits`), `attach_plan` (line 621, only ever adds), `on_prep` (line 1433). There's no `remove`/`retain` on `assets` or `edits` anywhere in `core.rs`.
- **What:** every file is decoded in full (~21 MB per stereo minute at 44.1 kHz), as designed for v1 (ARCHITECTURE.md "Preparing audio"). On top of that, every *distinct* trim/cut edit rendered during the session stays cached, and files no cue uses any more stay decoded until another show is loaded. A long trimming session on a long show grows memory steadily. The transport shows the total (`decoded_bytes`), but nothing acts on it.
- **Fix:** after `update_plan`, drop edits no cue uses (keep the current ones) and assets no cue points at. Later, the planned memory budget with `StreamingSoundData` for cues far from standby (M8).

### 2. Windows and macOS code is only compiled when a release is tagged

- **Where:** `.github/workflows/ci.yml` (Linux only), `release.yml` (all three, on `v*` tags).
- **What:** `#[cfg(...)]` code (`crates/tqs/src/read.rs` `sync_parent`, `src-tauri/src/fsutil.rs` `sync_dir`, `crates/engine/src/outputs.rs` device naming, `src-tauri/src/playback.rs` the macOS device-poll rule) and Windows file-replace behaviour (`tempfile::persist`) aren't built or tested until release day. A compile error or a Windows-only bug surfaces only then.
- **Fix:** a `workflow_dispatch` (or weekly) job that runs `cargo test --workspace` on `windows-latest` and `macos-latest`.

### 3. Some synchronous commands do disk work on the main thread, under the open-show lock

- **Where:** `src-tauri/src/commands.rs` `open_show` (line 247: `save_now`, `Library::open`, `.bak` refresh, `local.json` write) and `close_show` (line 332); every edit in `src-tauri/src/edit_cmds.rs` `edit` (line 28) holds `open_show` while `editing::apply` runs; `src-tauri/src/saver.rs` `save_now` (line 59) holds the same lock *while it writes and fsyncs* the manifest.
- **What:** Tauri runs non-`async` commands on the main thread. On a slow or failing disk (a USB stick, a nearly full drive), opening a show, or an edit that arrives while an autosave is mid-fsync, freezes the window until the disk answers. GO is **not** affected: it never takes `open_show` and only sends on a channel (rule 2 holds). But a frozen window during a show is still alarming.
- **Fix:** make `open_show`/`close_show` `async` + `spawn_blocking`; in `save_now`, clone the manifest bytes under the lock, release it, then write.

### 4. Space doesn't GO while any dialog is open

- **Where:** `src/screens/Show.svelte` `onKeydown` (line 670): `if (document.querySelector("dialog[open]")) return;` before the Space case.
- **What:** with the Shortcuts, Jump, Group or Export audio dialog open, Space does nothing (Esc still stops all and closes the dialog). The web changed its rule on 2026-11-22 (thorncue-web `9c9a902`, "Make Space always GO and Escape always Stop all, even on a menu") for menus. Whether GO should also fire over a dialog is an **open decision** (see `../STATUS.md`), not a clear bug: Space in a dialog normally presses its focused button.
- **Fix:** decide, then make both apps match and record it in `design/DESIGN.md` in the spec repo.

### 5. Dropping the audition output joins a thread on the engine thread

- **Where:** `crates/engine/src/core.rs` `close_audition_output` (line 1252) sets `aud.manager = None` on the engine thread; that drops `AuditionBackend`, whose `Drop` (`crates/engine/src/backend.rs`, `impl Drop for AuditionBackend`) unparks and **joins** the stream thread, which then drops the cpal stream.
- **What:** dropping a cpal stream is usually instant, but on some hosts (ALSA, a wedged Bluetooth device) it can block. While it does, the engine thread can't process a GO. Not observed; flagged because rule 2 says nothing on the GO path waits on a device.
- **Fix:** hand the manager to a short-lived thread to drop (`std::thread::spawn(move || drop(m))`).

## Confusing but harmless

### 6. Stop all with a stop fade leaves pre-waiting cues listed as running

- **Where:** `crates/engine/src/gain.rs` `CueGain::process`, the not-started branch (around line 225, now commented); `crates/engine/src/core.rs` `stop_all` (line 961) keeps faded cues in `running` until `GainPhase::Silent`.
- **What:** with Settings → Stop-all fade above 0, pressing Esc while a cue is in its pre-wait is **silent** (checked with a throwaway mock-backend test during the audit: rule 3 holds), but the cue stays in the snapshot as `Fading` until its pre-wait *plus* the fade has passed, up to an hour for a long pre-wait. The transport shows "Running 1" after Stop all.
- **Fix:** in `stop_all`, retire entries whose gain is still `Waiting` instead of fading them. Add the engine test that was used to confirm it (`stop_fade: 1.0`, `pre_wait: 2.0`, Stop all after 0.2 s, assert `running_indexes()` is empty).

### 7. Audio files stay in a show's folder after their last cue is deleted

- **Where:** `src-tauri/src/editing.rs` `apply` (the normaliser drops the asset from the manifest; the file in `audio/` is never removed).
- **What:** disk use only. They're never exported (export writes only assets in the manifest) and a re-import drops them. Noted in `PROGRESS.md` M6.
- **Fix:** on save, move unreferenced files in `audio/` to the OS trash.

### 8. Group played counts reset when the webview reloads

- **Where:** `src/screens/Show.svelte` (played counts are kept in the page, not in Rust).
- **What:** the "3 of 8 played" summary starts again at 0 after a reload. Display only. Noted in `PROGRESS.md`.

### 9. `jump(0)` plays Q1

- **Where:** `src-tauri/src/commands.rs` `jump`: `number.saturating_sub(1)`.
- **What:** 0 becomes index 0. The Jump dialog refuses 0 before calling it (`Show.svelte` `submitJump`), so it isn't reachable from the UI.

## Fragile for maintainers

### 10. The TypeScript types are hand-copies of the Rust structs

- **Where:** `src/lib/api.ts` (`Settings`, `Cue`, `EngineSnapshot`, …) mirror `src-tauri/src/settings.rs`, `crates/tqs/src/manifest.rs`, `crates/engine/src/state.rs` and others.
- **What:** add or rename a Rust field and forget `api.ts`: everything compiles, and the UI silently reads `undefined`. `isSnapshot` in `src/lib/engine.svelte.ts` checks only three fields.
- **Fix:** generate the types (`ts-rs` or `specta`), or at least a Rust test that serialises a `Snapshot` and a TS check of the keys.

### 11. The version number lives in three files

- **Where:** `Cargo.toml` (`[workspace.package] version`), `package.json`, `src-tauri/tauri.conf.json`.
- **What:** a release that bumps only one ships mismatched numbers. `HOWTO.md` "Release" lists all three.
- **Fix:** Tauri 2 can take `version` from a `package.json` path, or from the crate's `Cargo.toml` when the field is left out; check that works with `version.workspace = true` before relying on it. Simpler: a test that reads all three files and compares.

### 12. Big files

`crates/engine/src/core.rs` (≈1,870 lines), `src-tauri/src/editing.rs` (≈1,480), `src/screens/Show.svelte` (≈980). They're well commented and read top to bottom, but they're where merge conflicts and missed cases happen. If refactoring:
- `core.rs`: move the audition output and device handling (`start_audition` through `move_show`, roughly lines 1051–1390) into `audition.rs`, leaving transport and prep in `core.rs`.
- `editing.rs`: move groups (`CreateGroup`…`SetGroup`) and pieces (`prepare_piece`) into their own modules.
- `Show.svelte`: the keyboard handler and the group drag-and-drop into their own `.svelte.ts` modules.

### 13. Historical docs with old line numbers

`docs/AUDIT.md` (the web audit this app was built from: line refs are to thorncue-web `a966603`) and `docs/PROMPT.md` (the original M0–M8 brief) are history. Don't follow their line numbers or treat their plans as current; `../STATUS.md` is current.

---

## Untested critical paths

Logic is well tested (about 200 Rust tests: format fixtures, ~75 engine/export tests on a mock backend, app unit tests). What has **no automated test**:

| Path | Why it matters | How it's checked today |
|---|---|---|
| The Svelte UI: keyboard rules (Space never fires in a text field, Esc always stops, double-Esc panic), the engine mirror (`engine.svelte.ts` `accept`/`resync`), reload recovery | These are the operator's hands on the show | By hand, `npm run tauri dev`; `npm run check` only type-checks |
| Tauri command wiring (`commands.rs`, `edit_cmds.rs`, `export_cmds.rs`): e.g. `open_show` sends `LoadShow`, `close_show` stops playback, edits send `UpdatePlan` | A missing `send` breaks playback without failing a test | By hand |
| Autosave (`saver.rs`): debounce, save on close/switch/exit, the error path | Rule 4 | By hand (PROGRESS M6) |
| Real audio devices: `CpalBackend`, `AuditionBackend`, `list_devices`, device loss and the heartbeat on real hardware | Device lost mid-show | By hand on Linux (PulseAudio null sink); **two physical devices never tested** |
| OS keychain (`web.rs` `keychain_save`/`load`) | Token storage | Never on macOS/Windows/desktop Linux (PROGRESS M5) |
| Windows/macOS file operations: atomic replace, `trash`, `keepawake` | Rule 4, keep-awake | Only built at release |
| Crash recovery end to end (kill the app mid-show, restart) | Reopens at standby | `session.rs` unit tests only |

A small test that's worth adding without refactoring: the one in item 6. Most of the rest need a test harness for Tauri (`tauri::test`) or the UI (Playwright against `npm run dev` with mocked `invoke`), which is a project in itself.
