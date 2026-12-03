# GM Tools and Settings

## Macros
These GM-only macros install themselves into the **Macro Directory** and update
with the system. Each previews what it will do and asks first.
- **Award Karma / Award Nuyen**: payouts to the party; leftover nuyen goes to a
  communal pot that a later award can pay out.
- **Team Karma Pool**: deposit, withdraw or set the pool; **Refresh** starts a new encounter (drawn points
  return).
- **Refresh Karma Pool**: every character's Karma Pool and the Team Karma Pool return for the next encounter (p.191).
  Deleting a combat does the same for its combatants.
- **Reset Condition Monitors**.
- **Request a Skill Roll**: asks the selected characters to roll a skill.
- **Consolidate Ammo**: merges a character's duplicate ammo piles (select the token).
- **Repair Stale Implants**: fills in mechanics on implants installed before an
  update added them.
- **Refresh Item Art**: updates item images from the compendiums.

More in [docs/MACROS.md](https://github.com/futurekill/sr2e-foundryvtt/blob/main/docs/MACROS.md).

## Token controls
- **Sunrise / Sunset**: sends every summoned or placed nature spirit away (p.139); spare ones in the sidebar stay.

## NPC Threat Ratings (core p.187)
On an NPC sheet, tick **Roll Threat dice** beside Threat Rating to run that NPC by the Threat Rating rule:

![An NPC sheet with Threat Rating 3 and Roll Threat dice ticked](images/npc-threat-dice.jpg)


- It adds its Threat Rating in dice to **every** test it rolls: skills, attacks, defence, damage and Drain
  resistance, spells. The dice show as their own "Threat" run on the card. They are never spent and never refresh.
- It uses **no standard Dice Pools**: its Combat, Astral and Magic Pools are 0 and no dialog offers them. The sheet's
  Combat Pool line reads "not used — Threat Rating N".
- Threat successes count as **Combat Pool successes for a clean miss** (p.91), and as Astral Pool successes in astral
  combat.
- **Full Defense** is still offered in melee and astral combat. The NPC then rolls its own defence test without its
  Threat dice (see Rulings).
- Threat dice are **not** added to Initiative.

The box is off for every NPC until you tick it, so existing NPCs roll as before. A Threat Rating of 0 with the box
ticked is the same as off. The chargen app's NPC builder exports NPCs with the box ticked when they have a Threat Rating.

## World settings (Game Settings → Configure Settings → Shadowrun 2nd Edition)
The system's settings are grouped under headings (Display, Dice and combat, Effects and sound, Characters and
money, Cyberware and bioware, Magic and spirits, Healing and drugs on the calendar, Matrix, Vehicles). Type in the
Filter box to find one quickly.

| Setting | What it does |
|---|---|
| Rule of Six | 6s reroll and add |
| Auto-calculate Essence | Cyberware lowers Essence |
| Matrix ruleset | Core book or Virtual Realities 2.0 |
| More Metahumans | The optional rule's extra Karma Pool |
| Team Karma | A shared Karma pool |
| Limit movement in combat | Caps drags at the walk/run rate |
| Charge for purchases | Buying charges nuyen automatically |
| Spirit token placement | Where a summoned spirit's token appears |
| Spirits astral by default | New spirit tokens start astral-only |
| Nature spirits depart / sunrise / sunset hours | Automatic departure on world time |
| Smoke darkness | Smoke grenades darken the scene |
| Combat FX | Token Magic FX effects on attacks and spells |
| Substance calendar notes / players see them | Calendaria integration |
| Play Area Background | Image shown when no scene is active |

## Per-player settings
Interface theme, **Theme style**, Shadownet terminal theme, Shadowtalk banter frequency, how dice
sources show on cards, and item-deletion confirmation.

### Theme style
**Colours only** (the default) is the classic look: the theme changes the sheet colours. **Full skin** also gives the
theme its own fonts and restyles the right sidebar, the chat log and the SR2E chat cards (dice, results, Karma
buttons). It works with Default, Street Samurai, Decker, Mage and Rigger; Terminal is already a full skin and ignores
this setting. Foundry's own windows and dialogs, and the phone companion, keep their look.

| Default (Neon Noir) | Street Samurai | Decker |
|---|---|---|
| ![Neon Noir skin](images/skin-neon.jpg) | ![Street Samurai skin](images/skin-chrome.jpg) | ![Decker skin](images/skin-matrix.jpg) |

| Mage | Rigger |
|---|---|
| ![Mage skin](images/skin-arcane.jpg) | ![Rigger skin](images/skin-rigger.jpg) |

## Permissions players need
- **Create New Actors**: for summoning spirits and linking vehicles.
