# AGENTS.md: ThornCue desktop

Instructions for AI coding tools (and humans in a hurry). Read all of it before changing code. `CLAUDE.md` imports this file.

ThornCue desktop is free, open-source theatre sound-cue playback for Windows, macOS and Linux: Tauri 2 + Rust + Svelte 5. It's what runs in the booth during a live show, so **reliability beats features**. ThornCue Web (`timezone-x/thorncue-web`) is the online, multi-user sibling.

## First, every session

1. Follow `SESSIONS.md` in `timezone-x/thorncue-spec` (attach that repo). It wins for anything shared between the apps: formats, features, design.
2. Compare line 1 of `docs/format/CHECKSUMS` with the spec repo's `VERSION`. If this repo is behind, say so in your first message.
3. Read `STATUS.md` (where things stand) and `docs/KNOWN-ISSUES.md` (traps). Read `docs/ARCHITECTURE.md` before changing anything structural. Playback rules are in `docs/format/FORMAT.md` section 2.5.

## Commands

```bash
npm install                                   # once (and after package.json changes)
npm run tauri dev                             # run the app with live UI reload
cargo test --workspace                        # all Rust tests (engine tests use a mock backend: no sound card)
cargo test -p tqs -p engine                   # the two crates that don't need the webview libraries
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all                               # CI runs: cargo fmt --all --check
npm run check                                 # svelte-check + TypeScript, fails on warnings
npm run build                                 # build the UI (CI does this too)
npm run tauri build                           # an installer for this OS
```

Linux needs: `libwebkit2gtk-4.1-dev librsvg2-dev libasound2-dev libdbus-1-dev pkg-config build-essential` (src-tauri won't compile without them; `tqs` and `engine` will).

CI (`.github/workflows/ci.yml`): one Linux job on pull requests that change more than `*.md`/`docs/`, or by hand. Windows and macOS are only built by `release.yml` on a `v*` tag. Keep it green.

## Hard rules (don't bend these)

1. **Rust owns the show.** Audio, timing, standby, auto-continue, files and network live in Rust. The webview only sends intents and draws state. A webview reload must never stop or change playback. Never move a playback decision into TypeScript.
2. **Never block GO.** Nothing on the GO path waits on disk, network, decoding or the UI. Talk to the engine only with `Engine::send` (a channel push). Nothing in an audio callback (`CueGain::process` in `crates/engine/src/gain.rs`, the stream callback in `crates/engine/src/backend.rs`, anything kira calls) allocates, locks or logs: atomics only.
3. **Stop all always wins.** It stops every running cue and cancels every pending start, including cues still waiting on decode. The one exception is deliberate: a running audition on the separate audition output is left alone (`docs/ARCHITECTURE.md` "Stop all and the audition"; the test `stop_all_panic_go_and_restart_leave_the_audition_alone` holds it in place). Don't "fix" it.
4. **Never lose a show.** Writes are atomic (temp file, fsync, rename: `src-tauri/src/fsutil.rs` `atomic_write`) with a `.bak`. Imports go to a temp folder and only move into the library once fully validated. Deletes go to the OS trash (`trash` crate), never `remove_dir_all` on a show.
5. **`crates/tqs` and `crates/engine` never depend on Tauri.**

## Do not touch

- **`docs/format/`**: an exact copy of thorncue-spec's `format/`. `crates/tqs/tests/format_copy.rs` fails if you edit it. Change the spec repo, then sync with its `tools/sync-format.sh`. If the spec looks wrong, stop and say so.
- **`src/styles/tokens.css` colour values**: shared with the web, contrast-checked; a token change is a PR in the spec repo plus both apps. Components use tokens only: no hex values anywhere else.
- **`LICENSE`** (GPL-3.0-or-later) and the licence fields in `Cargo.toml` / `package.json` / `tauri.conf.json`.
- **`reference/web/`**: read-only copies of the web's show page for porting. Not built.
- **`src-tauri/sample/sample-show.tqs`**: byte-for-byte the spec's `samples/sample-show.tqs`; a test checks its hash (`src-tauri/sample/README.md`).
- **`docs/PROGRESS.md`** entries: append only. **`docs/AUDIT.md`, `docs/PROMPT.md`**: historical, don't edit or follow their line numbers.
- The `identifier` (`xyz.thorngate.thorncue`) in `tauri.conf.json`: changing it moves every user's library and settings folder.
- Don't tag a release, and don't push to `main`, unless asked.

## Conventions

- **Layout**: format code in `crates/tqs`, playback in `crates/engine`, Tauri glue in `src-tauri/src`, UI in `src/`. Map: `docs/ARCHITECTURE.md` "Map of the repository".
- **Errors (Rust)**: `thiserror` enums in `tqs` and `engine`; `anyhow` with `.context(…)` only in `src-tauri`. Every Tauri command returns `Result<T, String>` where the `String` is a full sentence a sound operator understands ("Q12's audio file is damaged. Re-import the show."), never debug output. Log the detail with `tracing`.
- **Commands**: slow work (disk, network, decoding) goes in an `async` command with `spawn_blocking`. Every new command is registered in `src-tauri/src/lib.rs` `generate_handler!` and wrapped in `src/lib/api.ts`.
- **Types across the boundary**: Rust structs sent to the UI have hand-written TypeScript twins in `src/lib/api.ts`. Change both in the same commit.
- **Edits to a show** go through `src-tauri/src/editing.rs` `apply` (which re-runs `tqs::normalise_manifest`), then `edit_cmds.rs` `edit` (which updates the engine and pings autosave). Don't write the manifest anywhere else.
- **Naming**: Rust `snake_case` functions, `CamelCase` types; tests are sentences (`go_on_a_running_cue_restarts_it`). TS `camelCase`. Svelte components `PascalCase.svelte`; rune modules `*.svelte.ts`.
- **UI copy** follows `DESIGN.md`: sentence case, plain words, buttons say what they do, status is never colour alone. Port behaviour and look from the web; don't redesign.
- **Comments** explain *why*, not what. Module doc comments (`//!`) say what a file is for.
- **Tests**: format code gets fixture tests driven by `docs/format/fixtures/index.json`; engine behaviour gets mock-backend tests against `ladder-dc.wav` (every sample in second *n* is *n* × 1000, so values are checkable to the sample). **A bug fix comes with a test that fails without it.**
- **Commits**: one milestone or one fix per commit, imperative subject, body says what and why; behaviour changes list the tests added. Add a line to `docs/PROGRESS.md` for user-visible work, and update the row in the spec's `FEATURES.md`.

## Known traps

- `Command::UpdatePlan` ignores the plan's `standby` (standby follows its cue by id); only `LoadShow` uses it. `edit_cmds.rs` sends 0 on purpose.
- Plain (non-`async`) Tauri commands run on the main thread: disk work there freezes the window (`docs/KNOWN-ISSUES.md` #3).
- Adding a cue field: add its name to `CUE_FIELDS` in `crates/tqs/src/manifest.rs` as well as the struct, or it's also kept in `extra` and written twice.
- Inspector-editable fields must be listed in `EDITABLE` (`src-tauri/src/editing.rs`) or the edit is refused.
- `Space` handling: nothing fires while typing in a text field or while a `<dialog>` is open; `Esc` always stops (`src/screens/Show.svelte` `onKeydown`). Keep both rules.
- `#[cfg(windows)]` / `#[cfg(target_os = "macos")]` code isn't compiled by CI. Double-check it by reading.
- The prep pool drops results from an older show by *generation* number (`crates/engine/src/prep.rs`). If you add a new kind of prep work, carry the generation.
- kira tweens interpolate in decibels; cue fades must be linear in amplitude, which is why `CueGain` exists. Don't replace it with `set_volume` tweens (the master slider's 20 ms ramp is the one exception).
- Decoded audio and rendered edits are never evicted while a show is open (`docs/KNOWN-ISSUES.md` #1). Don't add another cache on top without a budget.
- The version is in three files (`Cargo.toml`, `package.json`, `src-tauri/tauri.conf.json`).

## Before finishing any task

1. Run, and make pass:
   ```bash
   cargo fmt --all
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   npm run check
   ```
2. If you changed playback: there's an engine test for it, and you've re-read rules 1–3 above.
3. If you changed a Rust type the UI receives: `src/lib/api.ts` matches.
4. If you changed anything the operator sees: it follows `DESIGN.md`, uses tokens only, and you've said what you couldn't check by hand (there are no UI tests).
5. `cargo test -p tqs --test format_copy` passes (you didn't touch `docs/format/`).
6. Docs: update `STATUS.md` if a milestone moved, `docs/KNOWN-ISSUES.md` if you fixed or found an issue, `docs/PROGRESS.md` for user-visible work, and the spec's `FEATURES.md` row. If you moved code that docs cite by `file:line`, fix the references.
7. Tell Connor what you couldn't verify (no sound device, no second OS) and how to check it by hand.

## Working with Connor

- When something's broken, explain why it's broken and how to reason about it, then make the fix. Don't just hand back a corrected file.
- Prefer targeted changes with file and line references over rewrites.
- Push back if a requested feature is a bad idea for a live-show tool, briefly, with the reason.
- He's often away while sessions run: take the most reasonable reading, say at the top which reading you took, and keep going. Stop only for decisions that can't be undone.
