# Tivit, Seller of Secrets: Bracket 2 swap package

List: `drafts/tivit-bracket2.txt`. Derived from the live `decks/tivit.txt` (2026-12-21) by one-for-one swaps, land count unchanged. Meant as a Kinnan-style toggle: the Bracket 4 cards live on the Moxfield sideboard and a tcg-mint hint card lists the swaps. Not on Moxfield or fullpod yet.

## Result
- Live list: 3 Game Changers (Displacer Kitten, Narset, Notion Thief), 4 two-card combos (Drake + Deadeye, Tivit + Deadeye, Tivit + Time Sieve, Brago + Strionic Resonator), Archaeomancer + Ghostly Flicker + Tivit loop, Plea for Power, Dark Ritual. Live mainboard is 100 + Tivit (101): Model of Unity was never cut when Cyberdrive Awakener went in, so the Bracket 2 list drops it. Spellbook tag R.
- Bracket 2 list: 0 Game Changers, Commander Spellbook find-my-combos 0 included, estimate-bracket tag E. `check_draft.py`: 100 cards, no problems.
- Tutors left: 0. (Fetch lands still trip fullpod's tutor regex; official brackets don't count them.)
- Buy all IN cards: Mana Pool $11.59 (Scryfall $14.73). The OUT cards (the Bracket 4 sideboard) are worth $64.91 at Mana Pool. Prices 2026-12-21.

## Swaps (12, plus Model of Unity cut as the 101st card)
EDHREC column = % / synergy on the commander's core (Bracket 2) page.

| Group | Bracket 4 (sideboard) | $ | EDHREC core | Bracket 2 (main) | $ | EDHREC core |
|---|---|---|---|---|---|---|
| combo piece | [Deadeye Navigator](https://scryfall.com/card/inr/59/deadeye-navigator) | 1.94 | 13% / +11 | [Conjurer's Closet](https://scryfall.com/card/inr/259/conjurers-closet) | 3.03 | 25% / +23 |
| combo piece | [Peregrine Drake](https://scryfall.com/card/dmr/65/peregrine-drake) | 0.15 | not on page | [Solemn Simulacrum](https://scryfall.com/card/msc/215/solemn-simulacrum) | 0.15 | 28% / +16 |
| combo piece (extra turns) | [Time Sieve](https://scryfall.com/card/2xm/223/time-sieve) | 7.00 | 21% / +16 | [Nadier's Nightblade](https://scryfall.com/card/mh3/275/nadiers-nightblade) | 0.15 | 40% / +38 |
| combo piece | [Strionic Resonator](https://scryfall.com/card/moc/384/strionic-resonator) | 5.21 | 9% / +7 | [Split Decision](https://scryfall.com/card/cns/25/split-decision) | 1.04 | 53% / +52 |
| combo piece | [Archaeomancer](https://scryfall.com/card/j25/285/archaeomancer) | 0.15 | 10% / +8 | [Custodi Squire](https://scryfall.com/card/cmm/19/custodi-squire) | 0.15 | 42% / +42 |
| Game Changer (+ combo piece) | [Displacer Kitten](https://scryfall.com/card/clb/63/displacer-kitten) | 40.04 | 21% / +15 | [Flickerwisp](https://scryfall.com/card/2x2/11/flickerwisp) | 0.15 | not on page |
| Game Changer | [Narset, Parter of Veils](https://scryfall.com/card/cmm/853/narset-parter-of-veils) | 0.46 | not on page | [Sphinx's Revelation](https://scryfall.com/card/plst/RVR-228/sphinxs-revelation) | 0.17 | not on page |
| Game Changer | [Notion Thief](https://scryfall.com/card/znc/96/notion-thief) | 1.43 | not on page | [Baleful Strix](https://scryfall.com/card/otc/215/baleful-strix) | 4.65 | 33% / +12 |
| extra turns | [Plea for Power](https://scryfall.com/card/vma/87/plea-for-power) | 0.15 | 52% / +51 | [Coercive Portal](https://scryfall.com/card/vma/266/coercive-portal) | 1.65 | 36% / +36 |
| speed | [Dark Ritual](https://scryfall.com/card/msc/793/dark-ritual) | 2.26 | 16% / -5 | [Wall of Omens](https://scryfall.com/card/tdc/138/wall-of-omens) | 0.15 | not on page |
| optional: feel call | [Teferi, Time Raveler](https://scryfall.com/card/rvr/232/teferi-time-raveler) | 3.93 | not on page | [Trial of a Time Lord](https://scryfall.com/card/who/29/trial-of-a-time-lord) | 0.15 | 27% / +27 |
| optional: feel call | [Mechanized Production](https://scryfall.com/card/mkc/109/mechanized-production) | 2.04 | 22% / +19 | [Lieutenants of the Guard](https://scryfall.com/card/cn2/16/lieutenants-of-the-guard) | 0.15 | 32% / +32 |
| 101st card (cut outright; Cyberdrive Awakener replaced it 11-29 without the cut) | [Model of Unity](https://scryfall.com/card/ltc/78/model-of-unity) | 0.15 | 50% / +49 | (none) |  |  |

## Optional (feel calls, included in the list above)
Teferi, Time Raveler -> Trial of a Time Lord; Mechanized Production -> Lieutenants of the Guard (Production wins at upkeep with 8 Treasures, easy with Tivit + Manufactor).

## Still worth watching at Bracket 2
Marionette Master burst off a token pile; Academy Manufactor + Panharmonicon + Illusion of Choice token turns; Supreme Verdict, Toxic Deluge. Plea for Power (one extra turn, not chained) is allowed by the official Bracket 2 text; it is cut only by our no-extra-turns rule.

## How it plays
Rocks and cheap value early, Tivit plus voters turns 4-6, blink Tivit for more votes; slow drain (Mirkwood Bats, Nadier's Nightblade, Marionette Master), turns 9-12.
