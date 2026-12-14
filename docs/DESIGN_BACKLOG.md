# Design backlog | RoNya v0.5
Dec 13, 2026. None of the ideas below is an approved gameplay change.

## Deferred until Spark synchronization
- Terrain and irregular maps: 54-game experiment confirmed geometry changes recruitment; open field favors Bears, narrow terrain favors Draugrs, Ravens and Sprites. Avoid single-cell majority bottlenecks; consider multiple routes and scattered ruins. Absent tiles in experiment act as board boundaries for movement, capture, summon, Reach and Jump. Majority is floor(playable tiles / 2)+1 in that experiment, not a rule for an approved new map. Create maps after the game matches v0.5.
- Cave Bear Canto: proposed split existing movement before/after attack or capture (no new stat); not tested/approved. Keep Armor 1 only. Promotion stays a general mechanic.
- Creature balance: maintain single cost, keep Wisp M2, evaluate army presence rather than raw summon totals, meaningful roster variety and occasional Jötunn. No automatic summon cooldown/copy cap, no new cost/capacity split.
- Three additional interesting Shamans (target ten, not mandatory). Veilwalker (friendly passage/swap), Gravecaller (battlefield remnants), Runebender (forced facing) are brainstorms only. No new kit currently selected.
- Optional fog, varied board shapes, richer AI and other older ability concepts remain deferred.
- Jötunncide draw rate and Trickster weakness to monitor, Shieldmaiden needs more validation. Retest kits after creature changes; no automatic nerfs from small samples.

## Shelved / superseded
Gilded Jarl (Kanbei-inspired) and Unbound are shelved, not deleted forever. No exclusive Promotion. Territory-generated AP (AW concept) shelved due to snowball; DDM siege concept not adopted. Cumulative VP, 4v6 openings, per-player full-army turns, armor reset/damage triangle, minor/major spells, old Shaman kits and tested initiative compensation are historical configurations, not v0.5 rules.

## Open implementation questions
Spark audit and stabilization completed per December 14 report. User confirmed Conquest spell expiry at caster pass, one cast per round, automatic pass when genuinely no legal action, dynamic movement accounting, defender-relative Tactician order, hidden permanent armor eligibility, Wild Magic mirror behavior and fatigue-adjusted RP cap. These are no longer open design questions. Jötunncide layout/skipped-turn clarification (Q6) remains to be explicitly reconfirmed in Spark's Phase 4; retain the existing GDD formation and turn rules. Remove production Conquest idle/deadlock tie-breaks; dev guards report unresolved only. Full v0.5-only migration approved; obsolete gameplay modes retire after replacements pass. Preserve historical evidence externally. Any unresolved interaction should be explicitly logged, not silently invented.
