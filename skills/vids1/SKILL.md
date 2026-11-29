---
name: vids1
description: Write, render, and check animated videos with Vids1, a Godot tool that turns a Markdown script into a cartoon (flat characters, offline TTS voices, captions, music). Use when asked to make a Vids1 video/episode, write an episode script, render one wide/vertical/square, or check a render.
---

# Vids1: Markdown script → video

Vids1 lives in `Vids1/vids-1` of https://github.com/nofatetech/LeoLucasGame1. All paths below are relative to that folder. Its code is the source of truth for what a script can say; `docs/timeline-spec.md` describes the format but also lists planned verbs that are not built yet.

## Setup (once per machine)
Done when `./render.sh cow` ends with `render.sh: done` and the log says `tts=on`.
1. Clone the repo; install Godot 4.x and ffmpeg (both on `PATH`).
2. Piper TTS: extract the [piper release](https://github.com/rhasspy/piper/releases) so the binary is `~/Apps/piper/piper` (or set `VIDS_PIPER_BIN`), and put each voice's `.onnx` + `.onnx.json` from [piper-voices](https://huggingface.co/rhasspy/piper-voices) in `~/Apps/piper/voices/`. Needed voices: `grep -rhoE "[a-z]{2}_[A-Z]{2}-[a-z_]+-(x_low|low|medium|high)" universes | sort -u`. Without Piper, lines play as beeps (`tts=off (tone)`).
3. First run on a fresh clone: `godot --headless --path . --import`.

## Make a video

1. **Write** `episodes/<name>.md`. Copy the shape of an existing episode (`episodes/cow.md` is short; `episodes/promo_vids1.md` uses moods and `style:`). Pick from what exists:
   - cast: character ids in `universes/*/characters/` (`cast: { alias: id }` in frontmatter)
   - captions: `captions: roles` labels lines with the script alias (`store_owner:` → "Store owner:"), for one character playing named roles; `off` drops the name; default `names` (the character's name).
   - directives: the `match verb` in `_normalize()` of `domains/script/script_parser.gd`
   - `[sfx: …]` and `[music: …]` names: `SFX` / `MUSIC` in `domains/audio/audio_library.gd` (procedural placeholders)
   - `{mood: …}` on a `## Scene:` line: `domains/mood/mood_library.gd`
   - `style:`: `BUILTIN` in `domains/style/style_library.gd`, or `universes/<u>/styles/<id>.tres`
   - 3D: `stage: 3d` + `set: <id>` (a folder in `sets/`; without `set:` the first scene's `location — time` picks it, else a grey void set). Marks and camera setups are the `Marks/` and `Setups/` children of `sets/<id>/set.tscn`. Any 2D episode also renders in 3D with `--stage 3d`. Scenes may use sluglines (`## INT. KITCHEN — NIGHT`); `> …` lines are action for the reader, never spoken. Blocking (3D only, ignored in 2D): `[place: leo at door, lucas at chair]` before the first line sets opening positions; `[walk: leo to counter]`, `[run: …]`, `[sit: lucas at chair]`, `[stand: lucas]`, `[turn: leo to lucas]`, `[look: leo at fridge]`, or `[block: leo walks to lucas]`; targets are marks or cast aliases. Moves run alongside dialogue; put `[wait: arrive leo]` where the next line must wait for it. Seats are marks with `metadata/seat = true`. Actors are rigged and animate on their own (idle, talking gestures, walk, sit); `[anim: leo dance]` plays a clip (dance, cheer, pickup, interact, punch, wave, kneel, jump, or any clip name in `actors/ual/`), held until the actor moves. `render.sh --body mannequin` renders with the simple procedural actors. Some sets take their own directives: `[viz: …]` or `[cue: <verb> <args>]` go to the set's `cue()` (see the set's script for what it understands); a set without one warns `has no cue()`. Camera (3D only): the auto-editor already cuts (opens on the master, over-the-shoulder then close-ups on the speaker, reactions on long lines, master while someone walks), so add camera verbs only for intent: `[shot: wide|two|medium on leo|close on leo|ots leo over lucas|insert <prop>|setup <name>]` (on a dialogue line it holds for that line; on its own line until the next line starts), `[camera: push-in 1.2|pull-out 2|shake 0.3|handheld|setup <name>]` (write moves after any `[shot:]` on the same line), `[lens: 35]`, `[focus: leo]`. Moving camera: `[camera: track leo]` (beside them as they walk), `[camera: follow leo]` (behind), `[camera: pan leo]` (turns to keep them), `[camera: pov leo]` (first person); `[camera: manual]` stops the auto-editor so shots hold until the next one, `[camera: auto]` resumes it. A set's own `Setups/` cameras may be animated by the set; `[shot: setup x]` follows them exactly. Props move too: `[move: truck to dock_2]` (add `slow`/`fast` or m/s), `[move: truck along road]` (a set `Paths/` route), `[place: truck at gate]`, `[wait: arrive truck]`; `[camera: track|follow|pan|mount truck]` films them (`mount` = car-mount). Demo set: `loading_yard`. Props for inserts are the `Props/` children of the set. The render log lists every cut (`[Editor] Cut …`): read it to check the edit. Plan and what is built: `docs/plan-3d.md`.
   Lines are `alias: (emote) text`. The `(emote)` is kept out of captions and speech but not rendered yet; delivery (voice speed, expressiveness, colors) comes from the scene's `{mood: …}`, so put a line that needs a different tone in a scene with that mood. Dialogue is the clock, so time everything relative to lines and `[wait: s]`, never absolute seconds. Set `language:` (`en`/`es`) to match the cast's voices.
2. **Render** — `./render.sh <name> [style] [--lang <code>] [--stage 2d|3d]` → `output/<name>[_<stage>][_<style>].mp4` (the stage suffix only when `--stage` is given). 3D renders run at about 7% of real time. It needs a display (`xvfb-run` is used when there is none); a Godot window flashes during the render. Done when it prints `render.sh: done` with no `WARNING: Directive not yet supported` lines (each one is a directive that silently did nothing: rewrite it with a supported verb). Before every render `render.sh` runs a prep check and prints a call sheet; it stops on errors (unknown cast, mark, prop, path, setup, clip). Run `./render.sh <name> --check` alone to see problems in a second. `--tier previs` renders a fast draft (half size; 3D grey-box with shot name and timecode burnt in, ~3× faster) for checking blocking and cuts before the final render.
3. **Check** — `<this skill's folder>/scripts/inspect.sh output/<name>.mp4`, then Read the `_sheet.png` it writes. The check is on the final file: every re-render (even a one-line edit) gets a fresh `inspect.sh` run and sheet read. Done when every one of these holds for the file you hand over:
   - size matches the style (wide 1280×720, vertical 1080×1920, square 1080×1080)
   - audio present, `max_volume` near 0 dB, `mean_volume` above about −30 dB
   - every character fully in frame, captions readable, scene moods visible as background/grade changes
4. Report the MP4 path and duration. To publish it, hand the MP4 to the `shopify-publish` skill's `upload`.

## Gotchas
- 3D needs Forward+; `render.sh` and the Studio dock add `--rendering-method forward_plus` for 3D episodes. A 3D episode launched any other way renders with flat lighting.
- New set assets: `tools/polyhaven.py model|texture|hdri <id> sets/<set>/assets` (CC0, writes LICENSE.txt), then `godot --headless --path . --import`. This repo is public: commit only CC0/CC-BY assets.
- `--headless` renders give 0-byte video (the dummy renderer can't draw). Audio-only work can run headless.
- A freshly added `class_name` is unknown to a headless run until the editor rescans: `preload()` the script by path instead, or the run fails to parse and hangs.
- Movie Maker bakes the resolution at launch, which is why `render.sh` writes `override.cfg` before starting. A leftover `override.cfg` makes `render.sh` stop; delete it if no render is running.
