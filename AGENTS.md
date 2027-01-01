# AGENTS.md — handover for AI coding agents

Read this first, then `LOGBOOK.md` (newest entry first). This file holds the
owner's standing rules; they are not written down anywhere else.

## What this is

**AnatoClash**: a Clash of Clans–style free-to-play base builder where the base
is a human body. The target is a shippable, monetisable F2P game with CoC's
proven timer economics and retention. React 19 + Vite 6 + Tailwind 4 +
TypeScript, PixiJS v8 renderer (default) plus a legacy DOM renderer. Purely
client-side; saves go to `localStorage`.

Default branch: `main` (development history is on `claude/game-review-k79xr1`, merged in pull request #1).

## Commands

```bash
npm install
npm run dev        # http://localhost:3000
npm test           # tests/invariants.ts — economy invariants, must stay green
npm run lint       # tsc --noEmit
npm run build
```

Before every commit: `npm run lint`, `npm test`, `npm run build` all clean.

## Owner's standing rules (do not override)

1. **Replicate Clash of Clans first, adjust later.** Economy numbers come from the
   CoC wiki verbatim (`src/data/cocTables.ts`). Never invent a number and present
   it as CoC's. If a value is ours, say so and put it in `CALIBRATION`.
2. **No death loop.** Bad play slows the body down (floor 10% output); nothing is
   ever destroyed and every penalty is recoverable.
3. **Progress is always possible, even for a free player.** Harder, never
   impossible. No upgrade may cost more than the storage reachable at its Brain
   level (tested).
4. **Real anatomy.** Organs at their real counts (2 lungs, 2 kidneys, 2 ureters,
   2 adrenals, everything else 1). Only organs taught at grade 8–10 level.
   Don't split organs (no "5 lung lobes") to hit CoC's building counts — scale the
   organ's numbers instead (see `bodyEconomy.ts`).
5. **Maximum biological accuracy within the game mechanics.**
6. **Combat is parked.** Raids are a single button that pays the expected raid
   income (3-minute cooldown). Do not build a combat module or reopen this as a
   question unless the owner asks.
7. **Keep `LOGBOOK.md`.** Add an entry at the top for every working session that
   changes something: what changed, why, how it was verified, what is CoC vs ours.
8. Don't present guesses as facts; verify against the code or the wiki.
9. Don't spend large effort on something a human could do quickly — ask instead.

## The economy model (summary — details in `src/data/bodyEconomy.ts`)

- **Nutrients** — the only currency. Carries CoC's Gold *and* Elixir: food makers
  earn a Gold Mine + Elixir Collector, every cost is CoC's price in nutrients.
- **Oxygen** — not a currency, a **supply/demand budget**. Breathing organs (lungs,
  nose, windpipe, diaphragm) add supply; every other organ demands oxygen by level.
  A build/upgrade is blocked if demand would exceed supply. Maxed breathing at
  Brain L exactly covers the on-pace demand at Brain L.
- **Waste** — food in reverse: made with every nutrient, cleared by kidneys (+
  ureters/urethra helpers) and the large intestine into the bladder/rectum,
  emptied by a free flush. Left in the blood it throttles output to a 10% floor.
- **Jobs**: Make, Hold, Clear, Help (multiplies another organ), Wall. An organ can
  have more than one (e.g. large intestine makes nutrients and clears waste).
- **Body-wide multipliers** (cap 1.0 = CoC pace): heart + vessel layout (shorter
  vessels better), spinal cord keeping level with the Brain.
- **Brain** = Town Hall (stores, produces nothing). **Walls** = skull, ribcage,
  backbone, skin, each holding sections on CoC's wall table (instant, no builder).
- **Glands**: pituitary = gem trickle; thyroid = unlocks the production boost.
- Gem (hormone) economy, builders, obstacles, achievements, Star Bonus, gem-skip
  curve: CoC's rules verbatim.

On-pace calibration vs CoC is asserted per Brain level 1–12 in the tests
(income, storage, waste fill time exact; spend/builder time within ~4%).

## Where things are

| Path | What |
|---|---|
| `src/data/cocTables.ts` | CoC wiki values, verbatim. **Do not edit numbers.** |
| `src/data/bodyEconomy.ts` | How CoC tables map onto organs; `CALIBRATION` = every number that is ours |
| `src/data/organData.ts` | Organ definitions, roles (`ORGAN_ECONOMY`), real counts, unlock levels |
| `src/services/simulationEngine.ts` | Tick, offline progress, placement/upgrade checks, oxygen, waste, vessels, walls, faucet, save migration |
| `tests/invariants.ts` | The invariant suite (`npm test`) |
| `src/App.tsx` | Shell and state wiring |
| `src/components/pixi/` | WebGL renderer; `organShapes.ts` is placeholder art |
| `docs/coc-mechanics-reference.md` | CoC research notes with sources |
| `LOGBOOK.md` | Full history of changes and decisions |

CoC wiki data is fetched via the Fandom API (HTML pages return 402):
`https://clashofclans.fandom.com/api.php?action=parse&page=<Page>&prop=wikitext&format=json`

## Open items

- Combat (parked) — gives walls and defence organs (adrenals, thymus, spleen,
  lymph nodes, bone marrow) their purpose.
- Organ art: no PNGs yet; shapes are procedural placeholders.
- Server-authoritative clock before any monetisation (the clock is client-side).
- Parked combat/LMS code and some unused dependencies still ship.
