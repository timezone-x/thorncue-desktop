# A guided tour of ThornCue desktop

A reading order for learning this codebase, for someone comfortable with Python who's new to Rust. Each stop says what to read and what to look for, and explains each Rust idiom **the first time it appears**, with a `file:line` to look at. After that, the idiom isn't explained again.

Before you start, skim [`ARCHITECTURE.md`](ARCHITECTURE.md) Part 1 (the map and the flows). Keep it open: the tour goes deep, the map keeps you oriented.

Line numbers are correct as of this writing and will drift. If one is off, search for the function or type name.

You don't need to understand kira (the audio library) in detail. You need to know that it owns the audio thread, that a *sound* plays on a *track*, that tracks can carry *effects*, and that a *clock* ticks in sync with the audio.

---

## Stop 0: how Rust projects are laid out (10 minutes)

**Read:** `Cargo.toml` (root), then `crates/tqs/Cargo.toml`.

- A **crate** is one library or program (like a Python package). A **workspace** (root `Cargo.toml`, `[workspace] members = …`) builds several crates together with one lock file (`Cargo.lock`, like a pinned `requirements.txt`) and one `target/` folder (build output; never commit it).
- `[workspace.dependencies]` declares versions once; a crate then says `serde.workspace = true` to use it.
- `[profile.dev.package.kira] opt-level = 3` makes the audio crates fast even in debug builds. Without it, decoding in `npm run tauri dev` is painfully slow.
- `edition = "2024"` picks the language edition. Some syntax used below (`if let … && let …` chains) needs 2024.

Commands you'll use: `cargo build`, `cargo test -p tqs` (one crate), `cargo test --workspace` (all), `cargo clippy` (the linter; CI treats every warning as an error), `cargo fmt` (the formatter; never argue with it).

## Stop 1: the error type: `crates/tqs/src/error.rs` (15 minutes)

**Look for:** how a failure becomes a sentence for the operator.

- **Enums carry data.** `pub enum TqsError { Invalid(String), Io { action, path, source } }` (line 6). Unlike Python enums, each variant can hold different fields. `Invalid` holds one `String`; `Io` holds three named fields.
- **`#[derive(...)]`** (line 5) asks the compiler to write code for you. `Debug` makes it printable with `{:?}`. `thiserror::Error` is a library macro that implements the `Error` trait; the `#[error("…")]` line above each variant (lines 8, 11) *is* its `Display` text, which is the message the user sees.
- **`pub` / `pub(crate)`**: `pub` is visible outside the crate; `pub(crate)` only inside it. Everything else is private to its module.
- **`impl Into<String>`** (line 21): "any type that can turn into a `String`", so callers can pass `"text"` or a `String`. It's a generic written short.
- **Returning a closure** (line 25, `fn io(...) -> impl FnOnce(std::io::Error) -> Self`): `io("open", path)` doesn't build an error; it returns a small function that will, once it's given the OS error. That's what makes `File::open(path).map_err(TqsError::io("open", path))?` read so well (next stop). `move |source| …` (line 30) means the closure takes ownership of `action` and `path`.
- **`pub type Result<T> = std::result::Result<T, TqsError>;`** (line 38): a type alias, so the rest of the crate writes `Result<Manifest>` instead of `Result<Manifest, TqsError>`.

**`Result` and `?`, the most important idiom in this codebase.** Rust has no exceptions. A function that can fail returns `Result<T, E>`: either `Ok(value)` or `Err(error)`. Writing `?` after a call means "if this is `Err`, return that error from *my* function right now; otherwise give me the value". It's Python's exception propagation made visible, one character per call site. `map_err` converts one error type into another before `?` passes it up.

## Stop 2: reading a package: `crates/tqs/src/read.rs` (30 minutes)

**Look for:** the "check everything, then rename" pattern that means a bad import leaves nothing behind (CLAUDE.md rule 4).

- Line 53: `let file = File::open(path).map_err(TqsError::io("open", path))?;`. All of Stop 1 in one line.
- **`&Path` vs `PathBuf`, `&str` vs `String`**: the `&` types are *borrowed* views (you can read, not keep); `PathBuf` / `String` are *owned*. Functions take `&Path` / `&str` when they only need to look. This is Rust's ownership system: every value has one owner, and others borrow it for a while. The compiler checks borrows never outlive the owner, which is why there's no garbage collector and no use-after-free.
- **`&mut dyn FnMut(Progress)`** (line 40): a borrowed, mutable "callable that takes a `Progress`". `dyn` means "decided at runtime" (like passing any Python function); the alternative, generics (`impl FnMut`), is decided at compile time.
- **`let Some(minfo) = by_name.get("manifest.json") else { return Err(...) };`** (line 67): `let … else`. If the pattern doesn't match, run the `else` block, which must leave the function. It's "unwrap or bail" without nesting.
- **Drop does the cleanup.** Line 115 makes a `tempfile::TempDir`. When a value goes out of scope, Rust runs its `Drop` code; for `TempDir` that deletes the folder. So every `return Err(…)` and every `?` below line 115 cleans up by itself: nothing in this function deletes anything explicitly. `move_into_place` (line 193) renames the folder into the library and then calls `tmp.keep()` (line 200), which disarms the delete. This pattern (RAII) replaces Python's `try/finally` and `with`.
- **`#[cfg(unix)]`** (line 210): compile this only on Unix. Windows gets the `#[cfg(not(unix))]` branch. This is how platform code is written; CI only builds Linux, so be careful here (see AGENTS.md).
- **`if let Some(parent) = path.parent() && let Ok(d) = File::open(parent) { … }`** (line 211): `if let` runs the block only if the pattern matches; edition 2024 lets you chain several with `&&`.

Then skim `crates/tqs/src/zipcheck.rs` `check` (line 69) to see FORMAT.md 1.3 as code, and `write.rs` `write_manifest_package` (line 85) for the export side.

## Stop 3: the show's data model: `crates/tqs/src/manifest.rs` (45 minutes)

**Look for:** the types (`Manifest` line 76, `Cue` line 209) and the normaliser (`normalise_manifest_of` line 721, `normalise_cue` line 413). Read the module comment at the top first: it says why this doesn't use serde's automatic parsing.

- **`struct`** = a Python dataclass with fixed, typed fields. **`impl Manifest { … }`** = its methods. `&self` is a borrowed `self`; `&mut self` lets the method change it.
- **`Option<T>`** (`pub asset: Option<String>`): Rust has no `None`-able types by default. `Option` is either `Some(value)` or `None`, and the compiler makes you handle both. `match` handles every case explicitly; `if let Some(x) = …` handles one.
- **`?` on an `Option`** (`asset_path_id`, line 336): in a function returning `Option`, `?` returns `None` early. Same idea as with `Result`.
- **`match`** (e.g. `num`, around line 288): like a `switch` that must cover every case. Arms can bind values (`Some(Value::Number(n)) =>`). `_` is the catch-all.
- **Iterator chains** (line 371: `list.iter().take(MAX_CUTS).filter_map(|p| { … }).collect()`): lazy pipelines like Python generator expressions. `|p| …` is a closure (lambda). `collect()` builds the result; the type annotation on the left (`Vec<[f64; 2]>`) tells it what to build.
- **Lifetimes, `'a`** (`struct Wire<'a>`, line 95): `Wire` holds *references* into a `Manifest` (`&'a Generator`) instead of copies, so serialising doesn't clone the cue list. `'a` names "however long the borrowed manifest lives"; the compiler then guarantees a `Wire` can't outlive it. You only write lifetimes when a struct holds references, or when a function returns one and the compiler can't guess which input it came from. Most code never needs them.
- **Traits, by implementing one** (`impl Serialize for Manifest`, line 110): a trait is an interface (Python's `Protocol` / an abstract base class). serde's `Serialize` says "this can be written as JSON (or anything)". Here it's written by hand so the on-disk JSON leaves out `show` for cue files and `groups` when empty; most types just `#[derive(Serialize)]`.
- **`#[serde(rename = "type")]`, `#[serde(flatten)] extra`** (around lines 211 and 230): attributes that control the JSON shape. `flatten` on `extra` puts unknown fields back at the top level, which is how a newer spec's fields survive an older app (FORMAT.md 2.6).

## Stop 4: the engine's inputs and outputs: `plan.rs` and `state.rs` (15 minutes)

`crates/engine/src/plan.rs` and `crates/engine/src/state.rs`. Short files. **Look for:** what the engine is told (`ShowPlan`) and what it reports (`Snapshot`, `Event`).

- **`#[serde(tag = "state", content = "reason")]`** (`state.rs` line 8): how `PrepState::Failed("bad header")` becomes `{"state":"failed","reason":"bad header"}` for the UI. Compare with `EngineSnapshot` in `src/lib/api.ts` (line 135): the TypeScript side is written by hand to match.

## Stop 5: threads, `Arc`, `Mutex` and channels: `crates/engine/src/thread.rs` (40 minutes)

**Look for:** how the app talks to a thread that owns the audio device, without ever waiting for it.

- **`std::thread::Builder::new().name(…).spawn(move || { … })`** (line 94): a real OS thread (no GIL: threads truly run in parallel). `move` hands ownership of everything the closure uses to the new thread.
- **Channels** (`let (tx, rx) = unbounded::<Msg>()`, line 87): a thread-safe queue. `tx` (sender) can be cloned and given to many threads; `rx` (receiver) is read by one. `crossbeam_channel::select!` (line 111) waits on several receivers *and* a timeout at once: a command, a finished decode, or 10 ms passing. This loop is the whole engine thread.
- **`Arc<T>`** (line 88, `Arc::new(Shared { … })`): "atomically reference-counted". Rust normally allows exactly one owner; `Arc` lets several threads share one value, freed when the last `Arc` goes. `shared.clone()` (line 92) copies the *pointer* and bumps the count; it doesn't copy the data.
- **`Mutex<T>`** (`snapshot: Mutex<Snapshot>`, line 32): the data lives *inside* the lock, so you can't touch it without locking. `.lock()` returns a guard; the lock is released when the guard is dropped (Drop again). `.lock()` returns a `Result` because a thread that panicked while holding it "poisons" it; this code treats that as "busy" rather than crashing (`thread.rs` `snapshot`, line 203).
- **Atomics** (`restarting: AtomicBool`, line 31; read at line 183, set at line 190, cleared on the engine thread at line 117): a single value many threads can read and write without a lock. `Ordering::Release` on the write and `Acquire` on the read mean "everything I did before this write is visible to whoever reads it". Use these two as a pair and you'll be right.
- **`impl Drop for Engine`** (line 212): custom cleanup. When the app drops its `Engine`, this tells the engine thread to stop and waits for it (`join`).
- **Generics with trait bounds** (`pub fn start<B: EngineBackend, A: EngineBackend>(…)`, line 71): `B` is "some type that implements `EngineBackend`". The real app passes kira's cpal backend; tests pass `TestBackend`. The compiler makes a separate copy of `start` for each, so there's no runtime cost.
- **`impl FnMut(…) + Send + 'static`** (lines 72–76): "a callable you may call repeatedly (`FnMut`), that can move to another thread (`Send`), and that doesn't borrow anything short-lived (`'static`)". `'static` here is a *bound*, not "lives forever": it means the closure owns everything it holds. Threads need that, because the compiler can't know when a thread will finish.

## Stop 6: a trait we define: `crates/engine/src/backend.rs` (20 minutes)

- **`pub trait EngineBackend: Backend + 'static { … }`** (line 11): our own interface, and it *extends* kira's `Backend`. Any type that wants to be an engine backend must be a kira backend and also answer `take_device_error` and `watch_for_stalls`.
- **Implementing it three times**: `impl EngineBackend for CpalBackend` (line 37, the real show output), `for TestBackend` (line 134, a fake sound card that only produces audio when a test asks it to `render`), `for AuditionBackend` (line 291, our own cpal stream for headphones). This is how the engine is tested without a sound card: the code under test doesn't know which one it has.
- Skim `AuditionBackend::start`: a cpal stream on its own thread, an atomic for "device gone", and a callback that runs on the audio thread. Note the comment: no allocation, locks or logging there (CLAUDE.md rule 2).

## Stop 7: the playback rules: `crates/engine/src/core.rs` (1.5 hours; the heart)

Big file, but it reads top to bottom. **Look for:** the command list (`enum Command`, line 58), `handle` (line 453), then follow GO: `go` (725) → `fire` (753) → `start_audio` (798) → `play_from` (840). Then `stop_all` (961), `tick` (1527), `retire_finished` (1582), `on_prep` (1433), `restart` (1401).

- **`pub struct Core<B: EngineBackend, A: EngineBackend = B>`** (line 242): a generic struct with a *default* type parameter: `Core<TestBackend>` means "and the audition output is a `TestBackend` too".
- **`Box<dyn FnMut(…) -> … + Send>`** (`ManagerFactory`, line 35): a heap-allocated callable whose concrete type is hidden (`dyn`). Used when a struct needs to *store* "some function". (`impl Trait` works for arguments and return values, not fields.)
- **Enums as state machines** (`enum Running`, line 152): a running entry is either an `Audio { … }` sound or a `Timer { … }`. `match` forces every code path to handle both.
- **`std::mem::take(&mut self.running)`** (line 568): moves the vector out and leaves an empty one behind. This is how you loop over a list while rebuilding it, without the borrow checker objecting that you're reading and writing `self.running` at once.
- **Methods that take `&mut self`** everywhere: `Core` is plain single-threaded code. All the threading lives in `thread.rs`, which is why `Core` can be tested by calling `handle` and `tick` directly (see `crates/engine/tests/engine.rs`, `render` at line 79).
- Read the comment above `set_paused` (line 1009) for how Pause freezes pre-waits: the show *clock* pauses with the show *track*.

**Then read two tests** in `crates/engine/tests/engine.rs`: `w1_go_on_a_decoding_cue_then_stop_all_never_starts_it` (line 317) and `stop_all_panic_go_and_restart_leave_the_audition_alone` (line 1551). They show how a behaviour is pinned down: build a `Core`, send commands, render audio, assert on samples.

## Stop 8: the audio thread: `crates/engine/src/gain.rs` (30 minutes)

**Look for:** how a fade is applied sample by sample, and how the engine thread talks to the audio thread without locks.

- **`impl Effect for CueGain`** (line 223): implementing kira's trait means kira calls our `process` for every block of audio, on the real-time audio thread. If `process` waits for anything (a lock, the allocator, a log file), the audio glitches. So:
- **`Shared`** (line 39) is all atomics. `f32` and `f64` can't be atomic directly, so they're stored as their bit patterns (`to_bits` / `from_bits`) in `AtomicU32` / `AtomicU64`.
- **`impl EffectBuilder for CueGainBuilder`** (line 99) with `type Handle = CueGainHandle;`: an *associated type*. The trait says "building gives you an effect and some handle type, which you name". The handle is what the engine keeps to change the volume or request a stop fade (`stop_with_fade`, line 63).
- `envelope` (line 161) is the one definition of a cue's fade shape. The trim editor's drawn gain line and the WAV/MP3 export call the same function, so what you see and export is what plays.

## Stop 9: the app layer: `src-tauri/src/` (1 hour)

Read in this order: `lib.rs`, `commands.rs` (just the transport part, from line 353), `playback.rs`, `edit_cmds.rs` `edit` (line 28), `editing.rs` `apply` (line 295), `saver.rs`, `library.rs` `open` (line 439).

- **`pub struct AppState`** (`lib.rs` line 30): everything the app shares between commands, handed to Tauri with `app.manage(…)`. Fields that change are wrapped in `Mutex` (`settings`, `open_show`); `engine` doesn't need one because `Engine::send` only needs `&self`.
- **`#[tauri::command]`** above a function makes it callable from JS as `invoke("name", { args })`; `tauri::generate_handler![…]` (`lib.rs` line 105) is the list of every command. Forgetting to add a new command here is the classic mistake (see HOWTO).
- **`State<'_, AppState>`** (`commands.rs` line 24): Tauri passes in the shared state. `'_` is "a lifetime the compiler works out": the borrow lasts for this call.
- **`state.settings.lock().map_err(|_| busy())?`** (`commands.rs` line 25): lock, turn a poisoned lock into the sentence "ThornCue is busy. Try again.", and `?` it back to the UI. Every command returns `Result<T, String>`, and Tauri turns `Err(String)` into a rejected JS promise.
- **`async fn` and `spawn_blocking`** (`commands.rs` `import_file`, lines 152–154): an `async` command runs off the main thread; `spawn_blocking(move || { … }).await` runs slow, blocking work (unzipping, hashing) on a thread pool and waits for it without freezing the window. There's no other async in this app: no tokio code of its own, no `async` in the engine. Plain (non-async) commands run on the main thread, so they must be quick (see KNOWN-ISSUES for the ones that aren't).
- **`anyhow`** (`library.rs`, `fsutil.rs`): inside the app, errors are `anyhow::Result` with `.context("what we were doing")` for the log; the command boundary turns them into a sentence. In the two library crates, errors are typed (`thiserror`) because their messages *are* the UI text.
- **A generic with a lifetime** (`settings.rs` `lenient`, line 68: `fn lenient<'de, D, T>(d: D) -> Result<T, D::Error> where D: serde::Deserializer<'de>, …`): you won't write these often. Read it as "for any deserializer `D` and any type `T` that can be read and has a default: try to read it, and if that fails use the default". The `where` clause lists the trait bounds; `'de` is serde's name for "the input being read".

## Stop 10: the UI: `src/` (1 hour)

Read `src/main.ts`, `src/App.svelte`, `src/lib/api.ts` (skim: it's the list of commands and the TS versions of the Rust types), `src/lib/engine.svelte.ts`, then `src/screens/Show.svelte` (the keyboard handler is at line 670).

- **Svelte 5 runes**: `let screen = $state<Screen>("library")` (`App.svelte`) is a reactive variable; assigning to it redraws whatever uses it. `$derived(…)` is a computed value; `$effect(…)` runs when its inputs change; `$props()` reads a component's inputs. Files that use runes outside a component end in `.svelte.ts` (`engine.svelte.ts`).
- **`invoke<T>("command", { args })`** (`api.ts`): calls a Rust command. Argument names are camelCase in JS and snake_case in Rust; Tauri converts.
- **The mirror pattern** (`engine.svelte.ts`): the UI never computes what plays next. It stores the last `Snapshot` from Rust and draws it. If it's ever unsure (window focus, a position for a cue it thinks isn't running), it asks Rust again (`resync`).
- **The `syncValue` action** (`src/lib/sync.ts` line 4): never overwrite an input the operator is typing in. Ported from the web's `setValue`.
- **Tokens only**: colours come from `src/styles/tokens.css` variables. A hex value in a component is a bug (AGENTS.md).

---

## Practice: three small changes to prove you've got it

Do these on a branch, run the checks in AGENTS.md "Before finishing", and throw the branch away (or keep it, if you like the change).

1. **Change a message and find its test.** The notice for GO at the end of the list is in `crates/engine/src/core.rs` `go` (line 725). Change its wording. Run `cargo test -p engine`. Does any test assert the text? (Search `crates/engine/tests/` for part of it.) Then find where the UI shows notices (`engine://notice` in `src/lib/engine.svelte.ts`). *You've practised: finding the rule in the engine, the test harness, and the event path to the UI.*

2. **Add a field to the snapshot and show it.** Add `pending_count: usize` to `Snapshot` in `crates/engine/src/state.rs`, fill it in `Core::snapshot` (`core.rs` line 1768) from `self.pending.len()`, and fix every place the compiler then complains about (`Snapshot::empty`). Add `pending_count: number` to `EngineSnapshot` in `src/lib/api.ts`, and show it somewhere in `src/screens/Show.svelte` while you test. Run `cargo test --workspace` and `npm run check`. *You've practised: the Rust struct → serde → event → hand-written TS type chain, and letting the compiler find every place to update.*

3. **Write an engine test.** In `crates/engine/tests/engine.rs`, add a test that loads three cues (copy the setup from `go_on_a_running_cue_restarts_it`, line 386), sends `Command::MoveStandby(-5)` and checks `core.standby()` is 0, then `MoveStandby(10)` and checks it's 2 (`MoveStandby` clamps to the last cue; `SetStandby` can go one past it, meaning "end of list": see `handle`, line 453). Run just your test with `cargo test -p engine --test engine <name>`. *You've practised: the TestBackend harness and reading `Core::handle` closely.*
