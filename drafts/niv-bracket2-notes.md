# Niv-Mizzet, Parun: Bracket 2 swap package

List: `drafts/niv-bracket2.txt`. Derived from the live `decks/niv.txt` (2026-12-21) by one-for-one swaps, land count unchanged. Meant as a Kinnan-style toggle: the Bracket 4 cards live on the Moxfield sideboard and a tcg-mint hint card lists the swaps. Not on Moxfield or fullpod yet.

## Result
- Live list: 8 Game Changers (Cyclonic Rift, Fierce Guardianship, Gamble, Mana Drain, Mystical Tutor, Rhystic Study, The One Ring, Underworld Breach), 5 tutors, 4 two-card combos with Niv (Curiosity, Ophidian Eye, Tandem Lookout, Niv-Mizzet Visionary), Breach + Frantic Search loop, Simian Spirit Guide. Spellbook tag R.
- Bracket 2 list: 0 Game Changers, Commander Spellbook find-my-combos 0 included, estimate-bracket tag E. `check_draft.py`: 100 cards, no problems.
- Tutors left: 1 kept: Muddle the Mixture (also a counter). (Fetch lands still trip fullpod's tutor regex; official brackets don't count them.)
- Buy all IN cards: Mana Pool $5.55 (Scryfall $12.64). The OUT cards (the Bracket 4 sideboard) are worth $400.53 at Mana Pool. Prices 2026-12-21.

## Swaps (18)
EDHREC column = % / synergy on the commander's core (Bracket 2) page.

| Group | Bracket 4 (sideboard) | $ | EDHREC core | Bracket 2 (main) | $ | EDHREC core |
|---|---|---|---|---|---|---|
| combo piece | [Curiosity](https://scryfall.com/card/jmp/147/curiosity) | 0.43 | 58% / +35 (avg deck) | [Goblin Electromancer](https://scryfall.com/card/tdc/99/goblin-electromancer) | 0.15 | 67% / +40 (avg deck) |
| combo piece | [Ophidian Eye](https://scryfall.com/card/tsp/70/ophidian-eye) | 9.63 | 27% / +14 (avg deck) | [Quick Study](https://scryfall.com/card/sos/65/quick-study) | 0.15 | 21% / +18 |
| combo piece | [Tandem Lookout](https://scryfall.com/card/mm3/53/tandem-lookout) | 0.39 | 32% / +19 (avg deck) | [Talrand, Sky Summoner](https://scryfall.com/card/otc/116/talrand-sky-summoner) | 0.30 | 47% / +34 (avg deck) |
| combo piece | [Niv-Mizzet, Visionary](https://scryfall.com/card/fdn/123/niv-mizzet-visionary) | 5.08 | 30% / +19 (avg deck) | [Crackling Drake](https://scryfall.com/card/rvr/174/crackling-drake) | 0.15 | 22% / +20 |
| combo enabler | [Laboratory Maniac](https://scryfall.com/card/inr/71/laboratory-maniac) | 0.35 | 17% / +10 (avg deck) | [Young Pyromancer](https://scryfall.com/card/tdc/95/young-pyromancer) | 0.15 | 38% / +24 (avg deck) |
| Game Changer + combo (Breach loop) | [Underworld Breach](https://scryfall.com/card/thb/161/underworld-breach) | 6.87 | not on page | [Chaos Warp](https://scryfall.com/card/mbc/72/chaos-warp) | 0.25 | 39% / -2 (avg deck) |
| Game Changer | [Cyclonic Rift](https://scryfall.com/card/rvr/40/cyclonic-rift) | 28.13 | not on page (avg deck) | [Aetherize](https://scryfall.com/card/fdn/151/aetherize) | 0.18 | 27% / +15 |
| Game Changer | [Fierce Guardianship](https://scryfall.com/card/cmm/94/fierce-guardianship) | 60.75 | not on page (avg deck) | [Ionize](https://scryfall.com/card/grn/179/ionize) | 0.15 | 19% / +17 |
| Game Changer + tutor | [Gamble](https://scryfall.com/card/dmr/121/gamble) | 17.54 | not on page | [Abrade](https://scryfall.com/card/soc/234/abrade) | 0.15 | 44% / +23 (avg deck) |
| Game Changer | [Mana Drain](https://scryfall.com/card/2x2/57/mana-drain) | 51.04 | not on page | [Rewind](https://scryfall.com/card/m21/63/rewind) | 0.21 | 24% / +18 |
| Game Changer + tutor | [Mystical Tutor](https://scryfall.com/card/dmr/60/mystical-tutor) | 15.77 | not on page (avg deck) | [Serum Visions](https://scryfall.com/card/otc/112/serum-visions) | 0.45 | 36% / +21 (avg deck) |
| Game Changer | [The One Ring](https://scryfall.com/card/ltr/246/the-one-ring) | 107.32 | not on page | [Midnight Clock](https://scryfall.com/card/otc/100/midnight-clock) | 0.15 | 25% / +17 |
| Game Changer | [Rhystic Study](https://scryfall.com/card/j22/114/rhystic-study) | 60.37 | not on page (avg deck) | [Murmuring Mystic](https://scryfall.com/card/j25/107/murmuring-mystic) | 0.15 | 25% / +19 |
| tutor (transmute) | [Drift of Phantasms](https://scryfall.com/card/rvr/42/drift-of-phantasms) | 0.15 | not on page | [Fact or Fiction](https://scryfall.com/card/frc/41/fact-or-fiction) | 0.15 | 9% / +3 |
| tutor | [Merchant Scroll](https://scryfall.com/card/8ed/91/merchant-scroll) | 1.55 | not on page | [Think Twice](https://scryfall.com/card/msc/787/think-twice) | 0.15 | 16% / +11 |
| speed (fast mana) | [Simian Spirit Guide](https://scryfall.com/card/tsr/190/simian-spirit-guide) | 1.58 | not on page | [Commander's Sphere](https://scryfall.com/card/ecc/139/commanders-sphere) | 0.15 | 39% / +27 (avg deck) |
| optional: dominates (Sphinx + wheel) | [Consecrated Sphinx](https://scryfall.com/card/2x2/43/consecrated-sphinx) | 28.85 | not on page | [Archmage of Runes](https://scryfall.com/card/fdn/30/archmage-of-runes) | 2.36 | 19% / +7 |
| optional: doubles every Niv ping | [Harmonic Prodigy](https://scryfall.com/card/soc/123/harmonic-prodigy) | 4.73 | 25% / +7 (avg deck) | [Firebrand Archer](https://scryfall.com/card/fdn/196/firebrand-archer) | 0.15 | 22% / +10 |

## Optional (feel calls, included in the list above)
Consecrated Sphinx -> Archmage of Runes (Sphinx + Niv + a wheel is 40+ pings; Sphinx is no longer a Game Changer); Harmonic Prodigy -> Firebrand Archer (Prodigy doubles every Niv ping).

## Still worth watching at Bracket 2
Veyran doubling Guttersnipe/Fiery Inscription; three wheels with Niv out (Wheel of Misfortune -> Prismari Command if too swingy); Deflecting Swat, Mental Misstep, Mystic Remora; The Locust God.

## How it plays
Cantrips and cheap counters early, Niv turn 4-6, every spell draws and pings; wins on chip damage from Niv, spell-pingers and Locust God insects.
