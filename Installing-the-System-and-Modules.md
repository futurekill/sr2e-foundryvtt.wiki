# Installing the System and Modules

## The system
1. In Foundry's setup screen, go to **Game Systems → Install System**.
2. Paste this manifest URL and click **Install**:
   ```
   https://github.com/futurekill/sr2e-foundryvtt/releases/latest/download/system.json
   ```
3. Create a world with the **Shadowrun 2nd Edition** system.

Foundry tells you when an update is out; update from the same screen.

## Sourcebook and adventure modules
Each sourcebook is an optional module with its own repository. Install it from
**Add-on Modules → Install Module** with its manifest URL, which is always:

```
https://github.com/futurekill/<repository>/releases/latest/download/module.json
```

Then enable it in your world under **Game Settings → Manage Modules**.

| Module | Repository | What you get |
|---|---|---|
| The Grimoire | `sr2e-grimoire` | Druid totems, foci, adept powers |
| Street Samurai Catalog | `sr2e-street-samurai-catalog` | Weapons, armor, cyberware, gear |
| Shadowtech | `sr2e-shadowtech` | Bioware, cyberware, drugs and toxins |
| Rigger Black Book | `sr2e-rigger-black-book` | 65+ vehicles and drones |
| Rigger 2 | `sr2e-rigger-2` | Vehicles, mods, vehicle weapons; the Vehicle Workshop's design tables |
| Fields of Fire | `sr2e-fields-of-fire` | Mercenary weapons and gear |
| Shadowrun Companion | `sr2e-shadowrun-companion` | Edges & Flaws, metahuman variants |
| Neo-Anarchists' Guide to Real Life | `sr2e-neo-anarchists` | Street gear, lifestyles, transports |
| Corporate Security Handbook | `sr2e-corporate-security` | Security gear, fat bacteria, personnel |
| Paranormal Animals of Europe | `sr2e-paranormal-animals` | Awakened animals |
| Double Exposure | `sr2e-double-exposure` | Adventure |
| Queen Euphoria | `sr2e-queen-euphoria` | Adventure with battle maps |
| Missions | `sr2e-missions` | Adventures between Double Exposure's runs |

A module that needs a newer system than you have won't enable: update the system
first.

## Importing an adventure
Open the module's **(Adventure)** compendium and click **Import**. That brings in
the scenes, actors and journals together and keeps their links (for example, the
stairs between floors in Queen Euphoria). Dragging single scenes out of the Scenes
pack works too, but links to other scenes only connect when both came in through
the Adventure.

## Recommended modules
None are required.
- **Dice So Nice**: the system adds six Shadowrun dice textures.
- **Token Magic FX**: brief visual effects on targets (setting *Combat FX*).
- **Calendaria**: substance deadlines show as calendar dates and notes, and healing takes game time.
  Current versions need Foundry v14 and the **3ds-atlas** module; 1.0.17 is the last for v13.
- **Quench**: only for running the system's tests.

## Moving to Foundry v14
The system and every sourcebook module run on v13 and v14. A world opened in v14 **can't go back** to v13.
1. Shut Foundry down and copy your whole **user data folder** somewhere safe.
2. Install Foundry v14, then update the system and all modules from the setup screen **before** you open the world.
   With Calendaria, install **3ds-atlas** too.
3. Launch the world and accept the migration. Foundry turns **every module off**: turn them back on under
   **Game Settings → Manage Modules**, including 3ds-atlas.
4. Activate your scene again (the migration deactivates it).

The server log may say `prototypeToken.depth: must be a number` for some actors. It's harmless: Foundry fills in 1.

Phones on v14: see [Playing on a phone](Playing-on-a-Phone#foundry-v14).
