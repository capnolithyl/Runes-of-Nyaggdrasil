# Runes of Nyaggdrasil (RoNya)
**Norse-inspired tactical tabletop strategy with anime catgirl Shamans and summoned mythological creatures.**

> **Game design document v0.5 · December 13, 2026; migration decisions confirmed December 14, 2026.** Current design target, superseding conflicting v0.3/v0.4 rules and exploratory notes. Approved baseline is not a claim of implementation in Unity Spark or final competitive balance. Seven Shaman kits are provisionally selected; Wisp movement 2 is approved. Spark synchronization comes next.

## Documentation
- [Creature roster](docs/CREATURES.md): exact costs, original arrows, moves, archetypes and native abilities.
- [Creature abilities](docs/CREATURE_ABILITIES.md): interactions and timing.
- [Shamans and RP](docs/SHAMANS.md): seven kits, spells, locks and confirmed baseline caps.
- [Balancing](docs/BALANCING.md): frozen Python test ensemble, benchmarks and evidence limits.
- [Design backlog](docs/DESIGN_BACKLOG.md): experimental and shelved concepts.
- [Unity technical plan](docs/UNITY_TECH_STACK.md): historical engineering reference; this GDD overrides gameplay conflicts.
- [Trello](https://trello.com/c/QVq96Htd) and [Balance Atlas](https://capnolithyl.github.io/Runes-of-Nyaggdrasil/).
- Historical [v0.3](https://github.com/capnolithyl/Runes-of-Nyaggdrasil/blob/0df8a4ae437203158320ce63cfd19468b7e07cc6/README.md) and [v0.4](https://github.com/capnolithyl/Runes-of-Nyaggdrasil/blob/d5f589e6c646007a324774bc007c7f799dd914bb/README.md) remain available. They are not current rules.

## 1. Vision and principles
Every arrow is simultaneously a health segment, movement direction, attack direction and territory-capture permission. The game emphasizes facing, positioning, visible degradation and tactical choices. Minimize player-facing numbers: no universal HP/attack/defense triangle, one shared summoning/capacity cost, no automatic arrow recovery. Preserve interesting asymmetric identities; perfect 50% individual matchups are not the goal. Limited seeded randomness for Berserkers and intentionally volatile Trickster; no hidden hit rolls. A rare expensive unit is fine if it has a meaningful situational role. Design influences: Tetra Master, PSO Episode III, Advance Wars by Web, Magic and D&D.

Norse-inspired mythic fantasy, not historical Viking realism. Carved wood/stone, glowing runes, forests, frost, auroras and recognizable tabletop miniatures. Shamans are anime catgirls, off-board and untargetable. Prioritize readability, contextual controls and battlefield-first presentation.

## 2. Conquest
7×7 cardinal grid, 49 tiles. Each player owns four rotationally symmetric back-row tiles; 41 neutral, no initial creatures. Reference coordinates (0-indexed row, column): bottom row 6 columns 1–4, top row 0 columns 2–5. Choose first player at match start independently of board color; keep the same round opener throughout. No initiative compensation.

Each global round refreshes both players to 10 AP, clears their pass/casting flags and readies living creatures, restores their movement allowances and resets Ambush availability. AP never carries over; territory does not generate AP. Each player's deployed army capacity is 10, summoning cost equals capacity cost. After one creature activation, recruitment or dismissal, priority passes to opponent unless opponent already passed. A player with genuinely no legal action left is automatically passed. Passing is irrevocable for remainder of round; passed player cannot voluntarily act, but automatic defense/reactions still resolve. Remaining player may continue until passing. Round ends when both pass; no cumulative VP.

At each complete round end, check ownership: at least 25 tiles starts/increments that player's majority streak; below 25 resets it. Two consecutive qualifying complete rounds wins. No early victory for transient majority midround. Elimination checked after fully resolved committed actions: no living creatures AND no empty owned summoning tile. Losing all deployed units alone is not defeat, and owning no tiles while units survive is not defeat. Simultaneous elimination draws. No production round limit, three-idle-round stalemate or start-of-round deadlock tie-break in Conquest. Developer-only safety limits report unresolved matches rather than award artificial wins.

### AP and actions
| Action | AP |
|---|---:|
| Summon | Creature's cost |
| Move one step (including Jump or Hrím slide) | 1 |
| Rotate 90° either direction | 1 |
| Attack | 1 |
| Capture | 1 per eligible tile changed |
| Wait / dismiss / pass | 0 |
| Signature spell | RP only |

Summon only on an empty owned tile with sufficient AP and free capacity, including isolated forward territory; no proximity or connected-territory restriction. Face enemy starting side, intact original arrows, native armor, exhausted until next global round. Duplicates permitted; no copy caps/cooldowns. Dismiss owned ready nonstunned creature for zero AP as its own alternating action; releases capacity, no AP refund or ownership change. Cannot dismiss new/exhausted creatures. Death likewise frees capacity.

Each ready creature activates once per round. One creature at a time may move and rotate before ending with Attack, Capture or Wait. No Canto in baseline. Exhaustion prevents further voluntary action, not legal counters or Ambush. Movement and rotation are provisional until committed; undo restores exact position, facing, AP and movement allowance, without rerolling RNG. No switching, recruiting, dismissing, passing or casting during pending activation. Resolved combat/reactions/capture cannot be undone; revalidate remaining path after reaction. On a zero-AP decision, pass remains legal; do not silently require spending all AP.

Capture changes all eligible adjacent tiles indicated by intact arrows, excluding offboard, already-owned and enemy-occupied tiles (friendly-occupied eligible). Costs 1 AP per changed tile, atomic; insufficient AP or zero targets makes capture unavailable. Standing on a tile does not capture it; Reach does not extend capture. Ownership persists through movement, damage, death and dismissal.

## 3. Jötunncide
10 columns × 8 rows. Each side begins with 20 creatures, facing enemy, full original arrows and native armor. Rotationally symmetric two-row formations:
- Front row: ten Wisps.
- Back row, left-to-right from each player's perspective: Cave Bear, Raven, Forest Sprite, Spirit Wolf, Draugr, Jötunn, Spirit Wolf, Forest Sprite, Raven, Cave Bear.

Players alternate single-creature activations (one own turn per activation); no AP economy, recruitment, dismissal, capacity enforcement, exhaustion or territory capture/scoring. Normal movement limits, arrow legality and rotation remain. A creature may move/rotate then attack or wait, and the same creature can activate again on a later own turn. A skipped turn advances play, not a permanent pass. One complete round = one turn per side. Win immediately after a complete resolution if enemy Jötunn dies; both Jötunns dying in same resolution draws. No requirement to eliminate the rest of the army.

### Fimbulwinter and Ragnarök
Count consecutive complete rounds without any combat exchange (including Ambush; armor absorption still combat). A combat round resets the inactivity count before trigger. After ten consecutive quiet complete rounds, Fimbulwinter triggers irreversible Ragnarök. Beginning at the following full round boundary, every living creature simultaneously loses one uniformly random intact original arrow; bypass all armor. Determine all losses before removal and victory check. Ragnarök continues even if combat resumes; no normal RP or Foreordained death rewards. Simultaneous Jötunn loss draws. Do not replace this with a repetition draw or simulator timeout rule.

## 4. Shared directional rules and combat
Four cardinal directions only. Arrows are body-relative; rotate intact directions with creature orientation. Missing arrows stay missing. Move only along intact usable arrows to empty neighboring tiles, within movement allowance. Rotation is 90° either way; 180° requires two rotations. Rotation does not spend movement. Jump and slide have explicit exceptions in ability/spell docs. No movement through occupants by default, diagonal arrows, passive tile capture or multi-tile units.

Attack is deliberate, not automatic on contact. A legal target is enemy in range of an intact usable arrow, with clear ray (see Reach). If defender can legally attack back, snapshot its eligible counter before either side takes damage. One return per eligible target, no counter-counter; exhausted defenders may return, stunned cannot, and Pack Tactics/Sanctity of Life may suppress. Resolve all hits as a simultaneous exchange, including lethal outgoing and return hits. No advance or capture from combat. After resolution remove dead creatures, free capacity, award applicable RP and check victory; surviving Farseer defenders may rotate as specified. No premature victory during an exchange.

One unabsorbed normal hit breaks one intact arrow; a charge of Armor absorbs the entire hit, never resets automatically. Losing final arrow kills creature. No numerical damage triangle. Archetype of source determines which target arrow(s) break:
- Tactician: defender-relative clockwise F → R → B → L, skipping missing arrows (not absolute world N/E/S/W).
- Berserker: seeded uniform random intact arrow, without replacement for multiple breaks.
- Controller: source owner chooses intact arrow, even for an off-turn counter. Collect choices before simultaneous mutation; single possible arrow automatic.

When multiple hits affect one target, allocate only intact remaining arrows and existing charges, never overkill or duplicate break rewards. Stable ordering for multiple reactions/targets; preserve accepted mechanics. See [abilities](docs/CREATURE_ABILITIES.md).

## 5. Shamans
Choose one of seven selected kits, one passive and one Quick signature per kit. Start at zero RP; combat earns RP, Rune Fatigue increases spell price by 20% of base per prior cast; the current lock and fatigue-adjusted cap formula is confirmed for this baseline. All timing, target eligibility, passives, spell costs and Trickster mirror/armor/fizzle rules are specified in [SHAMANS.md]. No minor/major spells or automatic old kit migration. Gilded Jarl and Unbound shelved. No new kit or creature ability without approval.

## 6. Spark implementation target and validation
Spark source audit and stabilization are complete per the December 14 report (1,188 rules checks passed, zero failures; Beta A suite zero failures). The user approved full migration to v0.5 only. Build incrementally beside existing rules while testing; retire v0.3/v0.4/Beta A gameplay branches, obsolete AI, UI switches and legacy-only tests after replacement verification. Preserve historical documentation and benchmark results externally, not executable legacy modes in the final game. Adapt applicable regression coverage. Do not overwrite functioning systems unnecessarily. Python simulator and its frozen test policies are independent, not Spark code.

Authoritative rules engine shared by human/AI, data-driven creatures/abilities, state independent of UI. Seeded gameplay RNG separate from preview/cosmetic/AI RNG. Log rules version, seed, commands, choices, outcomes; deterministic replay. Retain existing approved camera, models and UI controls. Human vs AI and hot-seat; future multiplayer/server-authoritative architecture remains deferred. Contextual legal actions, no stale projections, clear arrows/armor/status, movement/AP/capacity where applicable, majority streak or Jötunn objective, RP/fatigue/cast lock, reaction choices and status expiry. Show mode-specific controls only. Forecast cannot mutate committed state/RNG.

Acceptance: compare audit before coding; verify both sides and both modes, exact starts, AP/capacity, alternating actions/pass/reset, capture cost, exhaustion, simultaneous lethal returns, body-relative selection, all seven native roster entries/abilities, Jötunn simultaneous death, Fimbulwinter onset and erosion, every Shaman passive/signature including stunned/exhausted and armor edges, Quick/fizzle follow-up and Loki mirrors/non-Trickster isolation. Preserve tests/undo where legal. Run real-price hot-seat and AI matches. Do not infer implementation from design docs or simulation checks. See [balancing](docs/BALANCING.md) for evidence and limitations.

**Every arrow matters. Every tile matters.**
