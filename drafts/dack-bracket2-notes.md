# Dack Fayden, Helping Hand: high Bracket 2 under $100

List: `drafts/dack-bracket2.txt` (100 cards, 37 lands). Drafted 2026-12-26; not playtested.

## Result
- Mana Pool $75.73, Scryfall $110.55 (both 2026-12-26 prices, commander included). Budget held to Mana Pool.
- 0 Game Changers; Commander Spellbook estimate-bracket E, 0 combos included.
- Nonbasic tutoring: Urza's Cave only (finds Homeward Path). Plains fetchers: Archaeomancer's Map, Claim Jumper, Angel of the Ruins. Fullpod's regex counts all four as tutors.

## Plan
- Ramp to Dack. The creatures enter under our control first, so we get every ETB, then each opponent takes one, goaded for the rest of the game.
- Blink Dack for three more. Creature blinkers hit off Dack chain into another trigger.
- "Under its owner's control" flickers that can target any creature also take a gift back.
- Finish by reclaiming the gifts: Homeward Path, Morningtide's Light, Avatar's Wrath, Sudden Disappearance.
- Watch out: X shrinks as opponents die, and with one opponent left the goaded gifts attack us. Save a reclaim or sweeper for that point.

## Goldfish (100k simulated hands, simplified mana, colours ignored)
- Dack castable by turn 4: 28%, turn 5: 57%, turn 6: 80%.
- Average 5.6 creatures given on the turn he lands (3: 40%, 6: 37%, 9 or more: 23%).

## Left out
- Two-card infinites: Felidar Guardian and Icewind Stalwart (each loops with Restoration Angel and Wispweaver Angel). Never add either while those are in.
- Preston, the Vanisher and Abdel Adrian: three-card loops with the blinkers.
- Silence/Orim's Chant/Rule of Law lock pieces: above the bracket.
- Annihilator (Ulamog's Crusher $0.15, Pathrazer of Ulamog $0.71): legal and strong, but rough on newer players. Swap for Serra Avatar and Resolute Archangel if wanted.
- Cost: Blightsteel Colossus ($40.79), Pearl Medallion ($8.07), Emeria ($8.00).

## Fullpod
- fullpod-dev deck `9012e4af006d` (added 2026-12-26). Validation ok, no unsupported cards, Bracket 2 estimate (four "tutors", all land searches).
- The Multiverse Reforged precon (Jace) already runs this Dack; game `938b86fda369` (2026-12-25, won) shows the gift-and-reclaim line working through Trostani Discordant.
