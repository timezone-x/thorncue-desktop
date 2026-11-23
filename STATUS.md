# Status

Where ThornCue desktop stands, for whoever picks it up next. Written 2026-11-23 against `main` at `8b662f4`. Update it whenever a milestone lands or a decision is made; the detailed history is [`docs/PROGRESS.md`](docs/PROGRESS.md).

## In one paragraph

The app works end to end for running a show: import (file or ThornCue Web), edit, trim, group, play with every FORMAT.md 2.5 rule, separate headphone audition output, crash recovery, keep-awake, `.tqs`/`.tqc`/`.tqg` and audio exports. Released as **0.3.0** (draft installers for all three OSes from the `v0.3.0` tag). The export rework (Export ▾ and Export audio…, spec 1.2) is merged but **not yet in a release**: 10 commits since `v0.3.0`. The rest of milestone M8 (show readiness) and the new "Header and menus" design are what's left. Tests, clippy and svelte-check are green.

## What works (and how sure we are)

| Area | State | Checked how |
|---|---|---|
| Playback: GO, Stop all, Pause, standby, J, pre-wait, fades, loop, auto-continue, silence/fade-out cues, live volume, master, GO lockout, stop fade, double-Esc panic | Done | 63 mock-backend engine tests, sample-accurate; fixture 02 recorded through a null sink. **Never checked by ear on a real interface.** |
| Webview reload doesn't stop playback | Done | By hand (M3) |
| Library: import `.tqs` / legacy web zip / audio-export zip, open, duplicate, delete to trash, `.bak` recovery | Done | Fixture tests + app tests |
| Import from ThornCue Web (token, list, update, join links) | Done | Mock-server tests + once against a local thorncue-web. **Keychain untested on macOS/Windows.** |
| Editing, autosave, groups, bulk add, `.tqc`/`.tqg` | Done | `editing.rs`, `library.rs` tests; by hand |
| Trim/cut editor, fade handles, undo | Done | Engine tests for the curve; by hand |
| Separate audition output (spec issue #9) | Done | Engine + routing tests. **Two physical devices never tested.** |
| Keep-awake, crash recovery (part of M8) | Done | `session.rs` tests; not run in the app |
| Sample show + first-run welcome | Done | `sample.rs` tests |
| Export ▾ (cue as .tqc/WAV/MP3), Export audio… zip (spec 1.2, section 7) | Done, **unreleased** | Render fixture, MP3 tests, zip layout tests; by hand under Xvfb |

## Half-built

- **M8 show readiness** (spec issue #8). Done: keep-awake, crash recovery. Left: output buffer size (Auto/256/512/1024, through `CpalBackendSettings.config` in `crates/engine/src/lib.rs` `cpal_factory`); device-lost recovery beyond the warning and Restart; memory budget with streaming fallback (see `docs/KNOWN-ISSUES.md` #1); opening `.tqs`/`.tqc`/`.tqg` from the OS (file association in `src-tauri/tauri.conf.json` plus a handler); optional master limiter (W8); a Settings switch for keep-awake.
- **Header and menus** (spec issue #22, spec `design/DESIGN.md` "Header and menus", added 2026-11-22). The web has done it (thorncue-web `main`). Desktop still has the old header: needs **Show ▾** (Export .tqs…, Export audio…, Duplicate show), removing the header Inspector button and web-code label, and **More ▾** on Library rows. Copy that section into this repo's `DESIGN.md` first.

## What's next, in order

1. **Release 0.4.0** with the export rework once it's been heard on real hardware (`docs/HOWTO.md` "Release"). Ask Connor first.
2. **Header and menus** (#22). Small, self-contained, and the web is the reference.
3. **By-ear and hardware checks** that only a person can do: a real interface, two physical outputs (audition rules), unplugging mid-cue, the keychain on macOS and Windows. Record results in `docs/PROGRESS.md`.
4. **M8 remainder**, highest value first: memory budget (long shows on 8 GB laptops), file association, buffer size, limiter.
5. Cheap fixes from `docs/KNOWN-ISSUES.md`: #6 (stop fade during pre-wait), #5 (drop audition output off the engine thread), #3 (async open/close).

## Open decisions (need Connor)

- **Should Space fire GO while a dialog is open?** Today it doesn't (KNOWN-ISSUES #4); the web now fires GO over menus. Decide once for both apps and write it in the spec's `design/DESIGN.md`.
- **Custom cue numbers** (spec issue #16, "to be designed"). Touches the format (FORMAT.md 7.3 numbering too), so spec first.
- **Code signing** for macOS and Windows installers (cost vs the unsigned-build warnings in the README).
- **CI on Windows/macOS** before release day (KNOWN-ISSUES #2): costs CI minutes.

## Where to start reading

[`AGENTS.md`](AGENTS.md) (rules and commands) → [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) Part 1 → [`docs/TOUR.md`](docs/TOUR.md) → [`docs/HOWTO.md`](docs/HOWTO.md) for the change you want to make → [`docs/KNOWN-ISSUES.md`](docs/KNOWN-ISSUES.md). Shared rules and the feature list are in `timezone-x/thorncue-spec` (`SESSIONS.md`, `FEATURES.md`).
