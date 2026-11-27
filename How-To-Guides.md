# How-To Guides

Step-by-step walkthroughs for features that take a few steps. Page numbers are the
core rulebook's unless noted.

- [Treat a wounded runner](#treat-a-wounded-runner)
- [Design a custom vehicle](#design-a-custom-vehicle)
- [Customize a vehicle](#customize-a-vehicle)
- [Update vehicles to the Rigger 2 Vehicle List](#update-vehicles-to-the-rigger-2-vehicle-list)
- [Run a vehicle chase](#run-a-vehicle-chase)
- [Drive by the Rigger 2 rules](#drive-by-the-rigger-2-rules)
- [Pull, lift, use arms and fly (Rigger 2)](#pull-lift-use-arms-and-fly-rigger-2)
- [Run a drone network (Rigger 2)](#run-a-drone-network-rigger-2)
- [Jam or hack a drone network (Rigger 2)](#jam-or-hack-a-drone-network-rigger-2)
- [Set up a Matrix jackpoint](#set-up-a-matrix-jackpoint)
- [Set up a fat-bacteria zone](#set-up-a-fat-bacteria-zone)
- [Run a ritual](#run-a-ritual)
- [Conjure and use an elemental](#conjure-and-use-an-elemental)
- [Track a character's addiction](#track-a-characters-addiction)
- [Write a program (VR2.0)](#write-a-program-vr20)
- [Hit several IC with an Area attack (VR2.0)](#hit-several-ic-with-an-area-attack-vr20)

---

## Treat a wounded runner
**Goal:** a character with **Biotech** (or a medkit) gives First Aid to another player's runner — or any wounded
character on the scene (p.115).

![Treat: pick the patient, roll Biotech, Apply on the card, and the wound drops a level](images/treat-flow.gif)

![The sheet: Recover is your own healing; Treat… treats someone else; Ask for treatment posts a card](images/treat-buttons.jpg)

**The medic**
1. On your sheet, under the Condition Monitor, click **Treat…**. (Or click **Treat** on a patient's *needs
   treatment* card in chat.)
2. **Pick the patient.** Everyone on the scene with Physical damage is listed, with their wound — no targeting
   needed. Notes under the list say if first aid was already given, if the wound is over an hour old, or if the
   patient is already healing.
3. Set the **conditions** and the **medkit** (your own medkits are offered; without one the TN is +4). With no
   Biotech, a medkit lets you roll its expert system's **3 dice**. Click **Treat**: your Biotech test is rolled.
4. Spend **Karma** on the test now if you want to, then click **Apply** on the treatment card. The GM's client heals
   the patient: you don't need to own their character.

![The treatment dialog](images/treat-dialog.jpg)

![The card before and after Apply](images/treat-applied.jpg)

**A dying patient (Deadly wound)**
- First aid can only **stabilize** (stop the box every 10 minutes). If the test fails, the patient gets a natural
  Body test against 10.
- After a failed attempt, only **professional help** may try again: a medic with a higher Biotech, or the GM ticks
  **Better equipped** (a hospital, a DocWagon™ crew).
- A **trauma patch** in your gear gives the patient another Body test (TN 4 + dermal armor + blood filter).

**The patient**
- **Ask for treatment** posts a card with a **Treat** button for anyone with Biotech or a medkit.
- **Recover** is *your own* healing: natural Body tests to heal a stage, with a doctor or clinic if one is involved.
  A runner's Biotech is not a doctor (p.113).

**Good to know**
- First aid helps a set of injuries once, within the first hour, one level at most. Tick **These are new
  injuries** when the GM agrees it's a new set.
- If the wound changes between the roll and **Apply** (more damage, or another medic got there first), the card
  says **Refused** and nothing changes; spent Karma is not refunded. A medkit or patch it used is given back.
- A medkit's supplies can run out (a 1 on 1D6 after a treatment). Its item sheet shows **Supplies: used up** with
  **Restock**, which uses one **Medkit Supplies** (50¥).
- With the healing clock on, the wound drops a level when the treatment time has passed.

---

## Design a custom vehicle
**Goal:** a rigger (or anyone) designs their own vehicle by Rigger 2's rules (pp.108–146) and gets it on their
character.

![The Workshop: pick the sports car chassis and engine, buy Speed, Acceleration and Load, add drive-by-wire and armor, check the review and create the vehicle](images/workshop.gif)

**GM, once:** turn on the **Rigger 2** module (it brings the design tables and the modifications). To let players
build their own, give them **Create New Actors** in **Settings → Configure Permissions**.

**The designer**
1. **Open the Workshop.** On your character's **Vehicles** tab click **Design a vehicle** (the new vehicle is linked
   to you), or use **Vehicle Workshop** at the top of the Actors sidebar.
2. **Chassis.** Pick a category (bikes, cars, boats, aircraft, drones…), then a chassis. Each card shows its
   Handling, Body, Cargo and Design Points.
3. **Power plant.** Only the engines the book lists for that chassis are offered, grouped by fuel.
4. **Design options.** Buy Speed, Acceleration, Load, Cargo, better Handling, Economy, fuel, Signature, smart
   materials, amenities, engine customization and so on. **max** buys up to the plant's maximum. A + that's greyed
   out has hit a limit (hover the row for the rule).
5. **Modifications.** Search the catalog and click + to add. A row you can't add says why (wrong vehicle, needs
   another mod first…). Set ratings in the Installed table. Mods that change stats (turbocharging, drive-by-wire,
   suspension, armor…) show in the summary. Drive-by-wire asks how to split its one-time +10%.
6. **Price.** Set the Mark-Up (luxury, security, military, unusual features). The price is Design Points × Mark-Up
   × 100¥.
7. **Review**, name it at the top, and click **Create vehicle**.

**Good to know**
- Anything wrong with the design (over the Load, over a maximum, a mod that doesn't fit) is listed in red in the
  summary, and the vehicle can't be saved until it's fixed.
- To change a design later, open the vehicle's **Design** tab → **Open the Workshop**. Mods added on the sheet after
  the vehicle was built are *customizations*: they take space but cost no Design Points, and the Workshop leaves them
  alone.
- Redesigning a vehicle that wasn't built in the Workshop (one from a compendium) asks first and shows what changes.

---

## Customize a vehicle
**Goal:** fit a turbocharger, armor, sensors or anything else to a vehicle that already exists, by the customization
rules (Rigger 2 pp.118–146).

![Buying turbocharging, testing the installation and finishing it: Speed 210 → 225](images/customize-vehicle.gif)

**GM, once:** turn on the **Rigger 2** module. For a production vehicle, check its **Fuel type** (under More): engine
modifications need it. For engine customization on a production vehicle, enter its **power plant cost** there too.

**The player**
1. **Open Customize** on the vehicle's sheet (Modifications header).
2. **Pick the modification.** Each row shows the parts price (with the Street Index), Availability, the Installation
   Test (skill and Target Number), the base time and the room it takes. A row you can't buy says why. Set the levels
   (or the rating) and **Paid by**, then **Buy**.
3. **Wait for the GM's client** to approve it (it checks the vehicle as it is right now). Your character pays; the
   parts appear on the vehicle as *parts bought*.
4. **Test.** On the vehicle's sheet, **Test** on that row: pick who does the work and roll. The card gives the time:
   base time ÷ successes.
5. **Finish** when that time has passed in play: the modification works from now on.

**Good to know**
- Levels are fixed while a modification is being installed; the GM can change them (the test is then needed again).
- A test that fails keeps the parts; try again.
- Removing a bought modification can't be undone (no refund unless the GM gives one).

---


## Update vehicles to the Rigger 2 Vehicle List
**Goal:** give vehicles already in your world the Rigger 2 Vehicle List stats (Rigger 2 pp.148–166), which supersede
the core book's and the other sourcebooks' while the Rigger 2 module is on.

![The Rigger 2 stats window: each vehicle with the stats and factory equipment that would change](images/vehicle-list-update.png)

**New imports need nothing:** with Rigger 2 on, a vehicle dragged in from any compendium the list covers already
gets the list's stats and its factory equipment (and any weapon the book includes).

**The GM**
1. **Open the window:** Actors sidebar → **Rigger 2 stats**.
2. **Check each row:** every vehicle (unlinked tokens too) with the stats that would change and the factory equipment
   that would be added or marked. Rows matched only by name, or with an older item at another rating, start
   unticked: check them, and for the older item pick *adopt it* or *keep it as aftermarket*.
3. **Update the ticked vehicles.** Anything edited since the window opened is skipped; open it again to review.

**Good to know**
- Designed vehicles (Workshop or the old Design tab) and bought customizations are never changed.
- A world copy you duplicated keeps its own stats; only the window changes vehicles already in the world.

## Run a vehicle chase
**Goal:** a Combat Turn of vehicle combat by the core rules (pp.105–109): who's where, who shoots, who crashes.

![The Vehicles tab: the vehicle under control, with Test, Ram, Escape, Hit and Command](images/vehicle-chase.png)

**Each driver, once**
1. **Vehicles tab → Control** on the vehicle you drive. Riggers also toggle **Jacked In**.

**Every Combat Turn**
1. **Position Test:** Test → Position Test, pick the terrain, add Control Pool dice if you have them (they stay
   spent for the turn). Decide your intention in secret; the card lists what your successes buy for each.
2. **Shoot:** gunners fire as usual; the attack dialog adds the Moving Target modifier from the two speeds.
3. **Crash Tests:** when a card says *Crash Test required*, the driver clicks it (the GM, for an NPC driver).
   Failing crashes the vehicle; everyone aboard clicks **Resist (occupant)** on the crash card.
4. **Escape:** the pursuer clicks **Escape** and picks the two Position Test cards; no success = the quarry escapes.

**Ramming** (within a metre): **Ram**, then the other driver clicks **Resist ram**; the loser makes a Crash Test.
**Hitting something:** **Hit**, with the speed and the barrier's rating.

**Good to know**
- Out of combat, the Handling Test uses the Vehicle Operation Table instead (p.183), including the rigger's −2 per
  rig level.
- A vehicle destroyed by gunfire or spells crashes by itself.

## Run a Rigger 2 chase
**Goal:** a vehicle chase by *Rigger 2* (pp.41–49): speeds, distances, Maneuver Scores and who can act when.

![The Chase window: two cars, their Maneuver Scores, the action buttons and the pursuit](images/vehicle-r2-chase.png)

**The GM, before the first Combat Turn**
1. Settings → Vehicle ruleset → **Rigger 2**. Make a combat as usual.
2. Combat tracker → **Chase** → **Set up a chase**. **Add** each vehicle with its driver, speed and terrain, and each
   pedestrian. **Pursuit:** who chases whom, and how far apart. Tick passengers in each vehicle's **Aboard** list.
3. Players tell you their starting speeds; you set the NPCs'. Then **Begin Combat**.

**Every Combat Turn**
1. Each driver: **Driver Points**, adding any Control Pool dice. The Maneuver Score appears.
2. On your action: **Accelerate**, **Brake**, **Position**, **Stop at…** or **Hide** — the dialog shows the dice and
   the TN with every modifier. Use Karma if you like, then **Apply to the chase** on the card.
3. Passengers shoot and cast as usual, but only in Combat Phases up to the vehicle's Driver Points.
4. Lost them? Anyone aboard the pursuer clicks **Relocate** on the pursuit row.
5. **Next Turn** as usual: distances change and pools refresh on their own.

**Good to know**
- A sports car is quicker in a chase than a van: set each vehicle's **Class** on its sheet if the design doesn't say.
- Above the Speed Rating the row turns orange: 1 Stress each turn you stay there.
- **Ram** is on the pursuit row: close in (within your Acceleration) or change speed by twice the distance first.
- Took a Serious hit? Click **Crash Test** on the card, then **Apply the result**. If you crash, resist for the vehicle,
  then everyone aboard clicks their own **Resist** on the crash card (and says whether they wore a seat belt).

## Use a vehicle's sensors (Rigger 2)
**Goal:** spot and lock on to a target with a vehicle's sensors, and jam or be jammed (*Rigger 2* pp.27–32).

![The Sensors panel and a Sensor Test card](images/vehicle-r2-sensors.png)

1. On the vehicle's sheet (Rigger 2 panel) click **Sensors**.
2. Target the token you want to find, then **Sensor Test**. Tick the conditions that apply and **Roll**. The card says
   what you found; any success locks on until you lose contact.
3. Out of range? The panel shows each transmitter's range. Tick the conditions around you (urban, high elevation…)
   and **Apply**; ask the GM for a Flux boost if the vehicle has an Electronics Port or amplifiers.
4. Being jammed? Switch on your **ECCM** (a Simple Action) before the next Sensor Test. Jamming them? Switch on your
   **ECM**: anyone whose sensors are inside its range sees your vehicle as harder to spot.
5. Want sharper eyes? **Customize** → buy a **Sensor Upgrade** (magnification, thermographic, flare compensation…).

## Fire missiles and indirect fire (Rigger 2)
**Goal:** launch a guided missile, and call it in on a spotter's lock (*Rigger 2* pp.56–61).

![The attack dialog's Rigger 2 gunnery section, and a missile's Phase 0 card](images/vehicle-r2-gunnery.png)

1. Lock on first: the vehicle's **Sensors → Sensor Test** against the targeted token.
2. Fire the missile weapon (or launcher) as usual. On the attack dialog's **Tactics** tab pick **Launch missile —
   continuous lock** (stay on it: no other targets, +2 on Driving Tests) or **fire-and-forget**, then **Attack**.
3. Keep playing the Turn. When the GM ends it, each missile posts a **Phase 0** card: the gunner clicks **Missile
   Attack Test** and resolves damage as usual. The next Turn starts once every missile has struck.
4. **Indirect:** the spotter targets the enemy and clicks 🎯 (Combat tab, or the Sensors panel for a vehicle), picks
   the missile and rolls. The firer then picks **Launch missile — indirect** and that spotter's lock. If the spotter
   loses the target, use the card's **Area-effect attack** button: pick the device and range, roll, and the card gives
   the scatter.

## Drive by the Rigger 2 rules
**Goal:** Driving Tests, Stress and repairs by *Rigger 2* (pp.20–26) instead of the core vehicle chapter.

![The vehicle sheet's Rigger 2 panel, and a resolved Driving Test that hit the Stress Rule of One](images/vehicle-r2-drive.png)

**The GM, once**
1. **Game Settings → Configure Settings → Shadowrun 2E → Vehicle ruleset: Rigger 2.** Every client reloads.
   Vehicle combat (Position, Crash, Ram) stays the core rules for now, labelled "core".

**Driving**
1. **Vehicles tab → Drive** on the vehicle. Pick the control mode (manual, datajack −1, rigged −2 per rig level) and
   tick the Driving Test Modifiers that apply. The vehicle's Autonav adds dice; riggers can add Control Pool.
2. **Push it** for extra dice if you must: 2 Stress per die, at most the vehicle's Body in Stress.
3. Spend any Karma on the roll, then click **Resolve** on the card. A failed test gets the GM's Stress Test; as many
   1s as your skill adds 1D6 Stress; a system failure asks for a Crash Test.
4. A drone nobody is rigging drives itself: **Drive (Pilot)** on the drone's sheet.

**Wear and repair** (vehicle sheet, Rigger 2 panel)
- **Exceed speed:** +1 Stress for going past the Speed Rating (at most ×1.5).
- **Stress Test** (GM): 2D6 against Stress whenever the vehicle runs.
- **Overhaul:** in a Vehicle Facility, Build/Repair against Stress + 4; every 2 successes remove 1 Stress (never below 1).
- **Repair:** click it once per step: quote (TN boxes + 2, parts 5% of the vehicle's cost a box), parts arrive, the
  Build/Repair Test sets the hours, then **Finish** (or take it back mid-repair and resume later).

**Good to know**
- Engine customizations can fail (p.120, both rulesets): the GM gets a secret check when one is finished or added in
  the Workshop, and a failure adds permanent Stress. Only **Factory engine** (GM) removes it. Engines customized
  before 0.147.0: the GM clicks **Check engine** once.
- The Whiz Kid example on p.21 prints TN 8, but its rows add up to 7; the system uses the table.

## Pull, lift, use arms and fly (Rigger 2)
**Goal:** *Rigger 2*'s special vehicle operations (pp.33–36) from the vehicle sheet's Rigger 2 panel.

![The Rigger 2 panel of a drone with mechanical arms: its arm Strength, and the Pull / lift, Arm Test, Arm skill and Arm melee buttons](images/vehicle-r2-special-ops.png)

**Pull or lift a load**
1. **Pull / lift**: enter the weight (and the Load of any other vehicles pulling with it), the conditions, how stuck it
   is (the GM's +1 to +4), rollers and bracing. Within the Load Rating no test is needed; up to twice it, the vehicle
   rolls its Body (you can push for Stress dice).
2. Over the Load Rating it moves at half or a quarter of its Speed and takes Stress every hour or minute, even if the
   test failed: click **+1 Stress** on the card each time. Over 1.5 × Load it also rolls Body (4) once, or takes 1 Stress.

**Mechanical arms**
1. **Arm Test** for anything the arm does: the controller's Quickness (a rigger may add Control Pool up to Quickness;
   a drone on its own uses its Pilot) against the vehicle's Handling; the GM may raise or lower it.
2. **Arm skill** for a skill used through the arm (defusing a bomb with Demolitions): the skill's TN + 1 per Handling
   point above 3.
3. **Arm melee**: the controlling character attacks with the arm's Strength (Body × Body, plus Strength bought for it)
   through the usual melee dialog, +1 TN per Handling point above 3.

**Fly**
1. **Takeoff / landing** shows the runway it needs. From an irregular surface, in bad weather or under fire, choose the
   takeoff or landing test: a Driving Test at TN 3 (takeoff) or 4 (landing) plus the modifiers you tick. A rough
   surface also opens a 6L damage resistance for the aircraft.

**Good to know**
- A vehicle on legs walks and runs by the character rules (the sheet shows both speeds) and can't join a chase.
- A hovercraft's Driving Test refuses a significant slope and shows the hovercraft terrain table; its crash damage
  never goes past Serious.
- For a monorail or train, the GM ticks **Rail vehicle**: its Driving Test is speeding up or slowing down to throw off
  an attacker.

## Run a drone network (Rigger 2)
**Goal:** a rigger controls several drones through a remote-control deck — commanding them from the captain's chair,
jumping into one, and running a group with BattleTac IVIS (Rigger 2 pp.62–67). Needs the Rigger 2 vehicle ruleset.

![The deck panel: connected, jumped into the Roto-Drone as primary, the Doberman holding a standing order; drones affiliated during a running combat sit out that Turn (Rigger 2 p.64)](images/rc-deck-panel.png)

**Set up**
1. Give the rigger an RC deck (Rigger 2 module) and link the drones on the **Vehicles** tab.
2. Open the deck's panel from the Vehicles tab. Pick each drone and click **Subscribe**, then **Affiliate** (a Simple
   Action each; at most the deck's Rating at once).
3. Click **Connect**. Your drones are now in the **captain's chair**.

**Run it**
- **Command** a drone: describe the order; the GM rates it (Skill Success Table); the drone rolls its Comprehension
  Test. The successes show as its standing order.
- **Group command**: tick the drones and give one order. With an IVIS master unit on the deck (and receivers in the
  drones) you roll the IVIS Test first (pick Vehicle Tactics, or a Tactics / Military Theory default at a higher TN)
  and split its successes between the test and the group's IVIS Pool.
- **Jump in** (jacked in, with a VCR) to drive one drone rigged with your pools; **Return to the captain's chair** to
  leave it. Your other drones become secondaries meanwhile.
- **Fire a drone's weapon** from its sheet: the primary uses your Gunnery; any other drone rolls its Pilot.

*Tips*
- In a chase, add the drone without a driver: you act for it.
- A deck installed in a vehicle can be **Hardwired** to it from the panel.
- Deleting a connected deck dumps you: resist the Stun and roll Willpower from the card.
- More in [[Vehicles and Rigging]].

## Jam or hack a drone network (Rigger 2)
**Goal:** a rigger listens in on, confuses or jams another rigger's drone network, and the other rigger fights back
(Rigger 2 pp.68–72). Both need a connected remote-control deck; jamming also needs an ECM suite on a vehicle.

![Electronic warfare: the target deck (left) lists the intruder's boxes per channel with Regenerate; the intruder's deck (right) shows the intercepted channels with Read, MIJI and Intercept](images/rc-ew-panels.png)

**Attack**
1. Open your deck's panel. Under **Electronic warfare → Other networks** pick their network. If it shows a lock, click
   **Break encryption** first.
2. Click **Intercept**, tick the channels you want and roll. Each success is one channel; the GM chooses any you
   didn't name.
3. **Read** a channel to learn its traffic — the system channel reports one drone you pick: position, heading,
   ammunition and damage (they may notice and switch frequencies) — or click **MIJI…** and pick an
   attack and a channel: meaconing, intrusion or jamming. Roll your Flux; the defender gets a Resist card.

**Defend**
1. Click **Resist** on the card and roll your deck's Flux. The result card shows the boxes.
2. On your panel, **Regenerate** a channel against one intruder, **Block** a bogus object, and **Reconnect** a lost
   carrier once at least one box is clear.

**Take their whole network (interference, p.72)**

![An interference contest: the target deck (left) shows the intruder's 7 boxes on its system channel; the intruder's deck (right) lists the contest with both sides' boxes and an Interfere button](images/rc-contest-panels.png)

1. With a protocol emulation module and their **system** channel intercepted, click **Interfere** beside MIJI…; roll
   your deck's Flux. They roll a **Resist** card.
2. The loser of each exchange takes the net successes as boxes on its own system channel. The **Interference contest**
   row on both panels shows the count; either side clicks **Interfere** for the next exchange.
3. At 10 boxes (or if they disconnect while you stay) their network is yours: their drones obey you, starting from the
   captain's chair. Disconnect it to give it back.

**Good to know:** the degradation applies to the tests the book names — your drones' own tests (meaconing), commands
and IVIS (command jamming), and everything you do while remotely rigged into a jammed drone (simsense jamming).

## Play a rigger by the Rigger 2 rules
**Goal:** a rigger whose Control Pool, defaulting, decking and Edges and Flaws follow *Rigger 2* (pp.12–19).

![A rigger's Vehicles tab under Rigger 2: VCR 3 with move-by-wire 1 gives Control Pool 9, with the VCR switch, decker datajack and Vertigo toggles](images/rigger-r2-vehicles-tab.png)

**Set up the character**
1. Install the **Vehicle Control Rig** cyberware. Want to switch it off for decking? Tick **Reflex Trigger** on the
   VCR item *before* installing it (+13,000¥, +0.2 Essence).
2. A second, decker datajack? Tick **Decker datajack** on the Vehicles tab.
3. Drag the rigger's Edges and Flaws from the Rigger 2 module (Vehicle Empathy, Simsense Vertigo…) onto the sheet.

**In play**
- **Vehicles tab:** the Control Pool already counts natural Quickness and any move-by-wire.
- **Drive** in *Rigged* mode: a missing vehicle skill defaults at half cost; Vehicle Empathy has its own checkbox.
- **Decking:** jack into the Matrix with the rig on and every test shows "+1 rigger decking"; tick **VCR switched
  off** to avoid it (no rig until you switch it back).
- **Simsense Vertigo:** tick **Using simsense** for a display link or simrig; rigging, decking and smartlinked shots
  count by themselves.
- **Gremlins:** the GM clicks the dice icon on the Flaw when the character picks up a gadget.

**Good to know**
- An encephalon runs a vehicle activesoft without skillwires, but only for rigged tests.
- Installations needing two Build/Repair skills keep the test that passed; roll again for the other at +1.

## Pay your vehicles' upkeep (Rigger 2)
**Goal:** the monthly maintenance overhead from *Rigger 2* p.18–19.

![The overhead dialog: each linked vehicle's due and missed months, Restore on a paid missed month, the Lifestyle credit and Good Karma](images/vehicle-overhead.png)

**The GM, when a month of game time has passed**
1. **Actors sidebar → Month ends** → confirm. Every vehicle linked to a character gets its bill for the month.

**Each player**
1. **Vehicles tab → Overhead.** Tick the months to pay. Leave **Use the Lifestyle credit** on (Middle 200¥, High
   1,500¥, Luxury 3,000¥ a month), and add Good Karma if you like (500¥ a point). **Pay.**
2. Skipped a month? It's **missed** once the next month ends, and the vehicle takes 1 Stress. Pay it together with the
   current month, then click **Restore** on it: 1 Good Karma and a Vehicle B/R (4) Test win the Stress Point back.

**Good to know**
- The bill is 1% of the vehicle's value plus 10¥ per Stress Point it took that month: drive gently.
- A payment stuck halfway (a disconnect) shows **Release** on its month; the GM's client settles any payment that was
  already charged.

## Set up a Matrix jackpoint
**Goal:** the decker walks up to a terminal on the map, jacks in, and only their screen
moves to a Matrix map. Everyone else stays in meat space.

![The decker walks to the desk terminal, opens the token HUD, clicks Jack in, and their view moves to the Matrix scene](images/jackpoint-jack-in.gif)

**GM, once per location**
1. **Make the Matrix scene.** A new scene with the host's map (any image works; a dark
   scene with a coloured grid is fine). Give the players **Limited** or **Observer**
   permission on it, or their view can't follow. Draw a **Region** where personas arrive
   (the "entry area"). No behaviour is needed on it. Make it big enough for the whole
   team: each persona goes on its own free square inside it.
2. **Mark the jackpoint.** On the real scene, draw a Region over the terminal or data
   port, where the decker will stand. In its config, **Behaviors → +** and pick
   **Matrix jackpoint**, then fill in:
   - **Entry area on the Matrix scene**: drag the entry Region from step 1 onto the
     field (or paste its UUID).
   - **What it is** (optional): the text on the Jack in button, e.g. "Strice
     mainframe port".
   - **Host** (optional): the Host actor the decker is most likely working against.
   - **Trace modifier (VR2.0)** (optional): added to the decker's Trace Factor here
     (Virtual Realities 2.0 p.28).

   When you save, the system warns you if the entry area is missing or no player can
   see the Matrix scene.

   ![The Matrix jackpoint behaviour, pointing at the entry Region on the Matrix scene](images/jackpoint-config.jpg)
3. **Personas: nothing to do.** When a decker jacks in, their persona token appears in
   the entry area (your client makes it, so you need to be logged in — if you weren't,
   it appears the moment you are). When they jack out it's removed.
   - *Want a permanent one instead?* Drag the decker onto the Matrix scene, right-click
     the token and click the **astronaut** button (**Matrix persona**). A hand-placed
     persona is used instead of a new one and stays between runs, dimmed while nobody
     is jacked in.
   - *Like the one that appeared?* Right-click it and click the **pin** button (**Keep
     this persona**): it becomes hand-placed and stays.
   - Anything on the entry area that reacts to a token entering (a Pause Game, a
     Teleport, a script) runs when a persona appears there, so you can use it as an
     alert.

**At the table**
1. The decker moves their token into the jackpoint Region.
2. They right-click their token: the HUD now has a **network-port** button, **Jack in: (what
   it is)**. If it's greyed out, hover it for the reason (no working cyberdeck, not
   standing in the Region, …).
3. They click it. Matrix mode goes on, a chat line says where they jacked in, their
   persona appears in the entry area, and only that player's screen switches to the
   Matrix scene, centred on it.

   ![Jack in: the persona appears on the Matrix scene; Jack out: it's gone and the view is back in the office](images/persona-tokens.gif)
4. Their body stays on the map with a **cyan outline**, so everyone can see who is
   jacked in (and vulnerable).

   ![The body left behind at the desk, outlined in cyan](images/jackpoint-body.jpg)
5. To come back: **Jack out** (the plug with an ✕, where the Jack in button was) on the persona or the body. Dump
   shock, or the GM turning off Matrix mode on the sheet, also brings them back.

   ![A hand-placed persona's token HUD: the GM's Matrix persona marker and the Jack out button](images/jackpoint-persona-hud.jpg)

*Tips*
- Player characters with linked tokens only. For an NPC decker, use the Matrix mode
  toggle on its sheet.
- The sheet's own **Jack In** button never moves anyone's view: it's for tables that
  don't use Matrix maps.
- A player can only follow one jacked-in character per browser window. A reload while
  jacked in puts them straight back on the Matrix scene.
- **The persona's look:** the decker can pick a **Matrix icon** in the Persona box on
  their Matrix tab; blank uses their token image.

  ![The Matrix icon field](images/matrix-icon.jpg)
- Deleting the jackpoint, its Region, the entry area or the Matrix scene ends any live
  session there. Pointing the jackpoint at a different entry area mid-run doesn't move a
  persona that's already in.
- Deleting a persona that appeared on its own while the decker is in just brings a new
  one: jack them out to remove it.
- More in [[The Matrix]].

---

## Set up a fat-bacteria zone
**Goal:** a corp facility has fat bacteria (FAB) in its walls and air. Astral intruders
slow to a crawl inside, assensing from inside is harder, and with FAB-UV the guards can
light it up and *see* a projecting mage (Corporate Security Handbook p.103).

**GM, once per facility**
1. On the scene, draw a **Region** over the FAB-filled space (a room, a vault, the
   whole floor).
2. In its config, **Behaviors → +** and pick **Fat bacteria zone**. Choose the
   **Strain**:
   - **FAB-1**: restricts astral movement only.
   - **FAB-UV (glows under UV)**: also reveals astral intruders when the UV lights are on.
3. Optional: set the Region's **Visibility** to *Always* if the players should see the
   zone drawn on the map (by default only the GM sees Regions, on the Regions layer).
4. If the FAB is also in the walls, give those walls **Astral barrier → Fat bacteria**
   in their wall config: they then stop astral forms like a living wall
   ([[Astral Space]]).

![The Fat bacteria zone behaviour: strain, UV lights, and the search button](images/fab-config.jpg)

**What it does on its own**
- **Movement:** an astral form inside the zone is held to normal astral speed. Outside,
  a projecting magician can switch on **fast astral movement** from the form's token
  HUD (the ⏩ button): Magic in kilometres per action, but they can't assense or see
  detail. The speed caps are enforced in combat when *Limit movement in combat* is on
  (Game Settings).
- **Assensing:** the **eye** button on an astrally active token's HUD rolls Assense
  (Sorcery or Conjuring, p.146). From inside the zone it takes **+4** to the TN, shown
  on the roll.
- Spellcasting and astral combat are not affected (the book).

![An astral form moving into the zone; its HUD shows Assense (+4 inside) and fast astral movement](images/fab-astral-form.gif)

**Lighting it up (FAB-UV only)**
1. When the guards hit the UV, open the behaviour (Region config → the behaviour's
   gear) and tick **UV lights on**. Save.
2. Select the guards doing the search (mundane tokens with an actor). Then click
   **Search for astral intruders (selected tokens search)** at the bottom of the
   behaviour's config.
3. In the dialog, pick who rolls (the others lower the TN) and tick any intruder that
   knows it's being searched for: an aware intruder rolls Stealth against it.
4. The roll: **Perception (Intelligence), TN 6, +1 per 50 m² of zone, −1 per two
   searchers**. The result goes to the GM in chat. Each intruder spotted becomes
   **visible to everyone** while it stays in the lit zone. Attacks against it are at
   +4, −1 per success beyond the first.

![The GM selects the guard, runs the search, and the spotted intruder shows up in the GM's chat](images/fab-uv-search.gif)

![A player's view of the same zone before and after a successful search](images/fab-uv-reveal.jpg)

*Tips*
- The reveal ends as soon as the intruder leaves the zone, the UV goes off, or the
  behaviour is disabled. Coming back in, or relighting, needs a new search.
- Astral tokens of **friendly** disposition, and ones a player owns, are always
  visible to that player. Give an intruder **hostile** or **neutral** disposition, or
  the players will see it before anyone searches.
- An unlinked NPC mage on the astral plane: mark its token **astral-only** from the
  token HUD (the crossed-out eye button) so mundane viewers can't see it.

---

## Run a ritual
**Goal:** a magician (and anyone who knows the same spell) casts a non-combat spell by
ritual sorcery (p.133–137). The GM runs it; players roll when asked.

![The ritual worksheet](images/ritual-start.jpg)

1. **Open the worksheet.** On the leader's **Magic** tab, the GM clicks the ritual
   button (the circle of nodes) on the spell's row. Combat spells don't have one.
2. **Fill it in.**
   - **Force** and the **leader's Magic Pool dice**.
   - **Members**: every other character who knows the spell is listed. Tick the ones
     taking part and set their pool dice. Pick an **astral guide** if one is used.
   - **Subject**: a targeted character, a specific place or object, or (area spells)
     an area you click on the map. Name it.
   - Tick **Target in sight or astrally observed** if no material link is needed
     (p.136), and the **lodge / circle** box if one rated at least the Force is ready.
   - The **materials** cost is shown: it's spent whatever happens.
3. **Start.** The system checks the book's requirements and whispers the GM a ritual
   card. Everything from here is on that card, so the ritual can always be resumed
   from chat.
4. **Pay for materials.** **Charge materials** takes the nuyen from the leader;
   **Materials supplied** if they're already on hand.
5. **Material link** (skipped if the target is in sight). The test is rolled; players
   may spend Karma on it. Then **Finalise link**.
6. **Sending.** Roll, then **Finalise sending**. Each stage records the time it took.
   The GM advances world time.
7. **Determine the effect.** Choose how many Ritual Magic Pool dice to use and the TN,
   roll, then **Finalise effect**. **Publish the effect** posts the result (resist
   cards, healing, an area).
8. **Sustaining** (sustained spells): **Sustaining** asks how. Not at all, with leftover
   pool dice (dice × the leader's Magic in hours), by an elemental (Force days), or with
   the team locked in (+2 to every member's Drain test).
9. **Drain.** Every member gets a **Resist Drain** button on the card. Each rolls,
   then **Finalise** applies their damage.

*If something goes wrong:* **Withdraw a member**, **Guide driven off** and
**Terminate** are on the card during the link, sending and effect stages. A stage with
no successes aborts the ritual, and everyone still resists Drain (p.135).

---

## Conjure and use an elemental
**Goal:** a hermetic mage summons an elemental (p.140–142) and uses its services.

1. **Summon.** On the Magic tab, click **Summon Elemental**. Pick the element and the
   Force. The rite's materials cost 1,000¥ × Force and are used up whether or not it
   works (untick **Pay materials** if the GM supplies them). Roll Conjuring, then resist the
   Charisma-based Drain.
   - Players need the GM to give them **Create New Actors** (Game Settings → Configure
     Permissions), or the summon stops before anything is rolled.
2. **It arrives away.** The bound elemental is listed under **Spirits** with its
   services, but it has no token yet.
3. **Call it.** Open the elemental's sheet and click **Call**. It appears on the map
   and its 24-hour clock starts.
4. **Use it.**
   - **Fight for me**: one service for the whole fight. **Stand down** when it's over.
   - **Aid Sorcery**: when casting a spell of its element's category, the cast dialog
     has an **Aid Sorcery** section. Choose the elemental and how many of its dice go
     to the spell test and to Drain. Each die lowers its Force; starting the aid costs
     a service.
   - **Aid Study**: the Learn a spell dialog offers its Force in dice, once per spell
     (1 service).
   - **Sustain a spell**: on a sustained spell's row, click the hand icon. The
     elemental holds it (1 service), you lose the +2 TN, and it burns one point of
     Force per Combat Turn. Take the spell back (same icon) before its Force runs out,
     or the spell ends.
5. **Days.** Each full day it's present costs a service: **Charge day(s)** when the
   sheet says it's owed.
6. **Send away** returns it to astral space, on call. **Re-call (1 service)** brings it
   back at full Force. When the last service is spent, it departs.

See [[Spirits and Conjuring]] for nature spirits and banishing.

---

## Track a character's addiction
**Goal:** the Shadowtech drug rules (p.85–88) run themselves on game time.
Needs the **Shadowtech** module.

![The Substances section](images/substances.jpg)

1. **Take a dose.** On the Gear tab, the syringe on the drug's row uses one dose: it
   rolls the duration and applies the effects. **Active drugs** shows the time left.
2. **Addiction and Tolerance tests.** When the effect ends, a card offers the tests.
   The player rolls them from the card.
3. **Watch the Substances section.** It lists each drug: doses taken, current
   Addiction and Tolerance (the printed values in brackets), whether the character is
   addicted (Physical, Mental or both), and when the next dose is due.
4. **Advance time.** The section follows the GM's world clock. Advancing time in
   Foundry (or with Calendaria) makes doses come due, withdrawal start, and boxes or
   Essence go. "Substance time waits for a GM to connect" means no GM is online.
5. **Hold out longer** (player, the hourglass): Body (physical) or Willpower (mental)
   against Addiction, once per dose.
6. **Recovery** (GM): the walking figure starts recovery, Willpower vs Addiction +1
   (mental), +3 (physical) or +4 (both). One substance at a time. **Cleansing therapy**
   (the hand) clears physical addiction and returns lost boxes. **Gene cleansing**
   (DNA icon) clears immunity.
7. **Corrections.** The pencil records a hand correction. Nothing is deleted.

**A character who was already a user:** the GM gives them the drug item, then clicks
**Import history** in the Substances header. Enter the doses taken so far, any boxes or
Essence already lost, the hours since the last dose, and whether they're addicted now.
Leave Addiction and Tolerance blank to have them worked out from the doses.

More in [[Gear, Buying and Drugs]].

---

## Write a program (VR2.0)
**Goal:** a decker writes their own utility, with options, and logs the days of work until it's done
(Virtual Realities 2.0 pp.100–104).

![The decker clicks Write a new program, sets the design, rolls the programming test, and logs days of work until the program is written](images/programming.gif)

**GM, once:** in **Settings → Configure Settings → SR2E**, set **Matrix ruleset** to *Virtual Realities 2.0*.
For the options, also tick **VR2.0 utility options**. Everyone's client reloads.

**The decker**
1. **Start a project.** On the Matrix tab, click the code button on the **Programs** header (**Write a new
   program**). A "New program" opens; it shows as *unwritten* until it's done.
2. **Design it.** Name it after the utility (Attack, Browse, Armor…), set its **Rating**, and for an attack its
   **Damage Level**. With utility options on, **+ Add option** adds options. One the utility can't take is struck
   through with the reason. The sheet shows the size and design size, and the price.
3. **Roll the test.** Click the code button on the program's row. Tick any team members, then **Roll**: Computer
   against the program's rating. The card shows the base time ÷ your successes. You can still spend Karma on it.
4. **Log the work.** Click the code button again for each stretch of work: days worked, and your tools (or each
   team member's bonus). The first log locks the test's successes. The row shows *writing 4/10d*.
5. **Done.** When the days reach the period, the program is written and works like any other.

**Good to know**
- The design is locked while it's being written. The ⊘ button abandons the work.
- A program that fails its test (no successes) or is abandoned stays unwritten. Roll again to retry.
- Black Hammer and Killjoy can't be written above half your Computer (rounded up). A team writes one point higher
  than its best member, with at most half that member's Computer in members.

---

## Upgrade a program (VR2.0)
**Goal:** a decker raises a program's rating, or adds options to it, without losing the version they have
(Virtual Realities 2.0 p.107).

![The decker clicks the up arrow on Browse, sets the new rating, rolls the test, and logs days until the upgrade is applied](images/upgrade.gif)

**Needs:** the Matrix ruleset on *Virtual Realities 2.0* (GM settings); for options, **VR2.0 utility options** too.
The program must have its source code: not ticked **Object code only**, or written by the decker.

**The decker**
1. **Upgrade.** Click the **↑** button on the program's row. Set the **new rating** and tick any options to add
   (rated ones take a rating; Limit takes its target), then **Next**.
2. **Roll the test.** Tick any team members, then **Roll**: Computer against the **new** rating. The base time is
   the new version's less the current one's, ÷ your successes.
3. **Log the work** with the code button, as for writing. The row shows *upgrading to 4 3/5d*. The program still
   works at its old rating meanwhile, and its design is locked.
4. **Done.** When the days reach the period, the new version replaces the old one (the GM's client writes it). If the
   row says *upgrade done: applying* for long, click **↑** again to resend it.

**Good to know**
- No money moves: you programmed it. A loaded program counts as new object code.
- Adding Limit makes the design smaller, so there's no base time: it's done on the test.
- Command sets and frame cores can't be upgraded. The ⊘ button abandons an upgrade; the old version stays.

---

## Hit several IC with an Area attack (VR2.0)
**Goal:** one Attack Test that hits more than one icon (Virtual Realities 2.0 p.103).

![The decker targets two IC, ticks the second one in the attack dialog and attacks; each IC then resists its own card](images/area-attack.gif)

**Needs:** the Matrix ruleset on *Virtual Realities 2.0* and **VR2.0 utility options** ticked (GM settings), and an
attack utility with the **Area** option. Its rating is how many icons it can hit; give it a rating on the
program's sheet. Write it yourself ([Write a program](#write-a-program-vr20)) or add the option to one you have.

**The decker**
1. **Target the icons.** Target the main one, then shift-click the others (up to the Area rating in all).
2. **Attack.** Click **Matrix Attack**, pick the host and the Area program. The dialog lists your other targets
   under **Area — also attack**: tick the ones to include.
3. **One roll, a card per target.** The dice are rolled once. Each target gets its own card, with its own target
   number (+1 for every target engaged) and its own successes.

**The GM**
4. **Resist each card.** Each target resists on its own card. IC armor (or a decker's Armor utility) gets +2 against
   an Area attack.

**Good to know**
- Karma Pool on that shared roll is the GM's call, as for area spells.
- Shield, Targeting, Penetration and the other options still apply per target.

---

## Draw IC off with a Decoy (VR2.0)
**Goal:** a decker puts up a decoy copy of their icon so proactive IC attack it instead of them (Virtual Realities
2.0 p.112).

![The decker runs Decoy; the killer IC's attack goes to the decoy, and the GM clicks Hit the decoy](images/decoy.gif)

**The decker**
1. On the Matrix tab, click **System Operation**, pick the host and **Decoy (Control, Mirrors)**, and click **Run**.
   You need Mirrors loaded.
2. If the test succeeds, the card says how strong the decoy is: your successes.

**The GM, when IC attack**
1. Attack the decker as usual (target their token, then **Matrix Attack** on the IC). With a decoy up, the attack
   must come from the active GM's client.
2. The system rolls 1D6 first. At or below the decoy's successes, the card says **the decoy drew it**.
3. Click **Hit the decoy**: the damage goes on the decoy, not the decker. At 10 boxes the decoy is gone.

*Tips*
- Trace IC ignores decoys.
- One decoy at a time: a new successful Decoy replaces it. A failed one leaves the old decoy up.
- The decoy lasts until it's destroyed, the decker logs on to another host, or jacks out.
- A Karma reroll on the Decoy test changes the decoy's strength too.
- More in [[The Matrix]].

## Set up the grids (VR2.0)
**Goal:** give the Matrix its shape, so deckers move from jackpoint to grid to host as the book describes (Virtual
Realities 2.0 pp.14–30).

![A decker at a trid jackpoint logs on to the LTG, then to a host on it](images/grids.gif)

**The GM, once**
1. **Settings → Configure Settings → VR2.0 grid topology**: tick it.
2. In the Actors directory, click **New grid** and pick the RTG (or a German LTG) from the book's table. For a local
   grid of your own, open the RTG and click **Create LTG**.
3. Open each host. In its **Grid** section, set **Attached to** its LTG. For a host reached only through another
   (a tiered network), leave that empty and **Link** it to the host in front of it.
4. For a corporate PLTG, set the host's **Kind** to PLTG and add its **Entry points** (LTGs).
5. Tick **Unlisted address** on anything the deckers must find first.
6. On each jackpoint behaviour, set its **kind**. Set **Wired to** to its LTG (a trid jackpoint) or to the host it
   controls (a workstation, remote device or console).

**The decker**
1. Jack in. The Matrix tab says **At the jackpoint**.
2. **System Operation**: the dialog offers only what you can reach. Log on to the LTG, then to a host on it.
3. To move to another host on the same grid, log on to it directly. To go back up, click **Disconnect to grid**.

*Tips*
- An RTG and its LTGs share one security tally, so the RTG's sheaf is the one to fill in.
- A PLTG inherits the public tally when you get in, and its triggers can go off at once.
- Can't find a host? Run **Locate Access Node** on the RTG. On a success, the GM reveals its address.
- Jacking out at the jackpoint, before logging on to anything, is free.
- Each host's sheet lists what's **Reachable from here**.
- More in [[The Matrix]].

## Get past a hub (VR2.0)
**Goal:** reach a host that sits behind a corporate hub, and shake the hub's trace IC on the way (Virtual Realities
2.0 p.36). Needs *VR2.0 grid topology* on.

![A decker on a hub finds its connections with Analyze Subsystem, then logs on to the host behind it; the hub's trace IC crashes](images/hub.gif)

**The GM, once**
1. Attach the hub to its LTG (**Attached to** in its Grid section).
2. On each host behind it, leave **Attached to** empty and **Link** it to the hub.
3. Optional: on the hub, set **Connections hidden in** to a subsystem other than Access.

**The decker**
1. Log on to the hub.
2. **System Operation → Analyze Subsystem** on the hub, with the targeted subsystem set to Access (or wherever the GM
   hid the connections). On a success, a card says you've found them.
3. **System Operation → Logon to Host** and pick the host behind the hub. If the hub's trace IC is hunting you, its
   rating is added to the TN: leaving counts as a Graceful Logoff.
4. On a success the hub loses your datatrail: its trace crashes, and the hub forgets your tally.

*Tips*
- To reach another host behind the hub, log on back to the hub first, then onward. Hosts behind it aren't linked to
  each other.
- Locate File or Locate Slave on the hub searches the whole network.
- On a public grid, a trace IC loses interest as soon as you log on to a host.
- More in [[The Matrix]].

## Deck through a satellite (VR2.0)
**Goal:** jack in through a communications satellite, so a trace can find the satellite but never the decker
(Virtual Realities 2.0 p.30). Needs *VR2.0 grid topology* on.

![A decker at a satellite uplink locks onto ComSat 7, logs on to it, then reaches an RTG on the far side of the world](images/satellite.gif)

**The GM, once**
1. In the Actors directory, **New grid → Create satellite**. Pick Orange-Average for a communications satellite, or
   Red-Hard for a military or corporate one.
2. Draw a Region where the dish is and give it the **Matrix jackpoint** behaviour. Set **Kind** to *Satellite
   uplink*, and **Wired to** to the satellite (or leave it empty for any satellite).

**The decker**
1. On the deck (or the Matrix tab's cyberdeck block), tick **Satlink** and pick your dish.
2. Jack in at the uplink. The Matrix tab shows **Locate satellite**: pick the satellite and the conditions (downtown is
   hardest; a large dish or a fixed-base station helps). Bad weather adds 2.
3. On a success you lock onto it. On a miss, try again in about five minutes; Karma can buy the success.
4. **System Operation → Logon to LTG** onto the satellite, then **Logon to RTG** to any RTG on earth.

*Tips*
- The uplink is +2 to every Access Test, and signal lag costs −2 Reaction.
- The satellite's security tally follows you into the RTG you log on to.
- A trace that completes finds only the satellite: no physical response, and the grid can't dump you.
- More in [[The Matrix]].

## Build and load a frame core (VR2.0)
**Goal:** write a frame core and load programs onto it (Virtual Realities 2.0 pp.105–106). Running frames on a host
comes in a later release.

![Load programs onto a frame core: pick the programs, roll the loading test, log the days](images/frame-load.gif)

**Write the core**
1. On the Matrix tab, add a new program and open it. Set **Frame core** to *Dumb* or *Smart* and its rating (the
   Core Rating).
2. Give it Bod, Evasion, Masking and Sensor: together no more than the Core Rating. A smart core needs a **DINAB**
   option (no higher than your Computer) and can put points into Initiative.
3. Click the programming button (</>) on its row and write it as any program.

**Load it**
1. Click **Load programs…** (the box icon) on the core's row and tick the programs: their ratings may total the
   Core Rating less its Initiative points.
2. Roll the loading test, then log days with the same button until it's done.
3. The row lists the loaded copies and the frame's size.

*Tips*
- The copies are frozen: improving a program later doesn't change a loaded frame. Load again to take the new version.
- Changing the core's attributes means writing a new core, and its old load no longer counts.
- More in [[The Matrix]].

## Upload and run a frame (VR2.0)
**Goal:** put a frame you've built onto a host, where it runs as its own icon (Virtual Realities 2.0 pp.105–107).
The server must have been restarted since the update to 0.136.0 (a new actor type).

![A decker uploads a frame; the GM finishes the upload and the frame appears, with its sheet](images/frame-upload.gif)

**The decker**
1. Build and load a frame core (see *Build and load a frame core*).
2. Jack in and log on to the host where it should run.
3. Click the upload icon on the core's row. If the core is squeezed, click **Decompress frame** first.
4. Stay on the host until the upload finishes. The chat card says how long it takes.

**The GM**
- In combat, the upload counts down by itself, 3 seconds per round.
- Outside combat, click **Upload finished (GM)** on the card when that time has passed.
- The frame appears as a Frame actor, and as a token beside the decker's persona if it has one on a Matrix scene.

*Tips*
- A dumb frame crashes as soon as its decker leaves that host. A smart one keeps running.
- Frames can be attacked: they resist with their own Bod and their Armor copy, and crash at 10 boxes.
- More in [[The Matrix]].

## Command a dumb frame (VR2.0)
**Goal:** make a running dumb frame work for you: run an operation, attack, or act as a decoy (Virtual Realities 2.0
pp.106–107).

![A decker commands a frame: an operation through it, then a Decoy that makes it a decoy frame](images/frame-command.gif)

**The decker**
1. Upload a dumb frame and stay on its host (see *Upload and run a frame*).
2. On the Matrix tab, click **Command…** on the frame's row.
3. Pick what it does: a System Operation, an attack or Scan Icon or a maneuver (target the icon first), or an event
   trigger. Set your Hacking Pool and Karma as for your own tests.
4. Each command is a Simple Action of yours. For another attack, give another command.

**A decoy frame**
1. Command the frame to run **Decoy** (it needs a Mirrors program).
2. While you stay inactive, every IC attack on you goes to the frame instead. A Null Operation still counts as waiting.
3. Your own next action ends it: chat says so.

**The GM**
- Roll IC attacks on a decker with a decoy frame yourself: the system sends them to the frame.
- Fire an event trigger from the frame's sheet when the event happens.

*Tips*
- A core with DINAB can run a program for free once per action: tick *Run by the core's DINAB*.
- Cripplers lower a frame's attributes; its sheet shows "Bod 1 of 3" and so on.
- More in [[The Matrix]].

## Run a smart frame (VR2.0)
**Goal:** put a smart frame to work: it acts on its own turns, with its own skill and tally (Virtual Realities 2.0
pp.105–107).

![A smart frame takes an order, then acts on its own from its sheet](images/smart-frame.gif)

**The decker**
1. Build, load and upload a **smart** frame core (see *Build and load a frame core* and *Upload and run a frame*).
2. On its host, click **Order…** on the frame's row and type its basic order. It's a Free Action.

**Running the frame** (the decker's player, or the GM)
1. Open the frame's sheet and click **Act…**.
2. Pick a System Operation, or target an icon and pick an attack, Scan Icon or a maneuver.
3. The frame rolls its DINAB rating; its own tally rises on its sheet.

**In combat**
- The frame joins a combat its decker fights in, with Core Rating + 1D6 (+1 die per Initiative point), and acts on its
  own turns. Remove it from the tracker and it stays out.

*Tips*
- It keeps running after the decker jacks out, until it crashes or its host shuts down.
- Trace IC can't trace a smart frame. Decoy needs a dumb frame.
- More in [[The Matrix]].

## Run an SK (VR2.0)
**Goal:** put a semi-autonomous knowbot into a run: create it, give it utilities, and move it between hosts (Virtual
Realities 2.0 pp.140–141). This is the GM's.

![The GM creates an SK, allocates its Utility Pool and logs it on to another host](images/sk.gif)

**Create it**
1. Make its native host (a Host actor).
2. In the Actor Directory, click **New SK**. Pick the native host and a preset, or leave MPCP and the pool blank to
   roll them.

**Give it utilities**
1. On its sheet, click **Allocate…**. Type a utility and its rating on each row (up to its MPCP), and pick Initiative
   points.
2. Black hammer and killjoy cost 2 points per rating point. Restore and medic points stay until it has been home.

**Run it**
- **Act…**: an operation, an attack, Scan Icon or a maneuver, with its MPCP as its skill.
- **Graceful Logoff** to leave a host, then **Logon to Host…** to arrive elsewhere. Home needs no test.
- Damaged? Log it on to its native host: it's repaired. Already home: **Regenerate**.

*Tips*
- Add it to a combat from its token, like IC.
- Ten boxes crash it for good; the sheet stays as a record.
- More in [[The Matrix]].

## Leave a command set (VR2.0)
**Goal:** leave orders on a host that run later, like opening a security door at a set time (Virtual Realities 2.0
pp.104–105).

![A decker leaves a command set: the task's test, then settling it; the host sheet counts down](images/command-set.gif)

**The decker**
1. Log on to the host. On the Matrix tab, click **Command set…**.
2. Name it, write the orders, and pick its tests (the GM says which: Slave for a device, Files for a file, Access for a
   SAN, Control when in doubt).
3. Click **Test** beside the set on the Matrix tab, roll, spend any Karma, then **Settle step** on the card. Repeat for
   each test.

**A complex set**
1. **New command-set program** (Matrix tab) creates the program: its size rolls 1D6 × 20 Mp.
2. In Command set…, pick it: it uploads like a frame. When the upload finishes, a Control Test loads it, then its tests.

**The GM**
- The host's sheet lists each set: its tests, its status, and how long it stays undetected (24 ÷ the host's successes,
  in hours; 48 if none).
- Mark it **Executed** when it runs its orders, **Purged** if security finds it early, or **Cancel** an unfinished one.

*Tips*
- Deception lowers every test's target number.
- Finish the tests before you leave the host.
- More in [[The Matrix]].

