# Kinnan: Bracket 2 build

List: `drafts/kinnan-bracket2.txt` (100 cards, 33 lands). Derived from the live `decks/kinnan.txt` (Moxfield `FE4rsWg3pki32bWHdkj3PA`, the Navigator/Drake/Hullbreaker build) with 17 swaps. Not on Moxfield or fullpod yet. Card text read with card.py/cards_info.py (Scryfall data 2026-11-28).

## Result
- 0 Game Changers, 0 two-card infinites (Commander Spellbook find-my-combos: 0 combos included; estimate-bracket tag E = Exhibition, its lowest tier). The live list tagged R (Ruthless) with 12 two-card combos.
- Tutors left: Chord of Calling, Finale of Devastation (plus Kinnan's own ability). Fullpod's estimator counts those two.
- Mana Pool $177.13 (Scryfall/TCG $222.14), down from $248.83 / $303.33. About $91 of the Scryfall total is cards not already owned in other decks (check_draft `buy`).

## Swaps (out -> in)
Combo pieces: Freed from the Real -> Mulldrifter; Pemmin's Aura -> Harmonize; Basalt Monolith -> Hornet Queen; Mana Reflection -> Beast Whisperer; Peregrine Drake -> Coiling Oracle; Deadeye Navigator -> Avenger of Zendikar; Hullbreaker Horror -> Mystic Confluence.
Game Changer: Seedborn Muse -> Managorger Hydra.
Tutors: Eldritch Evolution -> Hooded Hydra; Nature's Rhythm -> Reality Shift; Shared Summons -> Primeval Bounty.
Speed/power: Selvala -> Genesis Hydra; Devoted Druid -> Lorescale Coatl; Springleaf Drum -> Elemental Bond; Leyline of Abundance -> Garruk's Uprising; Craterhoof Behemoth -> End-Raze Forerunners; Oko -> Mistcutter Hydra.

## Judgment calls (optional to keep)
- Craterhoof and Oko are legal in Bracket 2 by the rules; they were cut for how the games feel (Hoof ends the game from nowhere in a deck with 10 dorks; Oko dominates the board). Put them back one for one if the pod is fine with it.
- Avoided as replacements: Tidespout Tyrant (infinite with Sol Ring), Nissa Who Shakes the World, Pili-Pala (infinite with Kinnan + Enduring Vitality), Moonsilver Key and Trophy Mage (tutors).
- Still in the list and worth watching: Terastodon, Genesis Wave, Koma, Finale at X >= 10, Artisan of Kozilek, Phyrexian Metamorph. None loops.
- Mana: 33 lands, 10 dorks, 6 rocks (Sol Ring, Arcane Signet, Fellwar, Mind Stone, Simic Signet, Talisman), plus Enduring Vitality and Rok-Tahk. Cut more if the pod finds it too fast.

## Fullpod-dev (2026-12-02)
- `60d61f62ff04` "Kinnan - Bracket 2 (no combos, no GC)": all 100 cards supported; fullpod estimator says Exhibition/1 (counts Game Changers and tutors only; Chord of Calling is its one tutor). My call: Bracket 2.
- `267e6ca792d2` renamed "Kinnan - Bracket 4 (combo: Navigator/Drake, Basalt, Freed)", list replaced in place with the live `decks/kinnan.txt` (Moxfield link kept).

## Price (Mana Pool, refreshed 2026-12-02)
- Whole Bracket 2 list: $183.86 (Scryfall/TCG $222.14).
- Budget variant `kinnan-bracket2-budget.txt`: $132.73 (Scryfall $180.51), no combos (Spellbook E). Six swaps: Thrasios -> Spectral Sailor, Enduring Vitality -> Farhaven Elf, Beast Whisperer -> Elvish Visionary, Nezahal -> Rampaging Baloths, Chord of Calling -> Llanowar Visionary, Veil of Summer -> Snakeskin Veil. Drops the last Chord tutor (only Finale and Kinnan's ability left).
- Cards not already in other built decks (31 of 100 are owned elsewhere): 47 cards, $43.01 MP / $64.74 Scryfall for the budget list; `kinnan-bracket2-buylist.txt`. Assumes the owning decks can lend the cards.
