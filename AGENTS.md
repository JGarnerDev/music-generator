---
title: AGENTS.md
purpose: Working rules for any agent in this repo (Claude imports it from CLAUDE.md). Routes to README.md.
audience: [claude, agents]
updated: 2026-12-20
read_order: 0
see_also: [README.md, CLAUDE.md]
---

# AGENTS.md

**Read [`README.md`](./README.md) first — it is the router.** This file only adds
working rules that don't belong in the human-facing README. Rules shared by all of
Jeff's projects are in the hub's `../AGENTS.md`; this file wins inside this project.

## Project

- **Frontmatter first.** Every markdown file opens with frontmatter; read it
  before the body to stay context-efficient. Add frontmatter to any md you
  create.
- **Script the repeatable.** If you do a deterministic chore twice, make it an
  npm script under `scripts/`.
- **Keep this file and the README small.** When a topic outgrows a screen, split
  it into its own frontmatter'd doc and link it.
- **`TODO.md`** is an index of open work by priority: one line per item linking its
  notes (`tasks/<name>.md`), no paragraphs or decision logs. Remove items once done,
  keep the **Next:** line true. A commission or other big piece of work gets
  `tasks/<name>/` with `PLAN.md` and `TODO.md`.
- **Backlog:** "put it in the backlog" moves an item's notes to `tasks/backlog/<name>.md` (a task folder to `tasks/backlog/<name>/`) and leaves only its name and link under `## Backlog` at the bottom of `TODO.md`. Don't read `tasks/backlog/` or suggest its items unless Jeff asks; pulling one back reverses the move.

### How to compose (default loop)

1. Parse the user's mood/scene/genre into search terms.
2. Look up matching `palettes/<kind>/*.md` (tags/slug/title) — kinds are
   `emotion` (mood + tonality), `genre` (groove), `timbre` (sound), `space`
   (the room), `era` (the period); see
   [`docs/palette-authoring.md`](./docs/palette-authoring.md). Layer an emotion
   with a genre/timbre for specific vibes rather than inventing new stored files.
3. Read [`docs/taste.md`](./docs/taste.md) — the rules derived from studies the
   user has actually thumbed up or down. It outranks your instincts and the
   palette's defaults, because it is the only file here that records *this*
   listener rather than a genre. Then decide **what makes this one worth hearing
   twice** before writing bars —
   where the peak is, what gets withheld, which sections move register, which
   phrase isn't 8 bars. That checklist is [`docs/hooks.md`](./docs/hooks.md);
   variety.md keeps pieces from resembling *each other*, hooks.md keeps a piece
   from being forgettable on its own. Then write a **short**
   `compositions/segments/<name>.json` (the moving core, not a
   full song) using the **emotion** palette's tonality + a progression. Shape:
   `src/engine/composition.ts`. (Only emotion palettes are directly composable;
   layer others with the blend resolver.) Fastest path:
   `npm run compose -- --mood "<scene>" --palette <emotion> --with <genre,timbre,…>`.
   Kind is the folder — `segments` by default, `--kind leitmotifs` for a short
   recurring theme other pieces will quote. See
   [`docs/library.md`](./docs/library.md).
4. Validate: `npm run composition:validate -- --file compositions/segments/<name>.json`.
5. **Render it** — `node scripts/run.ts job render -- --file compositions/segments/<name>.json`.
   The app plays files and synthesises nothing, so a piece you don't render is a
   piece the user cannot hear. Every edit to the notes needs a re-render with
   `--force`. Slow: budget ~5x the length of the piece, or `--audition` while
   iterating. Read [`docs/rendering.md`](./docs/rendering.md) before changing
   anything about how audio is produced — four designs were tried and three
   failed, and the failures are not guessable.
6. Tell the user to `npm run app` and hit Play — then ask for one adjustment. Be
   proactive first; refine after.

**Sounds are chosen, not invented per song.** Instrument tone lives in
`voices/<instrument>/<slug>.json`, and a track names one with
`"voice": "<slug>"`; omitting it gets the instrument's default.

Search, don't browse — the same scene words you parsed in step 1:

```bash
npm run voice:find -- --query "dusty spaghetti western standoff"
npm run voice:find -- --query "trumpet" --instrument lead
npm run voice:find -- --tags spaghetti-western     # every voice on that shelf
```

Each hit prints its id, tags and one line on when to pick it. Terms are
alternatives and more matches ranks higher, so a scene sentence works better
than a single keyword. Read [`voices/archive.md`](./voices/archive.md) when you
want the whole shelf at once — it is the same index, unfiltered, plus the fork
trees.

**Never read the voice JSONs to choose, and never open several to compare.** A
voice's `notes` field is the fork brief — a page of prose about why one number
is what it is — and reading a shortlist of them costs more context than the
piece costs to write. That is what `summary` and this search exist to prevent.

Forking is the one time you want the prose:
`npm run voice:find -- --brief <instrument>/<slug>` prints the fork chain and
the notes without the synth parameters around them. If the user wants a
*different sound* rather than different notes, that is the voice loop — fork,
render the probe, audition at `/voices.html`, approve — and it is
[`docs/voices.md`](./docs/voices.md), not an edit to `src/app/audio/instruments.ts`.
Approved voices are forked, never edited, and an approval needs a `--summary`
so the new voice gets an archive row.

**A note can bend.** `"bend": { "semitones": 2 }` on a note travels its pitch
while it sounds — `curve` is `guitar` (fast, settling), `meend` (slow, wide,
sitar) or `linear`; `release` brings it back. This is the *note's* gesture; a
voice's `vibrato` is the *instrument's* and happens on every note. Reach for it
on a lead line or a sitar phrase rather than adding chromatic grace notes, which
read as a trill. One bent note at a time per track — unbent notes on that track
are unaffected — and section voices decline it. `"legato": true` is its stepped
cousin — hammer-on, pull-off, tapping: the note isn't picked, the previous one's
string moves to it. [`docs/bends.md`](./docs/bends.md).

**A sour note is a clash, not a tuning problem.** Distorted guitars and twin
leads make three mistakes look like bad intonation: overlap inside one drive
(the renderer now chokes amped voices), a twin kept in the key while the chord
moved (`harmonize` now follows the chords), and a held tune note a semitone off
the chord's root or fifth — that one is yours. `song:build` prints every one as
`Clashes:`; get it to `none`, usually by changing the **chord** rather than the
tune, before rendering. For a hand-written segment there is no report, so check
the rules yourself. [`docs/clashes.md`](./docs/clashes.md).

**A sitar is not a guitar with a different tone.** If a part is for
`pluck/sitar-jawari`, read [`docs/sitar.md`](./docs/sitar.md) before writing
notes. The tone is already right; what makes it *not* a sitar is a moving
harmony underneath, a scale used identically in both directions, and no chikari.

**If the question is *how to approach* something** — "how should a guitar solo
go", "what makes a hook land" — that is not a piece, it is a **study**. Fan out
four attempts that differ on exactly one axis and let the user thumb them:

```bash
npm run study:new -- --concepts        # the concept shelf (~35, grouped)
npm run study:new -- --concept chorus-lift --axis register --mood "<scene>"
node scripts/run.ts job study-render -- --set chorus-lift/<set>
```

Then `/studies.html`. Verdicts land in the generated `studies/ledger.md`; you
turn recurring tags into rules in [`docs/taste.md`](./docs/taste.md) by hand,
and then **tear the study down** — `npm run study:clean -- --set <concept>/<set>
--yes`. A study is scratch: it exists to produce one rule, and a set left in the
bench with its finding already written invites a second verdict on a settled
question. So `taste.md` never names a study, a set, an id or a file — the files
will not exist. It has to read as a rule on its own.

Concepts and verdict tags are **fixed shelves in `src/engine/study.ts`** — a
concept invented for one study is a data point that can never be counted with
another, so extend the shelf there rather than by creating a folder. Written
axes (`phrasing`, `contour`, `note-choice`, …) come out scaffolded and
`"draft": true`: the composer cannot fan those out, so you compose the varying
part yourself before they render. Rules and the whole loop:
[`docs/studies.md`](./docs/studies.md).

**If the user plays you something on the keyboard** — "I want the hook to go
like this" and a `recordings/keys/<name>.take.json` — that is a performance, and
it is exact: the pitches are the keys pressed, the rhythm is when they were
pressed. Read it, don't guess at it:

```bash
npm run take:read -- --list
npm run take:read -- --file recordings/keys/<name>.take.json
npm run take:read -- --file recordings/keys/<name>.take.json --emit <slug>   # → compositions/leitmotifs/
```

The printed summary is the whole interface, same as a transcription. `--grid`
re-reads coarser for free; **finer is impossible** — the snap already happened.
`--emit` writes the notes, it does not render them, and moving the take to
another instrument drops the voice it was played with.

The take's **key is inferred**, not stated — right about the notes, and able to
pick the wrong end of a relative pair. The summary names the alternative; take
it with `--key <key>` rather than arguing with the degrees. A held bend is
recorded onto the note that was sounding, so `bend` in an emitted piece is
something the user *played* — see [`docs/bends.md`](./docs/bends.md). If they
want to *record* one, point them at `/keys.html` — it plays on load, no start
step — and tell them to turn the click on first, since recording starts on its
next downbeat and its tempo is the take's grid. [`docs/keys.md`](./docs/keys.md).
A take may also arrive from the **deployed keys app** on their phone, which has
no dev server to save to: it comes as a file or a pasted blob, and
`npm run take:import -- --file <path>` (or `--stdin`) lands it in
`recordings/keys/` and prints the summary — same take, same loop from there.
[`docs/deploy.md`](./docs/deploy.md).

**If the user hands you a recording** — "I want the hook to sound like this" —
that is not a composing problem, it is a transcription. You cannot hear it, so
the CLI's printed summary is the only thing you will ever know about the take:

```bash
node scripts/run.ts job transcribe -- --file recordings/<take>.wav --tempo 90 --key Am
node scripts/run.ts job transcribe -- --file recordings/<take>.wav --tempo 90 --key Am \
  --emit <slug> --confirm      # write a leitmotif, render it, A/B it against the take
```

Ask the user for the tempo and the key rather than guessing; grid fit cannot tell
a tempo from its double. Use `--mode shape` when the take demonstrates a gesture
you will rewrite in another key, `literal` when it *is* the part. **Every
correction takes `--requantize`** — the model runs once per take and everything
after is re-derived in seconds. Never re-run it just to try another tempo. Full
loop, flags and the four things it cannot do: [`docs/transcribe.md`](./docs/transcribe.md).

**If the user is prepping a D&D night** — "make me a playlist for session 14",
"what should play when the ambush starts" — the deliverable is a **session
plan**, not a pile of loose pieces. File each piece with `"campaign": "<slug>"`,
then write the running order:

```bash
npm run session:new -- --name "Session 14" --campaign redwater --cues loops/tavern-raid,leitmotifs/lioness-motif
```

Cues are library ids (`<kind>/<slug>`) and may name pieces you have not composed
yet — the board shows those as missing cues, which is the to-do list. **Render
every cue before you hand it over**: the board plays files, so an unrendered cue
is silence at the table. Then tell the user to open `/session.html`.
[`docs/sessions.md`](./docs/sessions.md).

**If it's for a game** (anything that plays under a scene on repeat), it needs a
loop, not a song: write a `plans/<name>.json` and
`npm run song:build -- --plan plans/<name>.json` instead of hand-writing notes,
and read [`docs/looping.md`](./docs/looping.md) first — the seam rules are not
guessable.

**A plan that names no knobs is the last plan again.** Three loops here became
one song by taking every default. Choose, per piece, *before writing bars*: a
rhythm **figure** per section, a **register**, a **kit voice**, **gains**,
**humanize**, and at least one phrase that isn't 8 bars. The builder prints which
ones you left alone — a nudge, not an error, but "I meant it" is the only good
reason to ignore it. Why each default is a trap, and the rules for choosing:
[`docs/variety.md`](./docs/variety.md). A section states its own `register` when
it should sit *above* the one before it — that is the contour knob, and it is
the one a chorus needs. A section's `bpm` / `rampTo` moves the tempo (the loop
must wrap at the tempo it starts at), and `doubles` double-tracks a part for
size — both in [`docs/looping.md`](./docs/looping.md).

For `compose` the scene words choose those knobs for you and it prints what they
picked; override with `--figure` / `--register` / `--tempo`, and reach for
`--form song` when the user asked for a piece rather than a sample. It also warns
when the new piece lands in the same key and tempo band as one already on the
shelf — that is rule 4 of variety.md, enforced. See
[`docs/knobs.md`](./docs/knobs.md).

## Commands

- **Long-running processes go through `node scripts/run.ts`.** `npm run app` starts
  the bench at <http://localhost:5175/> or reuses the one running; `job
  transcribe|render|study-render -- <flags>` runs those unless one is already
  running (`job <name> --detach -- <flags>` runs it in the background, surviving a Claude
  Code restart, and `wait <name>` blocks until it ends); `list` shows what's running, `stop <name>` stops it. A hook blocks the
  direct forms (`npx vite`, `npm run transcribe` …) and, when the session ends, stops the servers the
  session started (`npm run app -- --keep` survives). Config: `scripts/run.json`. The
  script is the hub starter's copy (positional commands, shared across projects);
  change it there first.

## Code style

- **No positional CLI args.** Scripts use named flags (commander). Match that
  when adding scripts.
- **Promote & test.** Reusable logic → `src/utils` (general) or `src/engine`
  (music). Add a `*.test.ts` beside it. Keep `src/app` (audio glue) thin.
- **React Compiler** memoizes the React apps (`src/dev/react-compiler.ts`, also in
  Vitest). Write no `useMemo`, `useCallback` or `memo`; avoid the shapes it
  skips (hub `PREFERENCES.md`, React Compiler).

## Testing

Before you finish:

- `npm test` and `npm run typecheck` pass.
- New pure logic has a test. New md has frontmatter. New chore has a script.

## Lint

The pre-commit hook formats staged code (Prettier, `ruff format`) and lints it (oxlint, `ruff check`). Lint errors block the commit. Configs: `.oxlintrc.json`, `ruff.toml`, `.prettierrc.json`, all shared across Jeff's projects.

Run by hand:

- JS/TS: `npm run lint`, `npm run format`
- Python: `uvx ruff@0.17.6 check --fix .`, `uvx ruff@0.17.6 format .`

**When you fix a lint error, add a line below** on how to write the code so it doesn't come back: the rule id, then what to do instead. Write code that follows these from the start. If an entry would help every project, also add it to the `## Lint` section of the hub starter's `AGENTS.md` (`Organized/.claude/skills/new-project/starter/AGENTS.md`).

- `ruff B007` (loop variable not used): name it `_` or `_name`.
- `react(refs)` (ref read or written during render): for "latest handler" use `useEffectEvent`; a ref that must track a prop gets assigned in `useLayoutEffect(() => { r.current = v; })`, not in the body. Destructure a hook's callback ref (`const { ref: scrubRef, ...scrub } = useScrubBar(...)`) rather than reading `obj.ref` in JSX.
- `react(set-state-in-effect)`: subscribe to outside state (media queries, stores) with `useSyncExternalStore`, not `useEffect` + `setState`.
- `react-hooks(exhaustive-deps)`: an effect that runs a plain function once (a first load) calls it through `useEffectEvent`.
- `react(immutability)` (closure reassigns a render local): build arrays with a `for` loop and `push`, not a `map` callback that bumps an outer `let`.
- `vitest(no-conditional-expect)`, `vitest(expect-expect)`: filter first, assert the filtered list is non-empty, then assert each item; no `expect` inside `if`.
- `eslint(no-unused-vars)`: delete unused imports, helpers and test fixtures; don't keep dead code around for reference.

## Git

- **Versioning** (`VERSION`, `CHANGELOG.md`): a change that breaks something a
  reader or script relied on (renamed script or flag, changed composition schema)
  bumps MAJOR, a new capability bumps MINOR, a fix bumps PATCH. New compositions,
  palettes, voices and renders never bump. A bump edits `VERSION` and `version` in
  `package.json` and prepends a dated `CHANGELOG.md` entry, committed together.
- Commit only when Jeff says so, straight to the default branch.
