---
type: doc
purpose: Index of open work, by priority, one line per item linking its notes in tasks/. Remove items once done.
audience: [claude, human]
updated: 2026-11-28
read_order: 2
see_also: [README.md, docs/vision.md]
status: living
---

# TODO

An index: one line per open item, linking its notes in `tasks/` where it has any (hub `PREFERENCES.md`, Task list). Git history and `CHANGELOG.md` keep what shipped.

**Next:** the Redwater Act 1 commission, 23 of 33 pieces left: [`tasks/redwater/TODO.md`](tasks/redwater/TODO.md).

## Tasks

- [ ] Every page (keys first, then the workshop, session board, studies and voices) moves to React Native on jeff-ui-native: [`jeff-ui-project`](../jeff-ui-project/tasks/phone-apps-native.md)
- [ ] Redwater Act 1, music for the dnd engine's Redwater campaign: [`tasks/redwater/TODO.md`](tasks/redwater/TODO.md)
- [ ] Browser check of the jeff-ui pages (0.4.0) on a phone: studies height, tag shelf labels, set strip, keys settings, piano colors

## P1: make the core loop good

- [ ] Sampled instruments and kit via `smplr`, blocked on Jeff's choice of how packs load: [`tasks/smplr-samples.md`](tasks/smplr-samples.md)

## P2: app architecture and hosting

- [ ] Split the web app into its own deployable folder: [`tasks/app-hosting.md`](tasks/app-hosting.md)
- [ ] Host the split app on Cloudflare (Pages/Workers): [`tasks/app-hosting.md`](tasks/app-hosting.md)

## P3: depth and polish

- [ ] MP3 export on top of WAV (ffmpeg.wasm or a script), if smaller files are wanted; WAV stays the default
- [ ] Semantic palette search (local embeddings), only once keyword matching visibly fails
- [ ] Waveform / piano-roll preview in the bench
- [ ] Record a built piece's source plan: a `source` field written by `song:build`, pointing at `plans/<name>.json`
- [ ] `compositions:list` CLI (`--kind`, `--tag`, `--motif`) on `library.ts`'s search functions
- [ ] Split `composition-spec.md` and `lofi-chain.md` out of the README into `docs/` as they grow
- [ ] Better lo-fi mix bus: sidechain/ducking, tape stop, tuned defaults
- [ ] In-app song-idea submission, after the Cloudflare host: [`tasks/app-hosting.md`](tasks/app-hosting.md)
- [ ] Melody quality passes: motif repetition, tension/resolution, phrase contour rules

## P4: speculative

- [ ] MIDI export (`@tonejs/midi`) so pieces open in a DAW
- [ ] Loudness-normalize exports to a target LUFS
- [ ] Palette "temperature": a dial for how adventurous generation is
- [ ] Scene presets for D&D: one-word triggers ("ambush", "tavern", "boss") bundling palette, tempo and section shape

## Backlog

Name and link only; notes are in `tasks/backlog/`. Don't open them or suggest these as next work unless Jeff asks.

(none yet)
