# PokeNexus Trainer Tree Planner

A click-to-plan simulator for the Trainer Tree in the PokeNexus Godot beta (as of client 1.0.53), for min-maxing builds before spending points in game.

## Files

| File | What it is |
|---|---|
| `index.html` | The planner. Self-contained, so it works on GitHub Pages as-is. If `skilltree.json` sits next to it, the page loads that file instead of its built-in copy, so a data update only means replacing the JSON. |
| `skilltree.json` | Full tree: 285 nodes, 316 connections, layout coordinates, bonus caps and keystone exclusions. |
| `skilltree.csv` | The same nodes as a flat table (one row per node, with its neighbours listed). |

## Using the planner

Click a node to take it plus the cheapest path to it, as the game does. Right-click a taken node to refund it; anything that loses its connection to the start is refunded too. Set your trainer level to lock or unlock gated nodes. Search highlights matching nodes. "Copy share link" puts the whole build in a short URL (one bit per node, about 49 characters after the `#`). Older links still open. Any node in an old link that is no longer connected to the start in the current tree is dropped. Three local save slots are also available.

The short links use each node's `linkIndex` in `skilltree.json`. When adding nodes, give them the next unused number and never renumber existing ones, or old links will load the wrong nodes.

## What the data covers

Every node lists its name, branch, type (normal node, keystone or trainer skill), point cost, effect text, trainer level requirement and path cost (cheapest total points from the start). Every path cost the game shows was checked against the connection map, and all of them match.

| Branch | Nodes | | Branch | Nodes |
|---|---|---|---|---|
| Seeker | 56 | | Prospector | 24 |
| Fortune | 41 | | Trainer | 24 |
| Hunter | 32 | | Explorer | 18 |
| Angler | 26 | | Battler | 16 |
| Collector | 26 | | Breeder | 12 |
| Bridge | 10 | | | |

Bridge nodes sit between two neighbouring branches and combine one bonus from each (for example Riverbed gives +3% fishing exp and +3% mining exp).

There are 22 keystones (all need trainer level 30) and 11 trainer skills. Shiny Bond (Seeker) is the one node gated at level 50. Taking every node costs 378 points.

## Bonus caps

Each bonus has a hard cap, stored in `stats[]` in `skilltree.json`. For 1.0.53 every cap was recalculated as the sum of the regular nodes for that bonus. 23 of them are unchanged from caps that were confirmed in game on 1.0.52 and are marked that way. The other 41 are new or changed, so they are unconfirmed and shown with \* in the planner until they're checked in game. "Money from trainer battles" now comes only from keystones (Frugal), so it has no cap.

The caps only limit regular nodes. Keystone bonuses and penalties are added after the cap, so a keystone can take a bonus past its max (confirmed in game on 1.0.52). Lone Wanderer's bonuses only apply when you're not in a party, so any bonus it touches shows two values: in a party and not in a party. Other conditional keystone effects (night only, Safari only and so on) are listed as text and not counted.

## Mutually exclusive keystones

Each keystone's tooltip now lists the keystones it can't be held with. These are stored in `exclusiveGroups`. Only one keystone from each group can be held at a time.

| Group | Keystones |
|---|---|
| Shiny hunting | Pilgrim's Vow, Rare Hunter, Shiny Obsession |
| Party play | Treasure Hunter, Lone Wanderer, Pack Leader |
| Location | Cave Dweller, Night Owl, Safari Ranger |
| Mining | Deep Core, Seismic Sense |
| Collecting | Catch Combo, Collector's Creed |
| Collecting | Catch Combo, Shop Combo |

Collector's Creed and Shop Combo can be held together. Iron Will and Underdogs no longer exclude each other. Patient Angler, Duelist, Iron Will, Underdogs, Frugal, Monotype Specialist, Elite Slayer and Horde Caller list no exclusions.

## Changes from 1.0.52 to 1.0.53

- **New nodes (24).** 10 Bridge nodes: Nursery, Caravan, Trade Routes, Stalker, Naturalist, Tide Pools, Prize Fighter, Sparring Partner, Riverbed and Gem Broker. A new Seeker sub-branch for shop shinies and feathers: Window Shopper, 2 Shop Shiny Chance, Plumage and 2 Feather Drops. A longer Fortune branch: 2 Elite Rewards, Big Game, TM Drops, Scholar, Evolution Stone Drops and Alchemist. A new Collector keystone, Shop Combo.
- **Re-laid-out branches.** The Explorer branch was rearranged (Dig is now 2 points from the start, Night Owl moved to the far end), and Fortune's Big Earner and Lucky Find moved closer to the start.
- **Keystones.** Rare Hunter's penalty is now -10% catch rate (was -15% shiny chance). Pilgrim's Vow's is now -10% money from wild battles (was -15% shiny chance). Patient Angler's is now -10% drop chance on fished Pokemon (was +15% bite wait on other rods). Treasure Hunter is now +25% drop chance / -15% wild money (was +20% / -10%). Lone Wanderer is now +8% money / +4% drop (was +10% / +5%). Frugal no longer reduces Pokemart prices. Night Owl now costs 5 points. Nomad is now a regular 2-point node, -30% Fly, Dig and Regroup cooldowns with no penalty.
- **Bonuses.** Shiny chance now applies to wild and shop Pokemon. The 10 "Double Legendary Tokens" nodes are now "Legendary Token Gain" (+3%), and Pilgrim and Ancient Call give +10% legendary token gain. Habitat Drops dropped from +3% to +1.5%. Trainer Money is now Gym Money. Trainer-money bonuses (Gym Money, Prize Purse, Coach) now apply to gym leaders and the Elite Four. Encore's cooldown is now 3 h (was 4 h).
- **Wording.** Many tooltips were reworded, for example "(every rod but the AFK Rod)" is now "(not the AFK Rod)". The data uses the current in-game text.

## Known gaps

- **Unconfirmed caps.** The 41 recalculated caps marked \* are sums of nodes, not values read in game.
- **Points per level.** The game showed 1 point at trainer level 1. The planner assumes 1 point per level and lets you override it.
- **Penalty order.** Keystone bonuses are confirmed to go past the cap. The planner assumes keystone penalties also apply after the cap.
- **Hidden path costs.** Gated nodes hide their path cost in game, so those values are computed from the graph.
- **Beta data.** Values were read on 2026-11-29 and will change between beta patches.

## How it was captured

The node data was read off the in-game tooltips in the web beta via screen recording, with no access to the game's files. The connections were detected from the lines the game draws between nodes and then validated against the in-game path costs.
