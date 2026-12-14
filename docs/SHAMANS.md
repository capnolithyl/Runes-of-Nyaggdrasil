# Seven selected Shamans | RoNya v0.5
Dec 13, 2026. Provisionally selected kits are the current design target, not final balance or proof of Spark implementation. Each has exactly one passive and one signature spell. All signatures Quick; no minor/major distinction. Passives can be detrimental. Stable Atlas IDs below.

| ID | Shaman | Signature | Base RP | Confirmed v0.5 cap base |
|---|---|---|---:|---:|
| blood | Bloodcaller | Bloodrage | 4 | 12 |
| far | Farseer (M1-4) | Huginn's Sight | 4 | 10 |
| storm | Stormweaver (S9) | Hrím | 4 | 8 |
| fate | Fatebinder (R6) | Norn's Binding | 6 | 7 |
| life | Lifekeeper (LF5) | Iðunn's Blessing | 5 | 8 |
| ward | Shieldmaiden (WB4) | Shield Wall | 4 | 9 |
| trick | Trickster (TN4) | Wild Magic | 4 | 8 |

## Shared RP and casting
Start at zero RP. Normal offensive attacks earn target cost × (0.5 per arrow actually broken + 1 if killed), including Cleave/Whirlwind; no overkill rewards, no normal RP for armor absorption, counters, Ambush, capture, dismissal or Ragnarök. Fatebinder has a separate death reward. RP accumulates subject to lock/cap; no reset each turn. Rune Fatigue: after n previous casts, price = base × (1 + 0.2n), not compounding. Current simulator uses exact hundredths of RP internally. RP cap = cap base × (1 + 0.2n), where n is the number of previous casts; all listed cap bases and this formula are confirmed for v0.5 as of December 14. A cast pays its current price, not the whole meter. Revisit balance later if warranted. One cast per shared round in Conquest or per own turn in Jötunncide; after casting, incoming RP for that Shaman is locked until next shared round in Conquest or own turn in Jötunncide. Reset casting/earning locks then. Quick requires a legal creature activation immediately afterward, not recruitment, dismissal or pass; refuse the cast if no legal follow-up exists; fizzle also consumes that opportunity and requires the follow-up. No extra activation. Cast before the creature activation; no opponent-turn reactive spells. Bloodrage, Huginn's Sight and Hrím expire when their owner passes (including automatic pass) in Conquest, not after the immediate follow-up activation, or at the end of their owner's turn in Jötunncide. Other effects retain their explicit durations. These rules were confirmed December 14.

## Bloodcaller
Passive: all friendly creatures +1 movement allowance, normal AP costs.
Bloodrage (4 RP): all friendly Berserkers gain Cleave for the remainder of owner action period; offensive attacks destroy two arrows instead of one, subject to normal armor absorption. No piercing or extra hit through armor.

## Farseer (M1-4)
Munin's Guidance: after surviving an enemy-initiated attack including Ambush, a friendly defender may rotate freely 90° clockwise or counterclockwise after the complete exchange, or decline. No 180°, AP, extra activation or retroactive counter; stunned creatures cannot rotate.
Huginn's Sight (4 RP): one selected living friendly creature receives additive +1 Reach for remainder of owner action period.

## Stormweaver (S9)
Frost Aura: enemies cardinally adjacent to friendly creatures suffer −1 movement, nonstacking, minimum zero. Re-evaluate as positioning changes. For Frost Aura and Burden of Steel, remaining movement = max(0, current modified allowance − steps already consumed during this activation/action period). A modifier change never resets spent movement.
Hrím (4 RP): friendly creatures may optionally slide along intact arrow directions until blocked by a creature or boundary, one movement step and 1 AP in Conquest per slide regardless of distance. Normal movement remains legal; repeat slides within allowance. No jumping over occupants or automatic capture; revalidate Ambush along path and stop if killed/invalidated. Ends with owner action period.

## Fatebinder (R6)
Foreordained: gain 1 RP per friendly combat death, including counters and Ambush, subject to cap/lock; no dismissal or Ragnarök deaths.
Norn's Binding (6 RP): stun one selected enemy not already stunned. Cannot voluntarily activate, move, rotate, attack, capture, dismiss, counter or Ambush; intact arrows and armor remain. Expires at next global Conquest round start, or after target player's next Jötunncide turn.

## Lifekeeper (LF5)
Sanctity of Life: friendly creatures missing any original arrows cannot counter; evaluate at exchange start. Armor loss alone does not prevent counters; healthy Wisps qualify.
Iðunn's Blessing (5 RP): restore one chosen destroyed original arrow of a living friendly creature. Stunned/exhausted creatures eligible but keep status. No armor repair, new arrows or resurrection.

## Shieldmaiden (WB4, formerly Runewarden)
Burden of Steel: armored friendly creatures lose one base movement (min 1 before external effects); native and granted armor count, penalty disappears when armor consumed.
Shield Wall (4 RP): grant Armor 1 to a selected living friendly creature currently at zero armor. Absolute grant, not +1 stacking. Persists until consumed.
Confirmed December 14: hidden intact permanent armor suppressed by Loki counts for Shield Wall eligibility (including Wild Magic), even at zero visible armor, to prevent restoration creating a stack. Consumed armor does not return.

## Trickster (TN4)
Loki's Whim: independently choose one uniformly random living creature in each army, then a random eligible temporary ability from Jump, Reach 1, Pack Tactics, Ambush, Whirlwind, Armor 1, Armor 2. Exclude all native abilities even consumed native armor; Bear may roll Armor 2 not Armor 1, Jötunn may roll Armor 1 not Armor 2. Skip empty army. C: shared start of each round, expire at next round. J: roll for active army at start of its own turn, expire at next own turn. Non-Trickster games never trigger; mirrors trigger once per army, not twice. No extra AP, arrow or activation.
Armor rolls set effective armor to absolute 1 or 2: add only temporary surplus above intact permanent armor or suppress excess (granted before native); consume temporary surplus first. On expiry remove unused surplus and restore only intact suppressed charges; never restore consumed charges. Track native, granted, surplus and suppressed separately.
Wild Magic (4 RP): uniformly select one of the six other signature spells, including in a Trickster mirror (never Wild Magic); for targeted spells uniformly select any living creature on appropriate side; Iðunn then randomly chooses a missing original arrow. Do not filter illegal spells or targets, reroll or refund. Ineligible outcome fizzles, consumes full price, fatigue, lock and casting opportunity. Bloodrage without a friendly Berserker fizzles; no eligible target or already stunned/armored/full-health target as applicable fizzles. No borrowed passive, no extra RP cost from copied spell. AI chooses whether to gamble before seeing random outcome.
Volatile underdog is intentional, ideally around 40–45% score, not a competitive staple; current J weakness provisional. No kit change solely from a small sample.

Gilded Jarl and Unbound are shelved. No additional Shaman forced into roster. See [backlog](DESIGN_BACKLOG.md).
