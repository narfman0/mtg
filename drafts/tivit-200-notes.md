# Tivit, Seller of Secrets: merged ~$200 build, no tutors

List: `drafts/tivit-200.txt` (100 cards, 33 lands, 11 rocks + Dark Ritual). Merges the Moxfield deck (`decks/tivit.txt`, = Bracket 3 draft v3) with the $100 max-power draft (`drafts/tivit-100.txt`). Meant to be the one Tivit deck that gets bought. On Moxfield as `52sppfE0MEi7jZ3xe3XqcA` (synced to `decks/tivit.txt`). On fullpod-dev as "Tivit, who calls the question (again)" (`4322ff9107f4`); the two older Tivit decks there were deleted 2026-11-29. Server validation: 100 cards, nothing unsupported, Bracket 4 (extra-turn chaining), its "tutors" are only the two basic-land fetchers. Card text checked with card.py, Scryfall data of 2026-11-28.

## Constraints
- About $200 for the whole 100 at Mana Pool cheapest in-stock (2026-11-29): $201.55 (Scryfall/TCG market: $267.97).
- No tutors. Dropped: Muddle the Mixture, Shred Memory, Dimir Infiltrator, Tribute Mage, Reshape, Scour for Scrap, Wishclaw Talisman, Diabolic Tutor, Mastermind's Acquisition, Ringsight, Lim-Dûl's Vault, Demonic Consultation, and Tamiyo's Journal (its sacrifice-three-Clues ability searches the library). Kept card selection (Brainstorm, Ponder, Preordain, Narset's -2 looking at the top four).
- Combos allowed, so Bracket 4: two-card infinites (Tivit + Deadeye Navigator, Peregrine Drake + Deadeye Navigator) and chained extra turns (Tivit + Time Sieve). Game Changers: Smothering Tithe, Narset, Notion Thief.
- Basis: 79 EDHREC lists tagged Bracket 4/5 at $84-$294 (`budget_power.py --max-price 300`) and 30 recent lists at $120-$320 (`edhrec_research.py`), plus the EDHREC combo list.

## Combos (all pieces in the 99)
- Tivit + Deadeye Navigator: pair them, {1}{U} blinks Tivit, Tivit votes. Your two votes on bribery pay for the next blink; the opponents' three votes are extra Clues or Treasures, so the loop makes unlimited tokens. Each soulbond re-pairs on enter (CR 702.95a). Infinite mana needs one more own vote or token per loop: Brago's Representative, Ballot Broker, Academy Manufactor or Panharmonicon. Kills: Mirkwood Bats (each token created or sacrificed), Grudge Keeper (2 per loop to each opponent who voted against you), Marionette Master / Disciple of the Vault (sacrificed Treasures hit the graveyard before ceasing to exist, CR 704.5d).
- Peregrine Drake + Deadeye Navigator: untap five lands for {1}{U}, unlimited mana. Then blink Deadeye itself and pair it with Tivit for the loop above.
- Tivit + Time Sieve: five votes = five artifacts = an extra turn; Tivit votes again when it connects. Academy Manufactor makes it 15 tokens a vote. Whirler Rogue (unblockable), Swiftfoot Boots, flying get Tivit in. Sieve recursion: Sevinne's Reclamation, Recommission, Buried Ruin.
- Brago, King Eternal + Strionic Resonator: copy Brago's combat-damage trigger, blink Resonator (comes back untapped), Tivit and rocks; repeat off the original trigger. Each copy is a vote.
- Teferi, Time Raveler + Displacer Kitten + Sol Ring: cast Sol Ring, Kitten resets Teferi, -3 returns Sol Ring and draws. +1 colorless and a card per loop; opponents are stuck at sorcery speed.
- Ghostly Flicker + Archaeomancer + Tivit + one of Academy Manufactor / Panharmonicon / Displacer Kitten / two extra-vote creatures: {2}{U} per loop, at least four Treasures back.

## Left out and why
- Rhystic Study ($53.76, first buy-back), Revel in Riches ($17.70), Raffine's Tower ($14.43), Master of Ceremonies ($13.66), Kambal ($4.57), Baleful Strix ($4.97), Shipwreck Marsh: budget.
- Dovin's Veto, Spell Queller, Wall of Omens, Ravenous Chupacabra, Flickerwisp, Custodi Squire, Merchant of Truth, Solemn Simulacrum, Thought Vessel, Sphinx's Revelation, Propaganda, Windborn Muse, Bite of the Black Rose, Trial of a Time Lord, Disorder in the Court, The Sackville-Bagginses, Terramorphic Expanse: slots for the combo package.
- Thassa's Oracle: no win without Consultation/Tainted Pact.

## Changes
- Bond lands (enter untapped with two or more opponents): Sea of Clouds for Arcane Sanctum, Morphic Pool for Path of Ancestry, Vault of Champions for Obscura Storefront. New total $225.62 at Mana Pool ($291.57 TCG). User said leave it there.
- Smothering Tithe to Monologue Tax (user ordered it; Tithe is on the Moxfield maybeboard). $172.66 at Mana Pool; Game Changers now Narset and Notion Thief. fullpod deck replaced in place.
- Next candidate the user liked: Cyberdrive Awakener ($2.93; noncreature artifacts become 4/4s until end of turn, artifact creatures fly), for Model of Unity. Also priced: Phyrexian Metamorph, Nadier's Nightblade, Archivist of Oghma, Flusterstorm, Expropriate.
- Upgrades priced but not taken: fetches (Flooded Strand, Polluted Delta, Windswept Heath), City of Brass, Otawara; Grand Abolisher, Silence, Esper Sentinel, Swan Song, Mystic Remora. User doesn't want Rhystic Study or Cyclonic Rift.

## Ownership
`tivit` added to OWNED_EXCLUDE (the user is buying the deck; Moxfield list is not built). 36 of the cards are in other built decks; the full-price total above buys everything.
