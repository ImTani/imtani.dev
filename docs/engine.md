# Engine notes

Working notes for the simulation substrate. **No visual decisions are made
here** — the art direction is unresolved. Anything visible in `index.html` or
`src/render/debug.ts` is a test harness and is meant to be thrown away.

## Commands

The checkpoint under `src/generated/` is produced by the build and is not
committed — regenerating it is deterministic, so there is nothing to preserve,
and committing it would diff the entire grid on every build. `dev` and
`typecheck` bake it themselves, so a fresh clone needs no extra step.

```
npm test        # 20 tests, no framework — Node 24 strips types natively
npm run bench   # substrate throughput and what it implies for catch-up
npm run bake    # recompute the checkpoint to now
npm run build   # bake, typecheck all three environments, bundle
npm run dev     # harness at :5173
npm run deploy  # wrangler deploy — site and Godot proxy in one Worker
```

## Invariants

These are load-bearing. Breaking any one of them breaks the shared world.

**Width must be a multiple of 32.** With no partial trailing word, a one-cell
row shift is a word-wise rotate and the toroidal wrap costs nothing. A width of
200 leaves 24 padding bits per row that must be masked after every operation,
and every place that mask is forgotten is a right-edge bug that surfaces days
later.

**No `Math.random`, ever.** `src/engine/prng.ts` is counter-based: every draw is
a pure function of `(seed, counter)`, so checkpointing the generator means
storing one integer and there is no way for two clients to drift.

**No `Math.sin`, `cos`, `pow` or `exp` in the engine.** These are
implementation-defined in ECMA-262 and differ between V8 and JavaScriptCore. The
reward feeds arm selection, which selects the rule, which determines every
subsequent cell — a one-ulp difference would eventually produce a visibly
different world on Safari. `src/engine/metrics.ts` is integer-only for this
reason and must stay that way.

**`src/engine` must run unchanged in Node and the browser.** `tsconfig.node.json`
checks it without DOM types specifically to enforce this, because `tools/bake.ts`
runs the engine at build time. Browser-only code lives outside `src/engine`.

**Byte order is explicit.** Checkpoints serialise through a `DataView` as
little-endian. Reading a `Uint32Array`'s buffer directly is host-endian and a
snapshot baked on one machine would decode to noise on another.

## Two things that were discovered rather than designed

**The world can die, and the empty grid is absorbing.** No rule in the arm set
has B0, so a world that reaches zero population stays there and every arm then
scores zero — the bandit can never learn its way out. Because the search is
guaranteed to try every arm, extinction was not a risk but a certainty:
`B34/S34` emptied the grid at step 420 on the first run. Hence the immigration
floor in `config.ts`, which is a rule of the world rather than a patch on one.

**A floor that only prevents death produces an impoverished world.** The first
version topped up to just past the floor, and the world then sat at 2–4% density
scoring ~2,700 where it had opened at 9,026, because no rule can rebuild
structure from a grid that sparse. Immigration now restores to the peak of the
reward band. The world consequently has a cycle: HighLife thins it out over
roughly ten hours of world time, immigration fires at 4%, it rebuilds.

## Measured

Substrate is 192×120 — 23,040 cells in 2,880 bytes, **57.8 µs/step**.

The tick is **one second**. The first version was one minute, which made
catch-up almost free and the world almost static — optimising the wrong thing.
Worst-case catch-up is set by the rebake interval, not by the age of the site:

| since last bake | steps | catch-up |
|---|---|---|
| **six hours** | 21,600 | **1.2 s** |
| one day | 86,400 | 5.0 s |
| one week | 604,800 | 35.0 s |

`rebake.yml` is meant to run six-hourly to hold the first row. Until the hub
replaces the holding page, only the noindex `/harness` runs the substrate, so it
runs daily — the floor set by the Actions cache's 7-day eviction (see the note
in `rebake.yml`). That 1.2 s is not a stall:
the client advances in bounded chunks across frames, so the world is on screen
immediately and fast-forwards to the present while you watch — which shows the
history is real rather than claiming it.

`tools/bake.ts` resumes from the previous snapshot rather than replaying from
the epoch, or the job's own cost would grow with the age of the site: 51 s after
one week, roughly half an hour after a year, four times a day. Resuming is
caching, not a change to the world — a checkpoint at step N produces exactly
what replaying to step N produces, which is what the determinism tests hold, so
the world stays verifiable from the seed by anyone willing to spend the half
hour.

## Not built yet

The fast surface layer, the creature, the narrator, the personal layer in
localStorage, the live feeds, and every part of the visual language.
