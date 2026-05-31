# Dragon's Daughter: Master and Commander

*A 4X MMO strategy game set in the Dragon's Daughter universe*

---

## What This Is

Dragon's Daughter: Master and Commander is an independent game project inspired by the 4X MMO strategy genre -- think Star Trek Fleet Command, but built from the ground up with a different philosophy.

The game is set in the Dragon's Daughter universe, a science fiction setting developed as part of the *Code of Ethics* multimedia franchise by PrincessColumbia. It features base building, fleet progression, alliance and territory systems, real-time PvP tournaments, and -- critically -- full player commander character creation with a deep in-universe justification for why your commander persists across centuries of galactic history.

This is a long-build project. Design documentation is the current phase. The game will be built iteratively, with team assembly to follow once the design foundation is solid.

---

## Design Philosophy

This game is being built as a deliberate alternative to the current state of mobile/PC 4X strategy games. A few things we believe in that you won't always find elsewhere:

**No pay-to-win.** Competitive brackets are skill and time gated, never wallet gated. Whales get cosmetic prestige, not competitive advantage.

**Cosmetics you can earn.** Everything gameplay-affecting is earnable through play. The cosmetics shop exists and is genuinely supported -- but nothing in it touches your stats, your territory, or your leaderboard position.

**FOSS-first.** The game is being built on open source infrastructure. No Unity. No royalty traps.

**Consequences, not punishments.** The game has things that function like game over conditions -- but they are the logical conclusions of choices the player made, not arbitrary penalties. The distinction matters for how they feel.

**Your commander is a person.** You create them. You name their ship. The universe has a reason for why they persist across centuries. That reason is woven into the lore, not bolted on as a gameplay excuse.

---

## The Setting

The Dragon's Daughter universe (internally designated CoE-NT-005) spans thousands of years of galactic history. The game covers three distinct eras, each with its own server pool, faction map, and story mission structure:

**The Colonial Era** -- Earth has just cracked FTL travel and stumbled into a galaxy that has been spacefaring for centuries without them. The Crotuck Empire finds the new Terran Federation amusing. The Lantru Conclave finds them irrelevant. The Swarm are watching from the dark and saying nothing. The seed stations humanity accidentally scattered across the galaxy are now your problem -- and your opportunity.

**The Post-Galaxy War Era** -- The first Galaxy War has left scars. Political alliances are shifting. Somewhere out in the cosmos, events are unfolding that will reshape the entire galactic map. You won't be at the center of those events -- but you'll feel their aftermath.

**The Post-Overtures Era** -- The Commonwealth Federation exists. The galaxy is changed. Some things that used to be hidden are hidden no longer. This is the live competitive sandbox -- the era where the long game plays out.

---

## Playable Species

Ten species, each with a distinct commander persistence pathway -- the in-universe mechanism that explains why your commander is still around centuries after they should have died.

| Species | Commander Pathway | Cultural Thesis |
|---|---|---|
| Human | SAI Cabal Digitization | -- |
| Morvuck | Hidden Matron / Open Matron / Digital Morvuck | -- |
| Crotuck | The Ancestor-Vessels | -- |
| Satask | The Fulfilled (two methods) | -- |
| Liari | The Vessel Tradition | -- |
| Seban | The Returning | -- |
| Lantru | Biological Repositioning | -- |
| Swarm | Open Swarm / Stealth Swarm | -- |
| Tambek | The Build | *"Death is a recoverable system failure, not an ending."* |
| Tavesh | The Continuing | *"I am not this body. I am everything this body has done."* |

---

## Repository Structure

```
dd-master-and-commander/
├── README.md
├── CONTRIBUTING.md
├── .gitignore
│
├── obsidian-notes/          # Living reference -- designed for Obsidian vault use
│   ├── game-index.md        # Hub note, links to everything
│   ├── eras/                # Three era notes
│   ├── species/             # Ten species notes with commander pathways
│   ├── organizations/       # Secret organizations
│   ├── mechanics/           # Game mechanics documentation
│   └── factions/            # Faction overview
│
├── docs/                    # Formal documentation (GDD draft pending)
│   ├── gdd/                 # Game Design Document
│   ├── lore/                # Lore reference documents
│   ├── species/             # Expanded species documentation
│   ├── mechanics/           # Expanded mechanics documentation
│   ├── organizations/       # Expanded organization documentation
│   ├── factions/            # Expanded faction documentation
│   └── eras/                # Expanded era documentation
│
├── previews/                # Shareable species introductions
│   ├── satask_species_preview.md
│   └── tavesh_species_preview.md
│
├── assets/                  # Art direction, concept notes, visual references
│
└── sessions/                # Design session persistence files
    └── DD_Game_GDD_Session_01_Persistence.md
```

---

## Current Status

This project is in active design documentation phase. The following are locked:

- Game title and setting
- Three-era server structure
- Ten-species playable roster
- All ten commander persistence pathways
- Three secret organizations
- Core monetization philosophy
- Seed station lore and the Station Compact / Threshold mechanic
- Civis Terranus as the dark path faction
- Game over condition framework

The following are in progress or pending:

- Formal GDD draft (all current content is reference notes)
- Post-Overtures era political map
- Naming conventions for Tambek and Tavesh
- Liari vessel tradition name (pending linguistics session)
- Redemption path out of Civis Terranus (deferred to Post-Overtures planning)

---

## About the IP

Dragon's Daughter: Master and Commander is set in the Dragon's Daughter universe, part of the *Code of Ethics* multimedia franchise by PrincessColumbia. The Dragon's Daughter universe (CoE-NT-005) is deliberately structured for maximum creative independence -- it has roots in a wider shared universe but those roots are far enough back in the setting's history to allow the game to stand entirely on its own.

The Satask species was co-created with Rose (Succubus of Eyes).

---

## Contributing

This project is in solo design phase. Contribution guidelines will be established when team assembly begins. If you're interested in the project, watch the repo -- updates will be posted as design work progresses.

See `CONTRIBUTING.md` for more details.

---

## License

Game design documentation and lore in this repository are copyright PrincessColumbia. All rights reserved pending formal license selection.

The game itself, when built, will be released under a FOSS-compatible license. License selection is a future decision point.

---

*"Death is a recoverable system failure, not an ending." -- Tambek cultural thesis*
