---
type: task
summary: "Sampled instruments and kit via `smplr`, blocked on Jeff's choice of how packs load"
status: waiting
next_by: jeff
waits_on: ["Jeff's pick of how sample packs load"]
updated: 2026-11-28
---

# Sampled instruments and kit via `smplr`

Swap synth piano/pad/drums for real samples behind the same instrument interface.

**Blocked on a decision, not on code:** `smplr` resolves its packs from remote CDNs (`smpldsnds.github.io`, `gleitz.github.io`), and `assets/samples/` is empty and gitignored by an explicit earlier decision that sample packs are too large to commit. Wiring it as-is makes every render depend on the network and stop being reproducible, the property [`docs/rendering.md`](../docs/rendering.md) went to some trouble for (see the seeded impulse response). Pick one:

- commit a small curated pack and load from disk;
- allow a network fetch at render time, and accept that a render is no longer hermetic;
- add a `sampler` voice kind that loads a local pack when present and falls back to the synth voice when it isn't, so the shelf degrades rather than breaks.

The synth voices are not a placeholder that failed: they audition instantly with nothing downloaded, which is why they were chosen. The gain here is realism on `piano`/`pad`/`drums` specifically.
