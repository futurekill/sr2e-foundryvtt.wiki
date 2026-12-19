# Combat

## Starting a fight
Add the tokens to the **Combat Tracker** and start the combat. Everyone rolls
Initiative; each action costs 10 and the tracker moves to the highest remaining
total. See [[Rolling Dice and Karma Pool]].

Each new Combat Turn is set up by the GM's client (a GM must be connected). Until it finishes, pool dice are
refused with "The Combat Turn is changing"; if that doesn't clear, see [[Troubleshooting]].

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

- **Shots per phase** (p.92, in combat, 0.164.2): a single-shot weapon fires once per Combat Phase; semi-auto and burst
  fire at most twice. **Reset recoil** starts a fresh phase if the GM needs one.
- **Range** (p.88): base target number 4 at short, 5 at medium, 6 at long and 9 at extreme (0.163.2 fixed these;
  they were 4/6/8/10).
- **Bows, crossbows and thrown weapons** (knives, shuriken) are ranged attacks too (p.87, p.96; thrown weapons since
  0.164.0): one shot each, no recoil, ranges by Strength (p.88), and the target's **Impact** armor counts against them
  (guns meet Ballistic). A physical adept with **Missile Parry** can catch them from the damage card.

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
Vehicle tests, ramming, gunnery, rigging and the Vehicle Workshop have their own page: [[Vehicles and Rigging]].
