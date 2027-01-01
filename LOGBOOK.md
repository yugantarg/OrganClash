# AnatoClash — Development Logbook

A running summary of changes, newest first. One entry per working turn.
Each entry: date, a short title, what changed and why, how it was verified,
and the commit (if pushed).

---

## 2027-01-01 — Handover file for other AI tools

- Added `AGENTS.md` (read automatically by Codex and most coding agents): the
  owner's standing rules, the economy model, file map, commands, open items.
- README: added `npm test`, the new data files and tests to the layout; removed
  the stale "tap for resources" row (tapping only collects).
- Verified on a fresh container: `npm ci`, tsc, 333/333 tests, build all clean.

**Commit:** (this turn)

---

## 2026-11-13 — Review of the body redesign; walls on CoC's wall table

**Review (independent of the build's own tests):**
- Simulated free players through the real engine calls (a session every 4h or
  12h, with and without vessels and the raid button, 60 days). No dead ends: every
  session had a move or was simply saving. Without vessels progress is roughly
  3x slower (the unplumbed floor), as intended.
- **Finding:** per-upgrade pace matches CoC, but total content did not. With only
  ~36 organs and no walls, a player with the raid button maxed Brain 12 in about
  a month and then sat at full storage with nothing to spend on. CoC's long tail
  comes from walls (and defences, which are parked).
- Browser check in both renderers: old save migrates, oxygen gating shows its
  reason, no new console errors.

**Built:**
- **Walls (CoC verbatim).** Pulled "Wall/Home Village" from the wiki: 13 levels
  to TH12, costs 0 / 1k / 5k / 10k / 20k / 30k / 50k / 75k / 100k / 200k / 500k /
  1M / 1.5M, counts 25-300 by Town Hall. Skull, ribcage, backbone and skin stay
  single organs (real count); each holds SECTIONS. A section is strengthened
  instantly, with no builder, at CoC's wall price; the organ shows its weakest
  section's level. Total sections at each Brain level equal CoC's wall count.
  Maxing all 300 costs about 1.05 billion nutrients — the late-game sink.
- Organ panel: "Strengthen 1" and "Strengthen N" (all affordable).
- Build tray now lists buildable organs first, then by unlock level.

**Ours, not CoC's:** how CoC's wall count is shared across the four wall organs
(25 each on unlock, later growth split evenly); walls use no oxygen (so the
oxygen budget stays calibrated to the working organs); wall sections earn no
stars (they would make the Star Bonus trivial). Walls have no effect until
combat exists — they are a sink and a protection number, as stated in the panel.

**Verified:** tsc clean, 333/333 tests (37 new for walls), build clean.

**Still open:** combat (parked) gives walls and defence organs their purpose;
organ art; server-side clock.

**Commit:** (this turn)

---

## 2026-11-12 — The real body: one currency, oxygen as a budget, waste in reverse

Replaces the previous entry's organ roles (that turn's producer/storage mix is
superseded). Design approved by the owner: "Go with A".

**Organs (real counts only, grade 8–10 syllabus).** Two lungs, kidneys, ureters
and adrenal glands; one of everything else. Added: nose, diaphragm, mouth, food
pipe, gall bladder, rectum, ureters, urethra, skull, backbone, pituitary. No
adipose tissue. Each organ has a job; the large intestine has two.

| Job | Organs (unlocks at Brain level) |
|---|---|
| Make nutrients | stomach 1, small intestine 2, large intestine 4 (also clears waste) |
| Help a maker | mouth 3 + food pipe 5 → stomach; pancreas 6 + gall bladder 9 → small intestine |
| Store nutrients | liver 1 (also cuts waste 20%), muscles 3 |
| Oxygen supply | lungs ×2 1, nose 2, windpipe 3, diaphragm 4 |
| Clear waste | kidneys ×2 1; ureters ×2 2 and urethra 3 help them |
| Hold waste | bladder 1, rectum 4 |
| Pace (body-wide) | heart 1, spinal cord 3 |
| Walls | skull 2, ribcage 3, backbone 4, skin 5 |
| Glands | thyroid 2 (unlocks the boost), pituitary 3 (gem trickle) |
| Defence (parked) | bone marrow 4, adrenals ×2 5, thymus 6, spleen 6, lymph nodes 7 |

**Economy.**
- *Nutrients* are the only currency. A food organ earns a Gold Mine's AND an
  Elixir Collector's output; every cost is CoC's price in whichever resource CoC
  charged. Food makers + helpers = 7 organs on CoC's own collector unlock
  schedule, so they use CoC's table verbatim.
- *Oxygen* is supply vs demand, never spent. Every non-breathing organ demands
  oxygen (weight × stage curve; weights from resting physiology: brain, liver,
  muscle ≈ a fifth each, heart ≈ a tenth). A build or upgrade reserves its
  target level's demand and is blocked with "Needs N more oxygen — upgrade
  breathing" if it does not fit. Breathing never needs oxygen, so there is
  always a move. Breathing level L needs Brain L; maxed breathing at Brain L
  supplies exactly the on-pace demand at L (Brain reserving its next level).
- *Waste* mirrors food: made with every unboosted nutrient, cleared out of the
  blood by kidneys (+ helpers) and the large intestine into the bladder and
  rectum, faster when the blood holds more (filtration follows concentration).
  Full stores stop clearing; blood waste above tolerance slows output gradually
  to a 10% floor. Flush is free and instant.
- *Pace*: the heart and spinal cord at CoC's defence level for the Brain cost
  nothing; each level behind costs everyone 10%, floor 60%. Never above 100%.
- *Derived tables*: where the body has a different count than CoC (breathing 5
  vs 7 collectors, food stores 2 vs 4 storages, waste system 7 vs 4 storages),
  level L is the L-th Brain step at which that CoC budget grows, and its cost,
  time and stat are CoC's growth there ÷ the real organ count.

**Calibration vs CoC (on-pace body, Brain 1–12, `npm test` prints the table):**
income, food storage and bladder fill time match CoC exactly (0.00%); spend and
builder time match exactly at Brain 1–9 and run 2.2–3.9% over at 10–12 (the
breathing tail); oxygen supply equals demand within 0.12% (rounding).

**Numbers that are ours, not CoC's** (all in `CALIBRATION`, bodyEconomy.ts):
oxygen stage curve and weights; breathing tail +10% of the TH9 collector budget
per level at Brain 10–11; clear margin 1.5×; liver relief 20%; blood tolerance
2 h (min 2,400) with the floor at 2×; unveined clear 30%; pace −10%/level, floor
60%; hypoxia floor 10%; pituitary at 40–100% of CoC's Gem Mine; starting stock
1,000 (Brain L1 storage). Also ours: boost needs the thyroid and costs CoC's
price ×2 per food organ (each is two CoC collectors); boosted output makes no
waste; raids and the Star Bonus pay the Gold-side share twice; CoC's two harvest
achievements each count half of nutrients collected; vessel prices are the old
two-currency prices summed.

**Measured:** a fresh body saves Brain 2 in ~3 h on one stomach; a full bladder
gives 2 h before anything slows; from the 10% floor a flush restores full speed
in ~1.5 h.

**Save migration** (schema 3 → 4): banked nutrients and hormones kept; old
oxygen bank → Treasury; organs beyond the real count removed and refunded in
full at current prices to the Treasury; levels clamped to the new tables; old
oxygen bubbles become nutrient bubbles; vessels to removed organs dropped.

**UI:** HUD shows `O₂ used/supply` (red when full) and bladder + blood waste;
build menu, organ dock and inspector show nutrient cost, oxygen use/supply and
the block reason; no oxygen costs anywhere. Both renderers draw the new organs
(placeholder shapes).

**Not done / deviations:** walls are single organs on CoC's Cannon table, not
segments on CoC's wall table (that table was never pulled and combat is
parked); lymphatic vessels no longer do anything economic; water is gone.

**Verified:** `tsc` clean; `npm test` 296/296; `vite build` clean; browser:
an old schema-3 save migrates (1 stomach kept, 850 refunded), a fresh game shows
`O₂ 120/120` and blocks the heart with the oxygen reason, the Brain-6 demo
renders in both renderers; only the pre-existing 404 in the console.

**Commit:** (this turn)

---

## 2026-11-12 — Symmetric producers, a Brain that only stores, visible storage cap

1. **Oxygen producers match nutrient producers.** Before: 2 oxygen-track organ
   types (Lungs ×2, Trachea ×1 = 3 buildable) against 9 nutrient-track types;
   Bone Marrow and Thyroid also produced *both* resources at the full collector
   rate while counting as one nutrient collector. Now every collector makes
   exactly one resource. Oxygen: Lungs (Brain 1, ×2), Trachea (Brain 3, ×1),
   Bone Marrow (Brain 4, ×3, was ×2, now oxygen only: red-cell production),
   Spleen (Brain 4, ×1, now oxygen: red-cell recycling) = 7 at Brain 4+.
   Nutrients: Stomach (1, ×3), Intestine (2, ×2), Liver, Pancreas, Thyroid (3, ×1
   each; Thyroid lost its oxygen output), Spinal Cord (4, ×1), Muscle (4, ×3).
   Availability ≥ `cocCollectorCount` for both resources at every Brain level
   1–12, and the existing per-resource collector cap makes it exactly equal.
   Old saves: an organ that changed role keeps (and can collect) what it banked;
   an old base over the new oxygen cap keeps its producers but cannot add more.
2. **The Brain produces nothing.** Its `nutrientsPerSec` output is gone, so the
   live tick and offline progress give it zero (it still sets Town Hall storage
   and still has its small hormone chance). Removed the "+3 🧠" tap text and the
   "collect neural energy" welcome line. Bootstrap from the starting stock
   (750/750, plus 40/30 already on the Brain's bubble): Stomach costs 150 oxygen,
   Lungs 150 nutrients, both placeable at once with the two free builders.
   Brain L2 (1,000 nutrients) is then reached in ~5.5 h of collecting with no
   Heart, ~3.7 h with a Heart and arteries. A base with nothing left can always
   raid (230 of each at Brain 1), which covers both first producers.
3. **Storage cap is no longer silent.** CoC counts `cocStorageCount` storages
   per resource. Storage organs map as: Lungs → oxygen; Liver → nutrients, oxygen
   and water (one slot in each); Stomach, Intestine, Muscle → nutrients. The cap
   is applied per resource (unchanged). New: `getPlacementInfo` reports the full
   slots and the Brain level that opens the next one; a *pure* storage organ at
   the cap is blocked (`STORAGE_CAP`, "Storage limit reached — upgrade the Brain
   to level N for another"). Every storage organ in today's roster is also a
   producer, and blocking those would cut producers below CoC's collector count
   (e.g. at Brain 2 every nutrient producer is also a nutrient storage), so for
   them the build menu shows a warning instead of blocking. A placed storage
   organ that is not counted says so in its panel, with the Brain level at which
   it will count.

**Ours vs CoC's:** counts per Brain level, costs, rates and storage numbers are
CoC's (cocTables.ts untouched). Ours: which organ produces which resource, the
3rd marrow site, Liver occupying a slot in both resources, warn-not-block for
producer-storage organs, the 750/750 starting stock, raids as the fallback.

**Verified:** tsc clean; `npm test` 207/207 (new sections: one resource per
collector, availability = cap for both resources at Brain 1–12, Brain makes 0
live and offline, fresh-base bootstrap, storage slots per resource / warning /
block / panel note); vite build clean.

**Still open:** the pure-storage block is tested by turning Muscle into a pure
storage organ inside the test, since no such organ exists; offline progress uses
a 0.35 supply floor where the live tick uses 0.25 with no Heart; the Brain still
has a hormone chance (CoC's Town Hall makes no gems either).

**Commit:** (this turn)

---

## 2026-11-12 — Review steps 1–7: one coherent CoC-shaped economy

**Route chosen (why):** the goals are CoC's proven pacing, no death loop, and
progress for a free player. So every income source must run on CoC's hours
timescale, every sink must be on CoC's tables, and our own mechanics (waste,
vessels) must add a return rhythm without being able to block progress.

1. **Tapping = collecting only.** A tap now just collects what the organ has
   produced (as in CoC). Tap income was ~240× production and made the tables moot.
2. **Waste is a slow stock.** Waste accrues with units actually produced and is
   held by kidneys / bladder / colon (now STORAGE-archetype upgrades; capacity in
   hours of a same-level producer's output, ×0.3 if not veined) plus a small body
   buffer. Up to 100% full: no penalty. 100→150%: production falls linearly to a
   10% floor. Flushing is free and instant, empties it, and earns a star. A veined
   liver slows accrual. Nothing is ever destroyed. Measured hours of play until
   full: early base 5h; mid base with a veined kidney 5h (unveined 1.75h); full
   excretory build 12.5h (neglected 2.75h).
3. **Placement on the CoC tables.** New organs cost CoC's first-build price in the
   cross resource, take the first-build time, and occupy a builder; producers are
   capped per resource by `cocCollectorCount`. Producers make nothing while
   building or upgrading.
4. **Tests.** `npm test` runs `tests/invariants.ts` — 114 checks (tables,
   placement, no free resources, waste, offline, circulation, raids/stars/treasury,
   faucet/boost, no cost above achievable storage).
5. **Hormone shop.** Removed the unlimited free "+5 hormones" button and the
   1-hormone boosts. Added CoC's collector boost verbatim (level ≥5, 4–10 gems,
   ×2 for 24h) and kept the builder purchase.
6. **Raid button limiter.** 3-minute cooldown (a battle's length) so the override
   button pays at a raid-like cadence.
7. **Legacy renderer parity.** Deposits and vessel selection now work there too.

**Also:** offline progress no longer caps at 8h and replays the absence in slices
(waste throttle, boosts, upgrade completions); an artery and a vein may now join
the same pair of organs (the duplicate check blocked veins); a lone Brain needs no
heart; header buttons moved clear of the HUD. Starting stock 750/750 is ours.

**Verified:** tsc clean, 114/114 tests, build clean, browser smoke test in both
renderers (raid cooldown counts down, deposits clear).

**Still open:** oxygen has 3 possible producers vs up to 7 for nutrients;
storage-count cap is silent in the UI; Brain still produces nutrients (CoC's Town
Hall does not); parked combat/LMS code ships; client-side clock; no organ art.

**Commit:** (this turn)

---

## 2026-11-12 — Full review; fix raid star grant

**Review (no repo tests exist, so each claim below was re-measured):**
- tsc + build clean; 27 commits; CoC tables still match the audited values.
- **Bug fixed:** the raid's Star Bonus grant had landed in `collectTreasury`
  instead of `simulateRaidIncome` (a pattern-replace hit the wrong function), so
  raids gave no stars and collecting the Treasury gave one. Moved; verified
  5 raids now complete a bonus and collecting no longer changes stars.
- **Open — tap income dwarfs the economy:** tapping a stomach once a second
  yields ~2,400 nutrients in 10 min vs ~10 from its CoC-rate production.
- **Open — waste is binary, not a loop:** a plumbed base pins BUN at 5 forever
  (flushing never needed); an unveined 10-organ base maxes BUN in ~21 s. Waste
  runs on a seconds timescale while the economy runs on hours.
- **Open — organ placement is not on the CoC tables:** build cost, instant build,
  no builder, and counts/unlock levels are still the pre-CoC values
  (`cocCollectorCount`/`cocDefenseCount` are unused).
- **Open — smaller:** hormone-shop boosts cost 1 hormone; raids have no limiter;
  legacy DOM renderer shows neither obstacles nor vessel selection; storage-count
  cap is silent in the UI; collector boost unbuilt; no automated tests; parked
  combat/LMS code and unused deps still ship; client-side clock.

**Commit:** (this turn)

---

## 2026-10-09 — Vessel economy: length-priced laying + vessel upgrades

**Why:** Last turn's length-based efficiency was half-inert. `vesselEfficiency`
took a `level` and `VESSEL_LEVEL_RELIEF` reduced the distance penalty, but
**nothing in the game could upgrade a vessel** — every vessel was level 1 forever,
so that whole branch was dead code. And the lay cost was a flat 25N/20O
regardless of length, so a long run was inefficient *and* cheap: a strictly worse
option rather than a trade-off.

(Correcting myself: I'd told the user vessels "cost nothing to lay." They did
cost — a flat fee. The flatness was the actual problem.)

**Changed (`simulationEngine.ts`):**
- `connectVesselCost(length)` — laying now scales with length
  (25N/20O base + 15N/12O per 100px). 100px ≈ 40N; 900px ≈ 160N.
- `vesselUpgradeCost(length, level)` — scales with BOTH length and level
  (×1.8 per level). A 600px trunk runs 190N → 1,108N across its four upgrades;
  a 130px hop is 73N.
- `upgradeVessel()` + `MAX_VESSEL_LEVEL = 5`. **Instant and builder-free, modelled
  on CoC Walls** — the one CoC building that costs resources but takes no builder
  and no time — so pipework never competes with organ upgrades for builder slots.
- Removed the stale `bloodFlowEfficiency = 1.0` poke in `connectVesselRoad`;
  `computeCirculation()` derives it every tick, so the hand-set value was just
  being overwritten.

**UI:** vessels weren't even clickable in the Pixi renderer (`_vessel` was only
used for flow-dot animation). They're now tappable with a fat invisible hit line,
draw visibly thicker at higher levels, highlight when selected, and open a new
`VesselDock` showing type, length, current throughput, the widen cost and the
after-upgrade preview, plus cut/close.

**Verified:** lay cost rises with length; upgrade cost rises with both length and
level; widening a 600px trunk lifts supply 0.450 → 0.671 across L1→L5; max level
refuses further upgrades. tsc + build clean.

**Environment note:** `node_modules` had been wiped since the last turn (react and
`@types/react` both missing). Reinstalled; `@types/react` is in `package.json`, so
the typecheck safety net persists — and it immediately caught the two missing
props on the Pixi component while wiring this up.

**Commit:** (this turn)

---

## 2026-09-03 — Vessel efficiency by LENGTH, not hop count

**Why:** Decay was per-hop, so a 100px artery cost the same as an 800px one and
physical layout didn't matter. Longer vessels should be less efficient.

**Changed:** `vesselEfficiency(length, level)` replaces the per-hop falloff.
A run under `VESSEL_FREE_LENGTH` (130px) is effectively lossless; beyond that
efficiency falls `VESSEL_LOSS_PER_100PX` (0.14) per 100px, floored at
`VESSEL_MIN_EFFICIENCY` (0.45). Vessel level relieves the distance penalty
(`VESSEL_LEVEL_RELIEF`), so a thicker vessel carries further. Arterial BFS now
measures real distance between organ positions.

| length | efficiency |
|---|---|
| ≤130px | 1.000 |
| 250px | 0.832 |
| 500px | 0.482 |
| 800px+ | 0.450 (floor) |

**"Connected always improves" holds:** one vessel floors at 0.45, above the 0.35
unconnected diffusion floor, and the tick takes `max(floor, supply)` — so
connecting is never worse than not connecting.

**Two emergent properties, both verified and both good:**
- **Chaining beats long spokes.** 250px + 250px relayed through a midpoint organ
  gives 0.692, where one direct 500px run gives 0.482. Players are rewarded for
  building outward in stages rather than running long lines from the heart.
- **Repositioning is live.** Supply is recomputed from organ x/y every tick, so
  dragging an organ closer to the heart immediately improves it (0.450 → 1.000
  when moved from 600px to 120px).

**Commit:** (this turn)

---

## 2026-09-03 — Variations: real circulatory network + plumbing-driven waste

**Why:** With the CoC baseline matched, start layering AnatoClash's own mechanics.
Vessels and the kidney/waste system are one system — veins are what carry waste
to the kidneys.

**The bug this exposed:** `placeNewOrgan` **auto-connected every new organ to the
heart with an artery**. Every organ was therefore permanently one hop from the
heart, so the whole vessel system was decoration — there was never a plumbing
decision to make. Removed; arterial routing is now the player's call.

**Changed (`simulationEngine.ts`):** new `computeCirculation()` walks the vessel
graph once per tick. Each vessel type now does a distinct job:
- **ARTERY** — breadth-first supply spread from the heart, decaying ×0.9 per hop
  (a higher-level vessel loses less), so sprawl costs throughput. Drives
  `bloodFlowEfficiency` and therefore production.
- **VEIN** — waste return path. Filtration and excretory waste-tolerance are
  multiplied by 0.3 unless the organ shares a vein component with a waste
  producer. **A kidney with no vein has nothing to filter.**
- **LYMPHATIC** — immune tissue on a lymph line adds secondary waste tolerance.

Unplumbed organs fall to `ARTERY_UNSUPPLIED_FLOOR` (0.35, diffusion) and keep
working — the no-death-loop law holds; this is a throughput choice, never a dead
building.

**Renderer:** vessels were all drawn arterial red regardless of type. Now
colour-coded — arteries red, veins blue, lymphatics green — since the types now
behave differently.

**Verified:** supply decays correctly across hops (1.0 → 0.90 → 0.81), unplumbed
organs sit at 0.35; a veined kidney holds BUN at 20 where an unveined one lets it
run to 76; lymphatic lines measurably raise waste tolerance. tsc + build clean.

**Commit:** (this turn)

---

## 2026-09-03 — Raiding: treat the button as the mechanism, not a stub

**Why:** Raiding was settled earlier — a button that generates the expected raid
income, no combat build. I kept re-raising it as an open "fork" and the code
labelled it "TESTING ONLY / must be removed before shipping", contradicting that
decision.

**Changed:** relabelled throughout — `simulateRaidIncome()` is documented as the
raiding economy (a raid resolved as a single action that pays what a raid is
worth), the log line drops its `[TEST]` prefix, and the button reads **⚔️ Raid**
rather than "+1 Raid (test)". Behaviour is unchanged: still CoC's real loot rules
(TH-scaled share + League Bonus, clamped by storage), and it still grants a Star
Bonus star.

**Note for later:** a full combat module can replace this without the economy
moving, since the payout is what the balance is anchored to. Not a gap to close.

**Commit:** (this turn)

---

## 2026-09-03 — Daily return loop (Star Bonus + Treasury)

**Why:** Last major retention piece. CoC's Star Bonus is the daily-return habit:
a bounded objective paying into a raid-protected Treasury.

**Changed:**
- `cocTables.ts`: Star Bonus constants (5 stars, 24h reset, max 2 stack, 3%
  Treasury steal rate) + two clearly-labelled DERIVED values.
- `simulationEngine.ts`: `starBonusReward()`, `treasuryCapacity()`,
  `refreshStarBonusAvailability()` (tick + offline), `grantStar()`,
  `collectTreasury()`; Treasury state on GameState.
- Stars are granted by real actions: clearing a deposit, completing an upgrade,
  flushing waste, winning a (test) raid.
- New `DailyBonusModal` (star track, next-bonus countdown, Treasury with collect)
  + a header button showing stars X/5 and a badge when the Treasury has loot.

**CoC mechanics replicated verbatim and verified:**
- 5 stars completes a bonus → loot banked in the Treasury.
- Bonus resets 24h after the fifth star; at most **2** stack (verified it caps).
- **Stars scored while no bonus is available are wasted** (verified).
- Excess stars carry over only while a second bonus remains available.
- Treasury is raid-protected (verified a raid leaves it untouched).
- Collecting moves everything at once; **excess stays banked when storage is
  full** (verified).

**Honest labelling — what is NOT verbatim:** CoC scales the Star Bonus payout by
Town Hall *and League*, and that table is not published on any wiki page reachable
from here (the Star Bonus page's Statistics section is empty; `League` 404s). So
the payout is anchored to a share of storage cap — proportionate to the economy
rather than an invented constant — and both it and the Treasury capacity are
marked in code as ours, not CoC's.

**Trigger divergence, stated plainly:** CoC earns stars by attacking. Combat is
parked, so stars come from the daily actions this game has. The reward rules
around the trigger are CoC's; only what earns a star differs.

**Commit:** (this turn)

---

## 2026-09-03 — Gem faucet: obstacles, Gem Box, achievements

**Why:** The only hormone income was the 5/day Gem Mine, so a 260-hormone daily
skip or a 500-hormone builder was unfundable. Built CoC's three real faucets.

**Changed:**
- `cocTables.ts`: obstacle spawn rules (1 per 8h, max 45, Gem Box every 1-2 weeks,
  clear costs), `cocObstacleGems()` for the fixed cycle, and `COC_ACHIEVEMENTS`
  with CoC's real names/thresholds/gem values.
- `types.ts`: `Obstacle` (TOXIN_DEPOSIT | GEM_BOX).
- `simulationEngine.ts`: `spawnObstaclesForElapsed()` (wired into BOTH the tick and
  offline progression, so deposits accumulate while away), `clearObstacle()`,
  `getAchievementProgress()`, `claimAchievement()`,
  `totalClaimableAchievementGems()`; per-resource harvest counters for the
  Gold Grab / Elixir Escapade metrics.
- Pixi renderer: a new obstacle layer under the organs — tappable deposits and a
  faceted Hormone Crystal, dimmed when unaffordable.
- New `AchievementsModal` + a header button with a claimable-count badge.

**Verified:** clearing pays out CoC's fixed cycle exactly (`[6,0,4,5,1,3,2,0,0,5]`
matched to the integer), Gem Box pays 25. Simulated week for a diligent free
player: 22 deposits + Gem Box = **71 hormones**, plus ~35 from the Gem Mine =
**~106/week** — against CoC's 50-100/week free-player benchmark.

**Honest scope note:** only 6 of CoC's 58 achievements are earnable (192 gems vs
CoC's 24,372 total), because the rest are combat, clan-war and Builder-Base
rewards with no analogue while combat is parked. The faucet therefore rests on
obstacles + Gem Box + Gem Mine, which is exactly where CoC's sustained (non
front-loaded) free income comes from anyway.

**Tooling fix — important:** discovered `@types/react` was NOT installed, so JSX
props were typed `any` and `tsc --noEmit` had **never** been checking component
props this whole session (engine `.ts` code was genuinely checked; `.tsx` prop
wiring was not). Installed `@types/react`/`@types/react-dom` and confirmed the
check now catches a deliberately removed required prop. Every "tsc clean" claim I
made about UI changes before this was weaker than I implied.

**Commit:** (this turn)

---

## 2026-09-03 — Full audit of every value in cocTables.ts

**Why:** After the Cannon substitution was caught, no number in the file could be
trusted without an independent fetch. Audited all of them.

**Method:** re-fetched every source page via the Fandom MediaWiki API and diffed
each array in `cocTables.ts` against a fresh parse — no reliance on prior agent
reports.

**Result — 14/14 building arrays PASS** (collector cost/seconds/perHour/capacity,
storage cost/seconds/capacity, defense cost/seconds, town hall cost/seconds, and
all three TH-required gating arrays). Gold Mine == Elixir Collector and Gold
Storage == Elixir Storage confirmed identical, as assumed.

**Gem constants verified:** obstacle cycle exact; Gem Box 25; Gem Mine **5.04/day**
(exact); builder costs 250/500/1000/2000 — the wiki's "3,500 total" is the sum of
the *purchased* 3rd/4th/5th, which reconciles.

**One real error found and fixed:** the Brain's own storage used
`cocStorageCapacity(hqLevel)` — I had assumed the HQ holds as much as a Gold
Storage. CoC publishes a SEPARATE "Storage Capacity of the Town Hall" table, and
the values differ hugely (TH6 = **300,000**, not 45,000 — 6.7x too low). Added
`COC_TOWN_HALL_STORAGE` + `cocTownHallStorage()` and wired the engine to it; also
corrected the starting caps from 1500 to the real TH1 value of 1,000.

**Two documentation fixes:** the obstacle cycle is specifically the SPAWNED-obstacle
cycle (CoC runs a separate one for initial obstacles, now noted); and
`COC_BOOST_MULTIPLIER` / `COC_BOOST_DURATION_SECONDS` / `COC_OBSTACLE_GEM_CYCLE` /
`COC_GEM_BOX_VALUE` are declared but **not referenced anywhere yet** — they are
staged data, not live behaviour.

**Re-verified:** 0 walls across all 12 Brain levels (2-6 raids each). tsc + build clean.

**Commit:** (this turn)

---

## 2026-09-03 — Match CoC's building counts + level gating (walls closed)

**Why:** Two walls remained (Brain L5→6, L6→7) because our storage provisioning
didn't match CoC's. Pulled CoC's real buildings-per-Town-Hall data.

**The root cause, from the wiki:** building level races AHEAD of Town Hall level —
a **level-9 Gold Storage (450,000) is legal at TH5**. Our rule capped organ level at
`brainLevel + 1`, throttling storage roughly tenfold. That single wrong gate caused
every wall.

**Changed:**
- Pulled full CoC tables via the Fandom MediaWiki API (`action=parse&prop=wikitext`,
  which works where the HTML returns 402) and regenerated `cocTables.ts` from the
  raw wikitext — Gold Mine, Gold Storage and Town Hall now run to **L12** (were
  truncated at L9, which itself caused three further walls).
- Added `COC_TH_REQUIRED` (level → Town Hall required, verbatim) plus
  `cocStorageCount` / `cocCollectorCount` from CoC's `NumberAvailable` template:
  storages 1@TH1, 2@TH3, 3@TH8, 4@TH9; collectors 1–6 @TH1–6, 7@TH9.
- New `requiredBrainLevelFor()` is the single source of truth for the gate,
  replacing THREE divergent ad-hoc rules (`brainLvl+1` in the engine,
  `ceil(nextLevel/2)` in the dock, `brainLevel+1` in the inspector).
- Storage organs are now capped at CoC's storages-per-TH count (top-N by capacity,
  per resource track) — without this our capacity ran 4–5× CoC's.
- Organ `maxLevel` 8 → 12 to match the table range.

**Verified:** collector organs equal CoC's Gold Mine cost/time L1–12; Brain equals
the Town Hall table L1–12; gating, counts and the gem curve all exact. **0 walls** —
every Town Hall step reachable (2–4 raids each), with our storage capacity at
ratio 1.00 to CoC's at most levels. tsc + vite build clean.

**Correction (same day):** the "Cannon didn't parse" note above concealed a real
substitution — `COC_TH_REQUIRED.DEFENSE` had been filled with the **Gold Mine's**
gating array, not Cannon's, and described as "tracks the collector closely enough".
Now parsed properly (Cannon's table uses inline `||` separators, hence the earlier
empty result) and replaced with verified values: cost/time to L12 and gating
`[1,1,2,3,4,5,6,7,8,8,9,10]`. Cannon is far stricter than the collector — a level-9
Cannon needs **TH8**, not TH5 — so defensive organs had been upgradeable ~3 HQ
levels earlier than CoC allows. The cost/time figures from the earlier research pass
turned out to be correct, but had never been independently verified. Added
`cocDefenseCount` (2@TH1, 3@TH5, 5@TH7, 6@TH10, 7@TH11). Re-checked: still 0 walls.

**Commit:** (this turn)

---

## 2026-09-03 — Raid-income test override (no combat module)

**Why:** CoC's Town Hall costs assume raiding is the main income; collectors are a
trickle. Combat is parked, so pacing couldn't be tested. Rather than build combat,
add an override button that grants raid income directly — same economic
consequence for testing, none of the combat work.

**Changed:**
- `simulationEngine.ts`: new `simulateRaidIncome()` — clearly marked TESTING ONLY.
  Payout follows CoC's real loot rules rather than an arbitrary number: storage
  loot is the TH-scaled share (20% up to TH6, −2 pts/level after, floored at 10%)
  against the player's own cap as the same-level-opponent proxy, plus a League
  Bonus (2% of HQ storage) so every raid pays something. Clamped by storage cap.
- `App.tsx`: amber "⚔️ +1 Raid (test)" button next to the renderer toggle. One
  press = one raid. Must be removed when real raiding lands.
- **Brain now costs nutrients ONLY** (was a 50/50 nutrient+oxygen split I invented).
  CoC's Town Hall is paid in Gold alone, so this is strictly more faithful — and
  the split was walling on oxygen, which has only 2 storage organs behind it vs 4
  for nutrients.

**Measured (full base at each level):** Brain L2→3 = 1 raid, L3→4 = 2, L4→5 = 4,
L7→8 = 6 raids. Progression is now reachable and CoC-shaped.

**Two walls remain, and they are precise:** Brain L5→6 needs 500,000 vs a max cap
of 430,000; L6→7 needs 1,000,000 vs 945,000. Both are ~85–95% — just over. Cause:
our storage-organ counts and unlock levels don't match CoC's storage-buildings-per-
Town-Hall table. Left as-is pending a decision (matching CoC's storage counts vs a
deliberate divergence).

**Commit:** (this turn)

---

## 2026-09-03 — Replicate CoC economics VERBATIM (absolute values, not ratios)

**Why:** Prior passes matched CoC's *ratios* but anchored them to our own invented
base values (storage base 800, a hand-pinned brain curve, "pragmatic" absolute
times). Directive: replicate CoC exactly first — even if wrong for us — then
adjust from a known-good baseline.

**Changed:**
- **New `src/data/cocTables.ts`** — CoC's published per-level tables copied
  verbatim (2026 balance): Gold Mine/Elixir Collector (cost, time, output/hr,
  on-tile capacity), Gold/Elixir Storage (capacity, cost, time), Cannon, Town
  Hall, the 20-value obstacle gem cycle, Gem Box value, Gem Mine rate, builder
  gem costs, boost params. Single source of truth for the whole economy.
- **`organData.ts`**: added `ORGAN_ARCHETYPE` (each organ mapped to COLLECTOR /
  DEFENSE / TOWN_HALL) and `STORAGE_ORGANS`. **Deleted** the hand-tuned
  `BRAIN_UPGRADE_CURVE` and `STORAGE_PER_BRAIN_LEVEL`. Builder costs now come
  from CoC's list.
- **`simulationEngine.ts`**: upgrade cost/time read straight from the archetype's
  CoC table; production uses CoC's collector output/hr; collector bubble capacity
  and all storage capacities use CoC's tables (tick *and* offline paths).
- **Hormone faucet fixed** — it was minting ~706/hr, which voided the entire timer
  economy (every timer skippable, all builders in ~5h). Endocrine glands are now
  the Gem Mine at CoC's rate: measured **3/day** (CoC ≈5/day).

**Verified:** our values equal CoC's published tables exactly for collector organs
(cost + time), defensive organs (Cannon), and the Brain (Town Hall sum + time);
gem skip still exact. Wall check against best-case storage: **0 walls** — and
Brain L5→6 lands exactly at the cap (250,000 = 250,000), reproducing CoC's own
storage-binding design. tsc clean.

**Known consequence (for the adjustment phase):** CoC's Town Hall costs assume
**raiding is the main income** at higher levels; collectors are a trickle. With
combat parked, collectors are our only income, so Brain L5→6 (500,000) is ~71h of
production even with 7 collector organs. Faithful to CoC, but it needs either
combat income or a deliberate divergence.

**Commit:** (this turn)

---

## 2026-09-03 — Exact CoC ratios (real per-level tables, not approximations)

**Why:** The prior pass used invented exponents (×1.45/×1.85). User wants the
comparable ratios to match CoC exactly, since those are proven. Pulled CoC's real
per-level cost/time/production/capacity tables (Elixir Collector, Town Hall,
Storage, Cannon) + the documented gem formula, and encoded the measured values.

**Changed:**
- `simulationEngine.ts`: replaced the growth exponents with CoC's exact **cumulative
  multiplier tables** from the Elixir Collector (the pure economy building):
  cost ×[1, 2.33, 4.67, 10, 23.3, 46.7, 93.3], time ×[1, 4, 8, 20, 60, 120, 240]
  (L1→2 … L7→8), production ×[1,2,3,4,5,6.5,8,9.5] by level. Helpers
  `econCostMult/econTimeMult/productionLevelMultiplier` (extrapolate ×2 past the
  table). Both tick + offline production now use the CoC output curve.
- `hormoneCostToFinish`: replaced the power-curve approximation with CoC's **exact
  documented piecewise-linear gem formula** — knots at 1min→1, 1h→20, 1day→260,
  1wk→1000, ceil'd (verified to the integer at 10m→4, 6h→73, 3d→507).
- `organData.ts`: `STORAGE_PER_BRAIN_LEVEL` ×2.2 → **×2.0** (CoC storage curve);
  storage organs now scale ×2/level too (was linear); brain curve re-pinned to
  ×2.0/level cost at 70%/60% of cap (Town-Hall-shaped time, tops ~1 day).
- Storage bases 600/500 → **800/800** and brain re-pin chosen so the priciest
  organ's top upgrade stays under the brain-ONLY cap — no unreachable walls.

**Verified:** headless 18/18 — cost & time cumulative multipliers equal CoC's
Elixir-Collector numbers exactly; production per level equals CoC's output curve;
storage ×2.0/level; gem skip hits every CoC knot to the integer; every organ
upgrade fits under the brain-only storage cap (no wall); brain cost ×2.0/level,
under cap, >50% of cap (storage binds). Smoke-sim + tsc + vite build clean.

**Commit:** (this turn)

---

## 2026-09-03 — Number-tuning pass to match CoC curve ratios

**Why:** Make the upgrade economy hit CoC's actual ratios so time — not resources
— becomes the late-game binding constraint (the monetization gradient), and price
the instant-finish on time like CoC's gems.

**Changed (`simulationEngine.ts`):**
- Non-HQ upgrade curve: named constants `COST_GROWTH_PER_LEVEL = 1.45` (unchanged,
  CoC-faithful) and `TIME_GROWTH_PER_LEVEL = 1.85` (was 1.55). Time now grows much
  faster than cost — across 7 levels cost ×13.4 vs time ×74, a ~5.5× divergence,
  so you bank the cost in minutes but still wait. Brain/HQ table (×2.2/×2.5) kept.
- New `hormoneCostToFinish(remainingSec)` — the instant-finish price now scales
  with REMAINING TIME only (CoC gem curve: ~1 hormone/min, ~20/hr, ~200/day),
  replacing the flat 1-hormone charge in `instantCompleteUpgradeWithHormone`.
- UI: dock + inspector instant-finish buttons show the live hormone price and
  disable when unaffordable (`OrganContextDock.tsx`, `OrganInspectorModal.tsx`).

**Kept as-is (already CoC-faithful):** production ~linear per level; brain storage
×2.2/level (≈"doubles per level"); the brain curve's cost staying under its storage
cap (no unreachable walls); storage as the binding constraint (top HQ upgrade uses
>50% of cap).

**Verified:** headless 13/13 — cost ratio ≈1.45, time ratio ≈1.85; time diverges
>3× from cost over the tree; every non-brain organ charges one resource with
strictly rising time; brain cost stays under cap at every step; top HQ upgrade
uses >50% of storage cap; skip price hits ~1/20/~200 at min/hr/day, is monotonic,
floors at 1, and costs less per hour for longer timers; absolute support-organ
times land in the 5–60 min range. tsc + vite build clean.

**Commit:** (this turn)

---

## 2026-09-03 — Waste throttle tied to excretory capacity, floored at 10%

**Why:** Make the waste penalty derive from the kidneys' + bladder's capacity (not
a fixed BUN number), taper gradually, and floor at 10% so production never fully
stops — preserving "always some progress" and the no-death-loop law.

**Changed (`simulationEngine.ts`):**
- Waste tolerance is now the excretory system's "storage capacity":
  `WASTE_BASE_CAPACITY 40 + 18·(kidney level) + 12·(bladder level)`. Leveling
  kidneys/bladder raises how much BUN the body shrugs off.
- Production multiplier `toxicityFactor` tapers linearly once BUN exceeds that
  capacity, over a `WASTE_THROTTLE_BAND` of 40 BUN, down to `WASTE_MIN_FACTOR`
  (0.10) — 10% floor, never zero. Removed the old fixed THROTTLE_BUN/HALT_BUN.
- Sick status (TOXIC_NECROSIS, reversible, no HP loss) now flags at heavy throttle
  (≥50% reduction); the "flush to restore" telemetry note fires once when output
  bottoms at the 10% floor; `wasteStallActive` tracks the floor state.
- Updated offline-ceiling and type comments; inspector banner reworded to
  "throttled (down to 10%) … flush or build/level excretory organs."

**Verified:** headless 12/12 — output falls gradually as BUN passes capacity;
floors at ~10% and stays strictly positive; adding kidneys+bladder raises output
at the same BUN; no HP loss / no destruction; sick state is reversible and clears
when BUN drops. tsc + vite build clean.

**Commit:** (this turn)

---

## 2026-09-03 — 1:1 economy mapping (cross-resource costs + storage roles)

**Why:** Implement CoC's exact economy so a balanced build is forced on two axes.
Decided mapping: Nutrients=Gold, Oxygen=Elixir, Hormones=Gems (Dark-Elixir premium
tier deferred; Water stays a hydration side-stat, not a spend currency).

**Changed:**
- `simulationEngine.ts`:
  - Added `producedResource()` and `upgradeCostResource()` helpers.
  - **Cross-resource coupling** in `getUpgradeCost`: nutrient producers now cost
    **oxygen only**, oxygen producers cost **nutrients only**, non-producers
    (defense/filtration/endocrine) cost **nutrients** (Gold sink); Brain/HQ keeps
    its dual-resource curve. Full cost goes to one resource (was split across both).
  - **Storage roles:** Liver (nutrient+oxygen), Muscle (nutrient), Stomach &
    Intestine (nutrient), Lungs (oxygen) now scale storage with level; **Skeleton
    dropped as a store** — it is defensive only now.
- `OrganContextDock.tsx` & `OrganInspectorModal.tsx`: both had their OWN divergent
  cost formulas — replaced with `getUpgradeCost` (single source of truth) and now
  hide the zero-cost side (cross-resource shows only the resource actually charged).

**Design note:** waste (BUN) is the "negative resource" and the second balance-forcer
— production raises it, filtration lowers it, high waste stalls production (no death
loop). So balance is forced by both cross-resource cost AND production↔filtration.

**Verified:** headless 27/27 — correct cost side per organ; brain costs both; time
outgrows cost per level; storage organs add caps and skeleton adds none but keeps
armor; an oxygen-starved base can't level nutrient producers until it builds oxygen
capacity. `tsc --noEmit` clean; `vite build` clean.

**Commit:** (this turn)

---

## 2026-09-03 — CoC mechanics deep-research reference

**Why:** Ground AnatoClash's economy in exactly how Clash of Clans works —
per-building behavior, refresh/production rates, storage caps, the upgrade-time
economy, gem faucet/sinks, and anti-death-loop systems.

**Changed:** added `docs/coc-mechanics-reference.md` — a dense reference compiled
from four parallel research passes over the CoC Fandom wiki + aggregators
(House of Clashers, coclayout, spokland, Pixel Crux) and Supercell release notes.
Covers: resource economy (collector rates, storage caps, boost, loot %), Town Hall
gating, builder scarcity, the time-vs-cost monetization gradient (+ time→gem skip
curve), gem faucet/sinks, retention systems (Star Bonus, Gold Pass, Clan Games,
magic items), anti-death-loop systems (shields, loot caps/penalty, League bonus,
matchmaking), and a condensed building/defense/hero catalog. Ends with a table
mapping each CoC mechanic to its AnatoClash equivalent + the immediate build gaps
(hormone faucet, daily streak/quests, instant-finish price alignment).

**Verified:** research cross-checked across multiple aggregators (Fandom returned
HTTP 402 to direct fetches); reference only — no code change.

**Commit:** (this turn)

---

## 2026-09-03 — Remove the death loop (waste stalls, never destroys)

**Why:** Enforce the CoC "no death loop" law — advancing gets harder but never
impossible, and a free player always has a path back to progress.

**Changed:**
- `simulationEngine.ts`: added `toxicityFactor` (0..1) from incoming BUN —
  full output below `THROTTLE_BUN` (55), linear taper to a full stall at
  `HALT_BUN` (85). Replaced the necrosis HP-damage/`DAMAGED_DESTROYED` block
  with a reversible `TOXIC_NECROSIS` "stalled/sick" flag that auto-recovers on
  flush. No HP loss, no destruction, `totalNecrosisEvents` stays 0. One
  "flush to restart — nothing lost" telemetry note per stall episode via new
  `vitals.wasteStallActive`.
- `types.ts`: added `PlayerVitals.wasteStallActive`; refreshed BUN comment.
- `OrganContextDock.tsx`: stalled organ no longer counts as "destroyed" (no
  bogus REPAIR prompt).
- `OrganInspectorModal.tsx`: amber "production stalled — flush to restart,
  nothing damaged" banner; destroyed banner reworded (waste can't destroy now).

**Verified:** headless 14/14 — high waste halts production but loses no HP and
destroys nothing; flushing restores production and organ status; 8h offline
never stalls/destroys and still produces; throttle zone gives reduced-but-
positive output. `tsc --noEmit` clean; `vite build` clean.

**Commit:** `222fce0`

---

## Earlier (from git history, condensed)

- `ba79bc9` — Vessel-connect parity in the Pixi/WebGL renderer (connect mode,
  preview line, banner) verified in-browser.
- `049c039` — Offline progression + builder gem sink + HUD clarity; 12/12
  headless checks.
- `3e163bb` — Hi-DPI Pixi canvas + generated-sprite loader
  (`public/organs/<key>.png` + `SPRITE_KEYS`).
- `ad1474a` — Organ art style test (heart, brain, lungs) as vector source.
- `7cb379a` — Real README with local run instructions.
- `5cbe6f4` — PixiJS/WebGL organ canvas behind a renderer toggle.
- `5d094af` — Made the upgrade economy real; closed free-progression exploits
  (brain cost curve, builder cap, tap cooldown, flush guards, hydration
  reserve); 8/8 headless checks.
