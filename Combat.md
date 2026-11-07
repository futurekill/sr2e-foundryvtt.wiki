# Combat

## Starting a fight
Add the tokens to the **Combat Tracker** and start the combat. Everyone rolls
Initiative; each action costs 10 and the tracker moves to the highest remaining
total. See [[Rolling Dice and Karma Pool]].

With the world setting **Limit movement in combat** on, a token can't be dragged
further per Combat Phase than its walk or run rate (Quickness, times the metatype's
Running Modifier for running; p.83).

## Picking a target
Hover a token and press **T** (or use its HUD) to target it. Then attack: the
dialog pre-selects the range bracket from the measured distance, fills in a melee
target's Quickness, and warns when the target is beyond extreme range. Target
several tokens for multiple targets or walking fire (p.92–93).

## Ranged attacks
Click the weapon on the Combat tab.

![The attack dialog](images/attack-dialog.jpg)

- **Firing mode:** single shot, semi-auto, burst or full auto. Recoil builds up
  across a turn; **Reset recoil** clears it. Gas vents, bipods and smartguns
  count automatically.
- **Take Aim** (p.82): the *Aim actions* spinner lowers the TN by 1 per action.
- **Called shot:** +4 TN, for a specific location or to get past armour.
- **Barrier:** declare shooting through a barrier; its rating is compared with the
  Power.
- **Visibility** and the other modifiers are in the dialog; the *Quick Reference*
  journals in the *SR2E Player Guides* compendium list them.
- The attack spends ammo. **Reload** reloads from the ammo item the weapon is set
  to use; loaded rounds bring their effects (APDS, gel, explosive, flechette).

The target's owner clicks **Resist** on the damage card.

## Melee
Click a melee weapon (everyone has an Unarmed Strike). The defender gets
**Defend** / **Undefended** buttons. Both roll the combat skill at TN 4 plus the
melee modifiers; ties go to the attacker, net successes stage damage, and a
defender who wins strikes back with their own weapon (p.101–102).

## Grenades, rockets and area weapons
- **Aim at** the targeted token, or **a point on the map**: click the map after
  Attack. Esc cancels with nothing spent (p.96).
- A miss scatters by the Scatter Diagram (p.97).
- The card's **Resolve Blast** button applies the blast to everyone in the radius,
  falling off with distance. **Clear blast areas** removes the templates.
- Smoke grenades darken the scene where they land (world setting *Smoke darkness*).

## Combat sounds
Attacks, spells, blasts, reloads and empty guns play a short sound for everyone at the
table (sr2e 0.104.0+):
- **Guns** sound by class (pistol, SMG, shotgun, rifle, sniper rifle, machine gun,
  cannon, launcher…) and by what was actually fired: a shot, a burst or full auto.
- **Melee, bows, crossbows, thrown weapons**, **grenade blasts and smoke** (when the
  blast resolves) and **one sound per spell category**.
- An **empty gun clicks** for the shooter only.
- Each attack or cast sounds once; Karma rerolls and follow-up cards are silent, and
  whispered or blind rolls stay private.

**Settings:** *Combat sounds* (world, GM) turns them off. Each player's **Environment**
volume slider (Settings → Audio) sets how loud they are. The *Sound: ranged attack* and
*Sound: spellcast* settings replace the built-in gun and spell sounds with your own file.

## Vehicles
A vehicle sheet rolls Handling, Position and Crash Tests (with terrain and Control
Pool), ramming and escape tests, and fires mounted weapons with Gunnery. A rigger
links to a vehicle and toggles **jacked in** for the VCR bonuses. Anti-vehicle
warheads and APDS work against vehicle armour as on p.108.

With the Rigger 2 module, the **Vehicle Workshop** designs a vehicle from scratch by the book's rules (Rigger 2
p.108–146): pick a chassis and a power plant, buy design options, add modifications, set the Mark-Up, and save. The
summary shows the stat line, Cargo/Load left, Design Points (each from its page) and the price as you go. Open it from
the Actors sidebar, a character's Vehicles tab (**Design a vehicle** links the new vehicle to them), or a vehicle's
**Design** tab. See [[How-To Guides|How-To-Guides#design-a-custom-vehicle]].

![The Vehicle Workshop's review step: the stat line, Load used, Design Points and the price](images/workshop-review.png)

The vehicle sheet carries the full Rigger 2 stat line (system 0.142.0): an **off-road Handling** for bikes and cars,
the **stall speed** of fixed-wing aircraft, and under *More* the entry points, fuel, economy, landing/takeoff profile,
setup time, Availability, Street Index and Design Points. **Cargo** and **Load** show what's still **free** once
design options and every installed modification take their share (Rigger 2 p.113, p.115).
