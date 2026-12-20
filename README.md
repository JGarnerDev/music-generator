---
title: music-generator
purpose: Router and first-principles for the project. Read this before diving into code.
audience: [claude, human]
updated: 2026-11-12
read_order: 1
see_also: [AGENTS.md, CLAUDE.md, docs/vision.md, docs/rendering.md, docs/palette-authoring.md]
---

# music-generator

Conversational, code-driven **lo-fi music**. Describe a mood, a scene, a poem —
Claude composes a short, moving sample, renders it to a file, and you play it in
the browser. Built for two jobs: scoring a D&D scene on the fly, and turning
loose musical ideas into something you're pumped about.

> **How to read this repo:** every markdown file starts with frontmatter. Read
> the frontmatter first to decide if you need the body. This README is the
> router; follow the pointers instead of loading everything.

## First principles

1. **Sample first, then iterate.** Make the best, most moving few bars and check
   in. Don't render a whole song up front.
2. **Be proactive, then adjust.** Compose a concrete take from the request, then
   refine with the user — don't interview them first.
3. **Palettes carry the theory.** Human intent → musical direction lives in
   `/palettes/*.md`, not in Claude's head. Look palettes up; combine primitives
   ("spaghetti-western" = derived in conversation, not stored).
4. **Promote & test.** Reusable logic moves into `src/utils` or `src/engine` and
   gets a vitest. Pure logic is tested; audio glue is kept thin. See
   [Utils & testing culture](#utils--testing-culture).
5. **Script the repeatable.** Deterministic chores are npm scripts, not ad-hoc
   commands. Named flags only — **no positional arguments**.

## Where things live

| Path | What | Notes |
|---|---|---|
| `palettes/<kind>/*.md` | Intent → music: `emotion`, `genre`, `timbre`, `space`, `era` | Per-kind schema; see [palette-authoring](docs/palette-authoring.md) |
| `src/engine/` | Pure music brains | tonal, theory, arrange, validation — **tested** |
| `src/utils/` | Promoted general helpers | rng, timing, wav, mp3, loop seams — **tested** |
| `src/app/` | Browser player + the audio graph | React (`pages/`, `components/`, `hooks/`) over `audio/` — Tone.js glue, thin, not unit-tested. The graph runs only under `node scripts/run.ts job render`; the app itself just plays files |
| `compositions/<kind>/*.json` | Song specs (the Claude↔app contract) | Kind = folder = tab: `leitmotifs`, `segments`, `loops`, `songs`. See [library](docs/library.md); shape in `src/engine/composition.ts` |
| `voices/<instrument>/*.json` | Instrument sounds, several per instrument | Folder = instrument. Approved ones get a row in [`voices/archive.md`](voices/archive.md); the `notes` inside each file are its design record. Process in [voices](docs/voices.md) |
| `studies/<concept>/*.json` | Attempts at a musical *concept*, to be thumbed up or down | Folder = concept. **Scratch** — deleted once distilled into [`docs/taste.md`](docs/taste.md), which is the permanent record. Verdicts queue in the generated `studies/ledger.md`. Process in [studies](docs/studies.md) |
| `plans/*.json` | Section plans for long/looping pieces | Expanded by `npm run song:build`; see [looping](docs/looping.md) |
| `sessions/*.json` | Running orders for a game night — ordered cues into the library | Played from `/session.html`; written by `npm run session:new`. See [sessions](docs/sessions.md) |
| `recordings/keys/*.take.json` | Keyboard takes — a phrase played at `/keys.html` | Committed (they *are* the notes). Loop: [keys](docs/keys.md); from a phone, [deploy](docs/deploy.md) |
| `recordings/*.wav` | Guitar takes — "make the hook sound like *this*" | Audio gitignored, the `.notes.json` transcription beside it is committed. Capture rules: [`recordings/README.md`](recordings/README.md); the loop: [transcribe](docs/transcribe.md) |
| `scripts/*.ts` | Deterministic CLI chores | commander, named flags. `render.ts` is the big one: see [rendering](docs/rendering.md) |
| `src/dev/` | Dev-server middleware, render harness, render profiler | Never in the built bundle |
| `public/audio/` | Rendered MP3s + `manifest.json` — what the bench plays | Committed; written by `node scripts/run.ts job render` |
| `assets/samples/` | SoundFont/sample packs | Gitignored (large binaries) |

## Workflow

```bash
npm install
git config core.hooksPath .githooks   # once per clone: Markdown auto-fix on commit
npm run app        # five pages: / compositions · /voices.html · /studies.html · /session.html · /keys.html
node scripts/run.ts job render -- --all   # render every composition to public/audio/
npm test           # vitest (engine + utils)
npm run typecheck  # tsc --noEmit
npm run build:keys # the keys page alone, as a phone app → dist-keys/
```

- **Compose:** write/adjust a `compositions/<kind>/<name>.json` using a palette's
  tonality + progressions. Validate it:
  `npm run composition:validate -- --file compositions/<kind>/<name>.json`. Or generate
  one: `npm run compose -- --mood "<scene>" [--palette <emotion>] [--with <genre,timbre,…>] [--kind <kind>]`
  — layers blend via [`blend.ts`](docs/palette-authoring.md#blending). The beat
  rides along with the genre: an emotion alone is drumless, `--with lofi` arrives
  with a kit. See [grooves](docs/grooves.md).
  - Your scene words pick the **knobs** — rhythmic figure, register, tempo within
    the palette's band, whether the harmony moves inside the bar — and `compose`
    prints which words chose what. Override with `--figure` / `--register` /
    `--tempo`; ask for a longer piece with `--form song`, which adds an intro and
    a B section with its own harmony. See [knobs](docs/knobs.md).
- **Play a game:** file the campaign's pieces with `"campaign": "<slug>"`, then
  build tonight's running order — `npm run session:new -- --name "Session 14"
  --campaign redwater --cues <ids>` — and open `/session.html`. Number keys fire
  cues, the bar scrubs, and the header counts anything that has not been
  rendered. See [sessions](docs/sessions.md).
- **Quote a theme:** `npm run motif:quote -- --into <composition> --motif <slug>
  --at-bar <n>` writes a leitmotif into another piece, transposed into its key.
  See [library](docs/library.md).
- **File it:** kind is the folder, and the bench tabs mirror it. Sweep or
  promote with `npm run compositions:organize` — see [library](docs/library.md),
  which also covers **leitmotifs** (themes other pieces quote via `motifs`).
- **Render, then audition:** `node scripts/run.ts job render -- --all` writes an MP3 per piece
  into `public/audio/` (plus a `.loop` file for anything with a loop window).
  Then `npm run app` and hit Play — the app only ever *plays files*, so playback
  can't stutter however dense the arrangement, and everything is ready the
  moment the page loads. **Changed the notes? `node scripts/run.ts job render -- --file <path>
  --force`** — the audio has no idea the composition moved. Full flags, speed
  numbers, and the designs that failed first: [rendering](docs/rendering.md).
- **Loop it (game music):** give the piece a `loop: {startBar, endBar}` and the
  render writes a seamless, tail-wrapped `<name>.loop.mp3` beside the full take.
  Long loops are built from a section plan:
  `npm run song:build -- --plan plans/<name>.json`. Rules for the seam and for
  fighting fatigue: [looping](docs/looping.md).
- **Pick a sound:** `npm run voice:find -- --query "<scene>"` searches the shelf
  by scene words, instrument or tag and prints a row each — id, tags, and when
  to reach for it. `--brief <instrument>/<slug>` prints one voice's fork chain
  and design notes instead. Whole shelf at once:
  [`voices/archive.md`](voices/archive.md).
- **Design a sound:** instrument tone lives in `voices/<instrument>/<slug>.json`,
  not in the code, so it can be settled once instead of re-argued inside every
  song. Fork one (`npm run voice:new -- --instrument bass --slug sub-drone`),
  render its probe (`npm run voice:render -- --voice bass/sub-drone`), audition
  it at `/voices.html` with Play/Pause, then
  `npm run voice:approve -- --voice bass/sub-drone --summary "<one line>"`. A
  track picks one with `"voice": "<slug>"`; approved sounds get a row in
  [`voices/archive.md`](voices/archive.md) — `--summary` is that row, and the
  long why-it-works goes in `--notes`, which the index deliberately leaves in
  the file. Full loop: [voices](docs/voices.md).
- **Bend a note:** a note can travel while it sounds — the blues whole-step
  push, a sitar's meend. Add `"bend": { "semitones": 2 }` to the note; `curve`
  picks `guitar`, `meend` or `linear`, `release` brings it home. It belongs to
  the note, where a voice's `vibrato` belongs to the instrument and happens on
  every note it plays. One bent note at a time per track (unbent notes on the
  same track are unaffected), and section voices decline it. Fields, curves and
  the reasons: [bends](docs/bends.md).
- **Play an idea in:** the phrase is in the user's hands, not in words. Open
  `/keys.html` and play the computer keyboard — the page is an instrument on
  load, with no Start button, because the first keypress is itself the gesture a
  browser needs before it will make a sound. `Z` is middle C, the row above is
  the black notes, `Q` starts the octave up, and holding `F` or `K` bends a
  whole step (recorded onto the note that was sounding). Hit Record; stopping
  prints the take as scale degrees and a rhythm lane; Save writes
  `recordings/keys/<name>.take.json`, and **that path is the handoff**. Read it
  with `npm run take:read -- --file <path>`, or `--emit <slug>` to write it
  straight into `compositions/leitmotifs/`. **Turn the click on and set its
  tempo before playing** — it runs free, it is never recorded, and recording
  waits for its next downbeat, so the bars you were already playing over are the
  count-in. The take asks only for a name: the key is inferred from the notes
  and the grid is re-readable afterwards. The one page here that synthesises,
  and why that does not contradict [rendering](docs/rendering.md):
  [keys](docs/keys.md).
- **Play an idea in on a phone:** the keys page is also the one page here that
  can be deployed — it needs no library, no renders and no dev server, so
  `npm run build:keys` produces a static app you install on a home screen and
  play offline. The handoff is the one thing that changes: with no server to
  write to, a take is handed to the phone (Share / Download / Copy) and comes
  back with `npm run take:import -- --file <path>`. Hosts, the install, the
  shelf that survives a discarded tab, and what the deployed copy cannot do:
  [deploy](docs/deploy.md).
- **Decide an approach:** a *study* is a short attempt at a musical concept
  ("guitar solo", "chorus lift") made to be judged. Fan out four that differ on
  exactly one axis — `npm run study:new -- --concept chorus-lift --axis register
  --mood "<scene>"` — render them (`node scripts/run.ts job study-render -- --set <concept>/<set>`),
  then thumb them at `/studies.html`. Verdicts accumulate in the generated
  `studies/ledger.md`; the rules drawn out of them are
  [`docs/taste.md`](docs/taste.md), which composing reads. Once a set has given
  up its rule, delete it — `npm run study:clean -- --set <concept>/<set> --yes`
  (dry run without `--yes`). Studies are scratch; `taste.md` is the record, and
  is written to stand without them. Full loop: [studies](docs/studies.md).
- **Use a recorded idea:** the user plays a hook on the guitar and wants *that*
  tune. `node scripts/run.ts job transcribe -- --file recordings/<take>.wav --tempo <bpm> --key
  <key>` prints it as scale degrees and a rhythm lane — Claude cannot hear audio,
  so that text is the whole interface. Add `--emit <slug> --confirm` to write a
  leitmotif, render it, and stand the original take beside it in the bench for an
  A/B. `--mode shape` keeps only the intervals and rhythm, for when the gesture is
  wanted in another key. Corrections are free: `--requantize` reuses the saved
  detector output so the model runs once per take. Capture rules:
  [`recordings/README.md`](recordings/README.md); the loop:
  [transcribe](docs/transcribe.md).
- **New palette:** `npm run palette:new -- --kind emotion|genre|timbre --slug <slug> --title "<t>" --tags a,b,c`
  (writes `palettes/<kind>/<slug>.md`). Add `--parent <slug>` for a **subtype**
  (`desert-rock` → `rock`): it states only its deltas and inherits the rest.
  `npm run palette:tree` prints the hierarchy. See
  [palette-authoring](docs/palette-authoring.md).

## Utils & testing culture

- Born inline, **promoted on second use**. When a helper in the app or a script
  proves reusable, move it to `src/utils` (general) or `src/engine`
  (music-specific) and add a `*.test.ts` next to it.
- **Pure functions are the tested surface.** Anything that can be pure, is —
  that's why timing, arrangement, theory, validation, rng, seam-wrapping and
  audio encoding live outside the audio graph. Audio (`src/app`) stays thin so
  little is untested.
- Tests live beside source (`foo.ts` + `foo.test.ts`) and run in Node.

## Deeper docs

- [`docs/vision.md`](docs/vision.md) — why the project exists: use cases,
  desired outcomes, design philosophy behind these principles.
- [`docs/rendering.md`](docs/rendering.md) — how compositions become audio
  files, why rendering is a CLI chore and not a button, and what not to try
  again.
- [`docs/voices.md`](docs/voices.md) — designing instrument sounds: the
  fork → render → audition → approve loop, the probe études, and how a song
  names a voice.
- [`docs/bends.md`](docs/bends.md) — bending a note's pitch while it sounds: the
  three curves, why `at` matters, and the one-bend-at-a-time rule.
- [`docs/sitar.md`](docs/sitar.md) — why a sitar voice playing a Western line
  still sounds like a guitar, and the raga grammar that fixes it.
- [`docs/looping.md`](docs/looping.md) — writing music that repeats for minutes:
  seam rules, tail-wrapped exports, section plans.
- [`docs/library.md`](docs/library.md) — how `compositions/` is filed by kind,
  and how leitmotifs are written once and quoted by other pieces.
- [`docs/grooves.md`](docs/grooves.md) — the drum step notation a genre palette
  carries, the kit pieces, and the swing rule that fails silently.
- [`docs/variety.md`](docs/variety.md) — why the first four loops came out as one
  song, the knobs that prevent it, and the rules for choosing them. Read before
  writing a plan or a segment.
- [`docs/knobs.md`](docs/knobs.md) — how scene words choose those knobs, how to
  override them, and how a new piece is checked against the shelf.
- [`docs/hooks.md`](docs/hooks.md) — the other half: what makes a piece worth
  hearing twice, genre-independent. Contour, withholding, negative space, one
  surprise. Read with variety.md before writing bars.
- [`docs/clashes.md`](docs/clashes.md) — why a note sounds "slightly out of
  tune" when nothing is: distortion grinding overlapping notes, a twin line kept
  in the key while the chord moved, held tune notes against the root or fifth.
  What the engine handles, what `song:build` reports, the checklist.
- [`docs/studies.md`](docs/studies.md) — the third bench: attempts at a musical
  concept, four at a time on one axis, judged by ear so the approach is chosen
  rather than defaulted.
- [`docs/taste.md`](docs/taste.md) — what those verdicts added up to. The rules
  this listener's music is written by. Read at step 3, with hooks.md.
- [`docs/keys.md`](docs/keys.md) — the computer keyboard as an instrument: the
  play → record → hand-over loop, the three settings that decide what a take
  means, what it refuses to play, and why this page is allowed to synthesise
  when nothing else is.
- [`docs/deploy.md`](docs/deploy.md) — the keys page as a deployed phone app:
  what ships and why only that page, the three hosts, installing it, and how a
  take played away from the repo gets back into it.
- [`docs/transcribe.md`](docs/transcribe.md) — a recorded guitar take becomes
  notes: the record → read → emit → confirm loop, literal vs shape, and the four
  things it cannot do.

Progressive disclosure — split a section into its own frontmatter'd doc once it
outgrows a screen here. Planned: `docs/composition-spec.md`,
`docs/lofi-chain.md`. Not written until needed.
