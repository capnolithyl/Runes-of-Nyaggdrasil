# Runes of Nyaggdrasil — Shaman Balance Atlas

The standalone website lives at `../docs/index.html`. Enable GitHub Pages from the main branch, /docs folder. No runtime dependencies or backend.

## Update the atlas

Edit `data.json` with current-kit results, then run `python3 balance-atlas/build.py` from the repository root. Commit both the source data and regenerated HTML. The template is in `template.html`. No new simulations are implied by these website updates.

## Current dataset (2026-12-12)

984 actual primary matches: 936 competitive and 48 Stormweaver-vs-generic. All seven current kits are provisionally selected. Stormweaver S9 contributes 96 current-kit matches (Bloodcaller and generic, 12 seeds); Fatebinder R6 contributes 48 (Bloodcaller and Stormweaver, six seeds); Farseer M1-4 contributes 72 (Bloodcaller, Stormweaver and Fatebinder, six seeds); Lifekeeper LF5 contributes 288 (all four established opponents, 18 seeds, six historical and 12 fresh). Shieldmaiden WB4 (formerly Runewarden) contributes 120 (all five established opponents, six seeds). Burden of Steel reduces armored creatures’ base movement by 1, minimum 1; Shield Wall, the 4 RP Quick spell grants Armor 1 to an unarmored ally. Fresh-seed validation is pending. Sanctity of Life prevents counters if any original arrow is missing; Iðunn's Blessing costs 5 RP. Trickster TN4 contributes 288 fresh games (12 seeds, both modes against all six opponents) plus 72 compatible TW4 Conquest games (six earlier seeds). Loki's Whim uses shared-round Conquest timing and own-turn-to-next-own-turn Jötunncide timing; Wild Magic is 4 RP and can fizzle. Older global-round Jötunncide results and all other Trickster variants are excluded. Trickster is deliberately an unreliable underdog; prototype Quick timing and suppressed armor interactions remain to be resolved. Original experiments remain in the project archives. Superseded kits, color audits and experimental variants excluded. Untested mirror matchups remain blank. Tiers have not been assigned.

Each record includes mode, seed, starting color, player kits, result (1 = P1 win, 0 = P2 win, .5 = draw, null = unresolved), source, duration, action/combat counts, spell casts, RP expenditure, and Ragnarök flag. Preserve source references and both player orders. Do not pool incompatible kit revisions or double-count rotational audit games. Tiers are not assigned yet.
