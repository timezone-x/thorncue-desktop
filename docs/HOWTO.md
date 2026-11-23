# How to make common changes

Recipes for the changes this codebase sees most. Each lists the files to touch **in order**. The Rust compiler is your checklist: after the first step, `cargo check --workspace` points at every place that still needs updating (non-exhaustive `match`, missing struct field). Fix those until it's quiet.

Before you finish any recipe, run the checks in [`../AGENTS.md`](../AGENTS.md#before-finishing-any-task).

Background: [`ARCHITECTURE.md`](ARCHITECTURE.md) Part 1. Rust idioms: [`TOUR.md`](TOUR.md).

---

## Add a command (the desktop's "new route / endpoint")

The webview talks to Rust only through Tauri commands. A command is a Rust function the UI calls with `invoke`.

1. **Write the function** in the module it belongs to: `src-tauri/src/commands.rs` (settings, library, transport), `edit_cmds.rs` (editing), `web_cmds.rs` (ThornCue Web), `export_cmds.rs` (exports). Copy the shape of a neighbour:
   ```rust
   #[tauri::command]
   pub fn my_thing(id: String, state: State<'_, AppState>) -> Result<MyResult, String> { … }
   ```
   - Return `Result<T, String>`. The `String` is a full sentence the operator sees ("Couldn't save your settings. Check there is free disk space."). Log the detail with `tracing::error!` / `warn!`.
   - `T` must `#[derive(Serialize)]`.
   - If it touches the disk or network for more than a moment, make it `pub async fn` and do the work inside `tauri::async_runtime::spawn_blocking` (see `import_file` in `commands.rs`). Plain `fn` commands run on the main thread and freeze the window while they run.
   - If it's an edit to the open show, don't write a new command body: add an `Edit` variant (next recipe but one) and call `edit(&app, None, Edit::…, vec![])` like the others in `edit_cmds.rs`.
   - Never block the engine thread. Talk to the engine only with `state.engine.send(Command::…)`.
2. **Register it** in `src-tauri/src/lib.rs`, in the `tauri::generate_handler![…]` list. Forgetting this compiles fine and fails at runtime with "command not found".
3. **Add a typed wrapper** in `src/lib/api.ts` (in `api`, `transport` or `editApi`), with an interface for its result that matches the Rust struct field for field. JS argument names are camelCase; Tauri maps them to the Rust snake_case names.
4. **Call it** from the screen or component (`src/screens/…`, `src/components/…`). Errors: wrap in `act(…)` (transport) or the screen's `edit(…)` so a rejection becomes a toast.
5. **Permissions**: only needed if the command uses a Tauri *plugin* API from JS. Your own commands don't need an entry in `src-tauri/capabilities/default.json`.
6. **Test** the logic in Rust: put it in a plain function (no `State`, no `AppHandle`) and unit-test that, as `library.rs`, `editing.rs` and `settings.rs` do in their `#[cfg(test)] mod tests`.

## Add a field to the show (the desktop's "DB field + migration")

There's no database. A show is `manifest.json`, whose shape is the shared spec. So a new show field is a **spec change first** (CLAUDE.md rule 5): it has to mean the same thing in ThornCue Web.

1. **Spec** (repo `timezone-x/thorncue-spec`, see its `docs/HOWTO.md` "Add an optional field"): `format/FORMAT.md` 2.4 (and 2.5 if it changes playback), `format/manifest.schema.json`, the reference tool, fixtures, `CHANGELOG.md`, `VERSION`, `CHECKSUMS`. Make it **optional with a default**, so older files and older apps keep working. That *is* the migration: a missing field reads as its default, so there is never a step that rewrites old shows.
2. **Sync** the spec into this repo: from the spec repo, `tools/sync-format.sh ../thorncue-desktop`. `cargo test -p tqs --test format_copy` must pass. Never edit `docs/format/` by hand.
3. **`crates/tqs/src/manifest.rs`**: add the field to the struct (`Cue`, `Show`, …) with the right serde attributes; add its name to the known-fields list (`CUE_FIELDS` for cues) or it'll also be copied into `extra` and written twice; read and clamp it in the normaliser (`normalise_cue` for cues). Copy a similar field: a number uses `num(…)` with its default and range.
4. **Fixture tests**: `cargo test -p tqs`. The new expected JSON from the spec must match.
5. **If the engine plays it**: add it to `PlanCue` in `crates/engine/src/plan.rs`, fill it in `playback::plan_for` (`src-tauri/src/playback.rs`), use it in `crates/engine/src/core.rs`, and write a mock-backend test in `crates/engine/tests/engine.rs` (against `ladder-dc.wav`, so values are checkable to the sample). If it changes how a cue *sounds*, the WAV/MP3 export must match: `crates/engine/src/export.rs` `cue_samples`.
6. **If the operator edits it**: add its JSON name to `EDITABLE` in `src-tauri/src/editing.rs` and add an edit test there.
7. **UI**: the `Cue` interface in `src/lib/api.ts`, then `src/components/Inspector.svelte`.
8. **Features**: update the row in the spec's `FEATURES.md` and open a `parity` issue for the web.

**Per-machine state instead?** If it describes this computer rather than the show (like collapsed groups or standby), it goes in `LocalState` (`src-tauri/src/library.rs`), never the manifest. `LocalState` has `#[serde(default)]`, so old `local.json` files just get the default. Add the field, then read/write it with `read_local` / `update_local`.

## Add a setting

Settings are per machine, in `settings.json`, owned by Rust (the webview only caches the theme).

1. **`src-tauri/src/settings.rs`**: add the field to `Settings` with a doc comment, give it a value in `impl Default`, and clamp or validate it in `sanitise` (a bad value must fall back, never fail to load). `#[serde(default)]` on the struct means old files get your default; that's the whole migration. If its type might change in future, use `#[serde(deserialize_with = "lenient")]` like the output fields.
2. If the engine needs it: add it to `Options` in `crates/engine/src/core.rs` and to `Settings::engine_options`, then use it in `Core` (e.g. `go` reads `self.options.go_lockout_ms`).
3. **Command** to change it: follow `set_audio_options` in `src-tauri/src/commands.rs` (clone, change, `sanitised()`, save, then swap in and tell the engine). Register it in `lib.rs`.
4. **`src/lib/api.ts`**: add it to the `Settings` interface and add the setter.
5. **UI**: `src/screens/Settings.svelte`, or one of its sections in `src/components/` (`AudioSettings.svelte` is the model).
6. **Test**: `settings.rs` tests show the pattern (a damaged or old file still loads).
7. Copy follows `DESIGN.md`: sentence case, the label says what it does.

## Add a transport action or shortcut

1. Add a `Command` variant in `crates/engine/src/core.rs` (line 58) with a doc comment, and handle it in `Core::handle`. Remember rule 3 (Stop all always wins) and rule 2 (no waiting).
2. Decide what happens during Restart audio engine: if it plays sound, add it to the `playback` list in `Engine::send` (`crates/engine/src/thread.rs`) so it's refused while restarting.
3. Write a test in `crates/engine/tests/engine.rs`.
4. Tauri command in `commands.rs` "Transport", registered in `lib.rs`; wrapper in `transport` in `src/lib/api.ts`.
5. Key: `onKeydown` in `src/screens/Show.svelte`. Keep the rules there: Esc always stops; nothing fires while typing in a field or while a dialog is open. Add a row to the Shortcuts dialog in the same file (search for `<kbd>`).
6. Check the web has the same key (`static/app.js` keyboard handler in thorncue-web); shared behaviour belongs in FORMAT.md or FEATURES.md.

## Add a new cue type

The equivalent of "a new element type". Cue types are part of the shared format (`type` in FORMAT.md 2.4), so this is a **spec change** first, and a bigger one: an older app refuses a show with an unknown type ("…which this version of ThornCue doesn't know"). Agree it with Connor before starting.

1. **Spec**: FORMAT.md 2.4 (the type and which fields it uses) and 2.5 (exactly how it plays), schema, fixtures (a valid show with one, and `invalid/unknown-cue-type.tqs` still refused by older rules), reference tool, CHANGELOG. Sync (as above).
2. **`crates/tqs/src/manifest.rs`**: a new `CueType` variant, plus `CueType::parse` and `as_str`; then `normalise_cue` for which fields apply (silence and fade-out ignore `asset`; only audio loops).
3. `cargo check --workspace` now lists every `match` on `CueType` / `CueKind` that's missing the new case. Work through them:
   - `crates/engine/src/plan.rs` `CueKind`, and the mapping in `src-tauri/src/playback.rs` `plan_for`;
   - `crates/engine/src/core.rs` `fire`: what GO does (look at the `Silence` and `Fadeout` arms for a control cue on the show clock);
   - `crates/tqs/src/audio_export.rs` (the cue list's Type column) and `src-tauri/src/audio_export.rs` (cues with no audio have no file);
4. **Engine tests** for its playback rules, against `ladder-dc.wav`.
5. **Adding one**: an `Edit` variant (or extend `AddControl`) in `src-tauri/src/editing.rs`, a command in `edit_cmds.rs`, a toolbar button in `src/screens/Show.svelte`.
6. **UI**: `CueType` in `src/lib/api.ts`; the row's type label and notes in `src/screens/Show.svelte`; which inspector fields show in `src/components/Inspector.svelte`.
7. **FEATURES.md** row and a `parity` issue for the web.

## Run the tests

```bash
cargo test --workspace                 # everything (needs the Linux libraries for src-tauri)
cargo test -p tqs -p engine            # the two Tauri-free crates: no webview libraries needed
cargo test -p engine --test engine w1  # tests in one file whose names contain "w1"
cargo test -p thorncue editing         # app unit tests whose names contain "editing"
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all                        # fixes formatting; CI runs it with --check
npm run check                          # TypeScript + Svelte
npm run tauri dev                      # the app, with live reload of the UI
```

Engine tests use `TestBackend` (no sound card). To hear something, use `npm run tauri dev` and fixture 02 (`docs/format/fixtures/valid/02-all-features.tqs`), whose expected behaviour is tabled in `docs/format/fixtures/README.md`.

There are no automated UI tests. Check UI changes by hand in `npm run tauri dev`, including a webview reload (right-click → Reload) while a cue plays: it must keep playing.

## Sync the spec

When thorncue-spec's `VERSION` is ahead of line 1 of `docs/format/CHECKSUMS`:

1. In the spec repo: `tools/sync-format.sh ../thorncue-desktop`.
2. Here: `cargo test -p tqs` (format_copy and the fixture tests). Implement whatever the new version adds, or open an issue in the spec repo saying it's not done yet.
3. PR titled `Sync docs/format to thorncue-spec <version>`.

## Release (the desktop's "deploy")

Don't tag without Connor asking.

1. Bump the version in **three** files, the same number: root `Cargo.toml` (`[workspace.package] version`), `package.json`, `src-tauri/tauri.conf.json`. Run `cargo check` and `npm install` so `Cargo.lock` and `package-lock.json` follow. One commit, "Release X.Y.Z", whose body lists what's new since the last release (see `git show 67fd02a`).
2. Merge to `main`, then tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. `.github/workflows/release.yml` builds unsigned installers on Linux, Windows and macOS and attaches them to a **draft** release. This is the only time Windows and macOS code is compiled, so a platform-specific mistake shows up here first.
4. Check the draft's assets (`.msi`/`.exe`, `.dmg`, `.AppImage`/`.deb`), then publish it. ThornCue Web's `/download` page picks up the newest published release by itself (within 10 minutes).
