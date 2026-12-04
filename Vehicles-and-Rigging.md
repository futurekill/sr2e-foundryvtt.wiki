# Vehicles and Rigging

Cars, bikes, boats, aircraft and drones are **vehicle** actors. Anyone can drive one; a rigger gets the most out of
it. Page numbers are the SR2E core rulebook unless Rigger 2 is named.

## Getting a vehicle
- **From a compendium:** the core book's vehicles and drones (and, with the modules, Rigger Black Book, Rigger 2,
  Fields of Fire and others).
- **Rigger 2 stats:** with the Rigger 2 module, every vehicle in its **Vehicle List** (Rigger 2 p.148–166, 169
  vehicles and variants) uses the list's stats, which the book says supersede earlier ones. A covered vehicle you
  bring in from *any* compendium gets the list's stat line, and its built-in equipment (turbocharging, thermal baffles,
  turrets, hardpoints…) arrives as **factory** items: already in the stats, and counted when you customize it (you
  can't buy past a maximum it already reaches) and against its weapon mount points.
  Vehicles already in the world: the GM clicks **Rigger 2 stats** in the Actors sidebar, checks the list of changes and
  updates the ticked ones. Designed vehicles are never changed.
- **Design your own** with the Rigger 2 module: see [The Vehicle Workshop](#the-vehicle-workshop) below.
- **Link it to a character:** drag the vehicle (from the Actors sidebar or a compendium) onto the character's sheet.
  It shows on their **Vehicles** tab, where they roll its tests and fire its weapons. Linking a compendium vehicle or
  creating one as a player needs the GM's **Create New Actors** permission.

## The vehicle sheet
- The stat line: Handling (with a separate **off-road** rating for bikes and cars), Speed (and a fixed-wing
  aircraft's **stall speed**), Acceleration, Body, Armor, Signature, Autonav, Pilot and Sensor.
- **More:** entry points, fuel, economy, landing/takeoff profile, setup time, Availability, Street Index, Design
  Points and other features (Rigger 2 p.148 format).
- **Cargo** and **Load** show what's still **free** once design options and every installed modification take their
  share (Rigger 2 p.113, p.115).
- **Modifications** sit on the vehicle as items and change its stats as Rigger 2 prints (p.120–146): turbocharging
  raises Speed and Acceleration, drive-by-wire and suspensions improve Handling, armor adds Armor (and +1 Handling per
  6 points), baffles and RAM raise Signature, ablative armor adds 2 × its level up to the Body. The boxes hold the
  vehicle's own stats; the number after the arrow is the stat with its modifications, and that's what every test
  uses.
- Damage: a 10-box track; Light, Moderate and Serious damage add to the driver's target numbers, slow Initiative and
  cut speed (p.109).

## Driving and fighting
Core rulebook pp.104–109 and p.183. Everything here is on the **Vehicles tab** of the driver's character.

- **Take control first.** Each linked vehicle has a **Control** button: press it when you drive or rig that vehicle
  (a rigger can control several drones). One character controls a vehicle at a time; taking control moves it to you.
  The controller is who makes the vehicle's Crash Tests, whose Control Pool helps it resist damage, and whose rigged
  initiative takes the vehicle's damage.
- **Handling Test** (out of combat, p.183): Handling plus the Vehicle Operation Table — complex controls, unfamiliar
  vehicle, large or very large vehicle of its type, bad or terrible conditions. A rigger jacked into the vehicle they
  control gets −2 per rig level; that bonus is for out-of-combat driving only.
- **Position Test** (each Combat Turn, p.105–106): Handling plus the terrain. The card lists what the successes buy for
  each intention (fleeing, pursuing, fighting), since drivers choose those in secret. Control Pool dice you put into
  it stay out of the pool for the rest of the turn.
- **Escape** (p.107): the pursuer picks this round's two Position Test cards; the system does the rest.
- **Crash Test** (p.107): Handling plus the Crash Test Table. A failure crashes: Power = speed ÷ 10, damage by speed,
  resisted with Body + ½ armour. Every occupant then gets a **Resist (occupant)** button: Body against the crash, Impact
  armour only, no Combat Pool, once each.
- **When a Crash Test is due:** the system asks for one when the vehicle takes a Serious wound during combat (once per
  phase), and when it loses a ram or breaks through a barrier. A vehicle destroyed by weapons or spells crashes on its
  own, at the speed it had before the hit.
- **Ram** (p.107): you roll; the card waits for the other driver (or the GM for an NPC) to click **Resist ram**. The
  loser makes a Crash Test; a tie, nothing.
- **Hit** (p.109): hitting a wall, a barrier or a mana barrier. A barrier that holds hurts the occupants one level
  less; one that breaks means a Crash Test. A mana barrier ignores the vehicle but not an exposed rider.
- **Command** (p.104–105): give a drone's (or any autopilot's) one-sentence order; the GM sets the TN.
- **Gunnery:** fire mounted weapons from the vehicle or from the linked character's sheet. Shooting at or from a
  moving vehicle adds the **Moving Target Table** (p.108): the attack dialog picks the speeds (yours = the vehicle you
  fire from, 5 if you're standing) and you can override it.
- **Damage:** vehicles resist as hard targets (p.108): armour as a barrier, anti-vehicle warheads and APDS, armour
  mods count. A called shot lets a Light weapon hurt a vehicle. Damaging manipulation spells skip those reductions
  (p.109). The vehicle's driver can resist for it even when the GM owns the vehicle.

## Rigger 2 rules (setting)
**Settings → Vehicle ruleset → Rigger 2** switches to Rigger 2's standard vehicle operations (p.20–26), which supersede
the core chapter. Every client reloads. Vehicles keep their stats; with the Rigger 2 module on, imports use its
Vehicle List. Vehicle combat becomes the Rigger 2 **chase** and its damage rules (below).

- **Speed Rating** (p.22): the stored speed, read as the speed the vehicle can sustain. It can go up to ×1.5 at a
  cost: **Exceed speed** adds 1 Stress. Off-road halves it unless the vehicle has off-road suspension.
- **Drive** (Vehicles tab) is the **Driving Test**, for any maneuver that needs a test, in or out of combat:
  - Control: *manual*, *datajack* (−1, a datajack and a vehicle with a datajack port or rigger adaptation) or
    *rigged* (−2 per rig level and the Control Pool; you must be jacked in and in control of a rigger-adapted
    vehicle).
  - The TN is Handling plus the Driving Test Modifiers Table (unfamiliar, stressful, size, weather, terrain, during
    combat). The vehicle's Autonav adds dice.
  - **Push it:** extra dice at 2 Stress each, at most the vehicle's Body in Stress.
  - After any Karma, press **Resolve**: a failed test gets the GM's Stress Test (2D6 under the Stress Rating = a
    system fails), and a test with as many 1s as your skill adds 1D6 Stress (twice the Body = a system fails). A
    system failure asks for a Crash Test.
  - A drone nobody controls drives itself on its Pilot: vehicle sheet → **Drive (Pilot)**.
- **Stress** (p.25–26) shows on the vehicle sheet and the Vehicles tab. The GM can call a **Stress Test** any time.
  A **maintenance overhaul** in a Vehicle Facility removes 1 per 2 successes, never below 1.
- **Engine customization** (both rulesets, p.120): finishing one, or adding levels in the Workshop, gets the GM's
  secret check. A failure adds *permanent* Stress that only a **factory engine** (GM button) removes.
- **Repair** (p.26): quote → parts arrive → Build/Repair Test (hours = 16 per box ÷ successes) → finish. You can take
  the vehicle back mid-repair and resume later.

### The chase (Rigger 2 p.41–49)
Under Rigger 2, vehicle combat is mapless: the **Chase** window (combat tracker → **Chase**) tracks every vehicle's
speed, the distance between pursuer and quarry, and each vehicle's **Maneuver Score** for the Combat Turn.

- **Maneuver Score** = Vehicle Points + Terrain Points + Speed Points + Driver Points (p.42).
  - *Vehicle Points* come from the vehicle's **Class** (vehicle sheet; the 20-row table: a sports car +3, a motorcycle
    +5, a fighter jet +20…). Left blank, the class comes from the vehicle's design or type. Drones have none yet.
  - *Terrain Points*: open 0, normal −2, restricted −4, tight −10. *Speed Points*: speed ÷ 10.
  - *Driver Points*: an **Open Test** — vehicle skill dice plus the Control Pool dice you allocate (they stay out of
    the pool for the turn); keep the highest die, and sixes are re-rolled and added. NPC drivers add their
    Professional Rating. A pedestrian's Maneuver Score is their Quickness.
- **Actions** (each a Complex Action; the dialog lists every modifier before you roll): **Accelerate / Brake**
  (Acceleration × successes; at most Speed Rating × 1.5), **Position** (successes add to next turn's Driver Points; or
  **Stop at…** a point), **Hide** (break contact; the successes become an Escape Bonus to your Driver Points until
  they find you), and **Relocate** (anyone aboard the pursuer: Intelligence vs the hiding vehicle's Signature).
  **Autonav** on/off is a Simple Action (Free for a rigger jacked in) and adds its rating to the TN.
- Press **Apply to the chase** on the card when you're done with Karma. If the vehicle changed in between (it was shot,
  the driver changed) the roll doesn't count — roll again.
- **End of the turn:** the distance between each pursuer and its quarry changes by the difference in their speeds,
  everyone's pools refresh, NPC pursuers give up after 5 turns of searching. If a roll is still unapplied the turn
  waits, and the window lists it with a **Cancel**.
- **Speeding** above the Speed Rating costs 1 Stress per Combat Turn (also when damage lowers the rating under the
  vehicle's speed).
- **Passengers** can't shoot or cast spells in a Combat Phase higher than the vehicle's Driver Points (🚫 in the
  tracker), nor before they're rolled. Only the rigger jacked in is exempt. A driver who isn't jacked in rolls natural
  Reaction + 1D6 for Initiative.
- **NPC groups:** give NPC vehicles the same **Group** name and they roll once, with the fastest one's statistics and
  +1 TN per extra vehicle.

### Vehicle damage (Rigger 2 p.49–53)
- **Shooting a vehicle:** the weapon's level drops one step (D→S, S→M, M→L; anti-vehicle weapons don't), armour cuts the
  Power (anti-vehicle and APDS: half), and a weapon whose standard Power doesn't beat the armour bounces off. A Light
  weapon needs special ammunition. The vehicle rolls its Body (an NPC driver adds their Professional Rating) plus
  Control Pool dice up to the driving skill. *Optional rule (settings):* tighter terrain lowers that Control Pool limit.
- **Called shots** at a tire, an antenna or a weapon ask which component; the GM may give it its own Body and Armor.
- **Rigger feedback:** Serious damage to a vehicle you're jacked into → you resist 6M; destroyed → 6S.
- **Crashes:** Serious damage from one attack, or any damage from a ram, means a **Crash Test**; destroyed by an attack
  means it crashes outright. Press **Apply the result** on each roll (after Karma). A crash stops the vehicle; it resists
  impact at its speed (Power = speed ÷ 10 rounded up), then every occupant resists once from the crash card — answer
  the seat-belt question; APPS and a crash cage count automatically.
- **Ramming:** on the Chase window's pursuit row. You must be closer than your Acceleration, or ram on the action after
  changing speed by twice the distance. Both vehicles and both crews resist; damaged vehicles make Crash Tests.
- **Walls, barrier spells and pedestrians:** the Vehicles tab's **Hit**.
- **Shooting at passengers** instead of the vehicle: the vehicle soaks the higher of its Armor and Body from the Power.

### Vehicles and magic (Rigger 2 p.53–55)
- Only physical spells touch vehicles. A **damaging manipulation** is like any weapon (one level less, armour cuts its
  Power — it can bounce off). A **physical combat spell** gets through more: only half the armour counts and the TN is
  never below 2. The vehicle rolls Body, and the caster needs MORE successes than it.
- **People inside**: you need to see them. Bikes and open tops are fine; inside a closed car only a damaging
  manipulation reaches them — unless the windows are blown out (campers' small windows: +4). An area spell gets
  everyone in the vehicle.
- **Casting from a moving vehicle** at something outside: +2 in restricted terrain, +4 in tight, +2 in a fight. In a
  chase it's automatic; otherwise pick "From a moving vehicle" in the spell dialog.
- **Astral travel**: getting back into a body in a moving vehicle takes an Intelligence (8) Test (try again on a miss).

### Sensors and electronic warfare (Rigger 2 p.27–32)
![The Sensors panel: transmitters with their Flux and range, ECCM switched on, the sensor components](images/vehicle-r2-sensors.png)

- **Sensors** on the vehicle sheet's Rigger 2 panel opens the vehicle's Sensors window.
- **Sensor Test**: target a token, click **Sensor Test**, tick what applies (direct line of sight, urban, fog, terrain,
  a spirit's concealment). It rolls the Sensor Rating against the target's Signature (a person: 6; critters: enter
  it) and prints what the sensors learned. Any success **locks on** — until contact is lost: the target gets out of
  range (even briefly), hides from you in a chase, your sensors stop working, or the GM clears it.
- **Flux and range**: every transmitter shows its Flux and how far it reaches. Tick high elevation, an electrical storm,
  encryption (radios and decks), humid air or urban and **Apply**; running ECCM or ECD costs the vehicle's transmitters
  Flux too. The GM sets **Flux boosts**: engine power through an Electronics Port (up to half the Body each, the Body in
  all) and Power Amplifiers (up to their rating).
- **ECM / ECCM**: switch them on or off (a Simple Action). A vehicle inside someone else's ECM field gets that jammer's
  successes added to the Signature its sensors see; ECCM fights back. The game rolls these for you and posts the cards.
- **ED / ECD** (optional setting): ED makes your vehicle look bigger to each enemy sensor, secretly — the other side's
  Sensor Test hides its target number. ECD cancels it.
- **Better sensors**: buy a **Sensor Upgrade** (magnification, thermographic imaging, flare compensation…) in the
  vehicle's **Customize** window. It costs a tenth of what the sensors cost per level and installs like the sensors do.

### Optempo (Rigger 2 p.83–84, optional)
**Rigger 2: optempo** prices a vehicle's upkeep by how far it travels on each adventure. The GM uses **Adventures** (Actors
tab, next to Month ends) to start an adventure and, at its end, to enter each vehicle's kilometres. Each vehicle on optempo
then owes kilometres × (its list price ÷ 20,000); its player pays it from the vehicle overhead dialog like the monthly
overhead. Depending on the mode it replaces the monthly overhead (already-paid months are refunded), halves both, applies
only to vehicles used on every adventure, or only to vehicles over a mileage threshold.

### Quality Factors (Rigger 2 p.84–85, optional)
With **Game Settings → Rigger 2: Quality Factors** on, the Workshop's **Price** step lists the Quality Factors (Master
Workmanship, Lemon, Ruggedness, Fragility, Streamlined Layout, Complex Chassis, Custom Built, Prototype Model/Used
Vehicle, Safety Certified, Passenger Trap). They change the Mark-Up before the special-design multipliers (at most two;
never below .1) and then work in play: Maintenance, the GM's Stress Tests, every Build/Repair Test on the vehicle,
Custom Built customizations (double parts and time), and the driver's and passengers' resistance to collision damage.
A Prototype Model hides 1D6 Stress that only the GM sees; when the vehicle is pushed with Stress dice or hits a Stress
Rule of One, the GM is asked whether to reveal some or all of it. With the option off, saved factors stay on the design
(read-only) but do nothing.

### Fuel (Rigger 2 p.81–83, optional)
With **Rigger 2: variable fuel consumption** on, the vehicle sheet shows **Fuel: left/size**. Click it to log travel (the
book's Economy Rating Table: half the Economy above the Speed Rating), refuel, or set the level. Chases burn fuel each
Turn on their own. Drones burn fuel the whole time they operate: set the drone's mode (off, stationary, moving) and
idle time is billed as game time passes, 3 seconds per Combat Turn in a fight. A vehicle that runs dry coasts to a stop
over the Turns that follow (the driver may try one Vehicle Test to coax a little more); an aircraft must make a Crash
Test when it slows to its Stall Speed — passing it means an emergency landing once it has slowed to a stop (6L to the
aircraft, 1D6 Stress, nobody aboard hurt); failing it is a crash. **Aircraft maneuver fuel** adds STOL/VSTOL/
VTOL takeoffs and landings to the Fuel dialog; **fuel grades** let you pick cheap, premium or custom fuel.

### Subsystem damage (Rigger 2 p.85–87, optional)
With **Rigger 2: subsystem damage** on, a vehicle that takes Moderate or worse damage from one hit gets a **Roll subsystem
damage** card. Whatever it hits — a sensor, the engine, the fuel tank, the handling, the body, the armor — stays damaged
until repaired: its bonuses shrink or stop (a destroyed ECM or sensor stops working; a damaged weapon is harder to aim or
can't fire), the vehicle handles worse or slows down, a tank leaks, a destroyed engine leaves the vehicle coasting to a
stop until the engine is replaced, and the worst hits crash the vehicle. The **Repair** button lists damaged parts next to the vehicle's own damage. Destroyed parts must be replaced.

### Advanced electronics and remote control (Rigger 2 p.87–90, optional)
Each rule has its own **Game Settings → Rigger 2: …** switch.

![The Sensors window with Footprint 2 (total Flux 17), Reduce Footprint and Barrage jamming](images/r2-footprint-barrage.jpg)
![A deck panel: two pre-programmed commands (one ready to Run, one waiting for the GM's target number) and a back-up channel move, command onto system](images/r2-programs-backup.jpg)
![A deck panel under partial MIJI: jamming felt by one drone (Regenerate) and interference that cost another drone its system carrier (Reconnect)](images/r2-partial-miji.jpg)
![The chase window with an extended-range missile in flight: it has its own row (Speed 1,000 m per Turn) and its own pursuit of the target car, 3,200 m away](images/r2-extended-missile.jpg)

- **Footprint** (p.87–88): a vehicle's active radios, decks, sensors and ECM add up (Flux ÷ 10, rounded) and come off
  the target number of anyone's Sensor Test or sensor-enhanced gunnery against it. The Sensors window shows it; **Reduce
  Footprint** is an Electronic Warfare Test vs Footprint + 4 (+2 per later attempt): each success −1 Flux, all 1s
  doubles it. The reduction lasts until the GM clears it.
- **Breaking a missile's lock** (p.88): a missile's launch card has **Break the lock** for the targeted vehicle's
  driver. It is a Hide Test before the missile strikes; successes at least the missile's Intelligence (+2 for each
  earlier attempt) make it miss. The missile waits for an attempt that was started; the GM can void one nobody rolls.
- **Pre-programmed commands** (p.89): a deck with Storage Memory lists **Pre-programmed commands**. Propose one task,
  the GM sets its target number (no higher than the deck's rating), and you roll Non-Matrix Programming: it takes
  (TN² × 100) ÷ successes Mp and TN ÷ successes hours. When the GM marks it ready, **Run** it (a Free Action): the
  drones you pick follow it with no Comprehension Test.
- **Back-up channels** (p.89): **Back-up channel…** in the deck's electronic-warfare section closes one channel and
  carries its functions on another. Actions on both take +2; an intruder looking for that busy carrier takes −1, and
  jamming it hits both. **End the move** brings the closed channel back as it was.
- **A CRD on a server** (p.89–90): a cranial remote deck's panel offers **Use a server…**. The conventional deck then
  supplies the range (from where it is) and its accessories; the network uses the lower of the two ratings and holds
  one drone fewer. Walk out of the server's range and you lose the drones (a jumped-in rigger is dumped).
- **MIJI on several channels** (p.90): with two or three channels intercepted, the MIJI dialog offers them together —
  one test, +3 per extra channel, the result on each.
- **Hot mike jamming** (p.90): a deck with no ECM suite can still jam a network, at +2.
- **Partial MIJI** (p.90): when another network's deck is out of your range but some of its drones are in range, you
  can still intercept it and run meaconing, intrusion, jamming or interference against those drones only. The owner
  sees each partial operation on the deck panel with Regenerate and Reconnect; a drone that leaves your range is free.
- **Extended-range missiles** (p.89): a guided missile fired at a chase target more than 2 km away joins the chase as
  its own vehicle (the GM runs it): it closes on its target and rams it, and the Ram is the hit. Its speed is fixed
  (1,000 m per Turn, 5,000 against aircraft); it can Ram once the distance left is within what it can still move that
  Turn. Breaking the lock works on any Turn of its flight.
- **Barrage jamming** (p.90): with the vehicle's ECM on, **Barrage jamming…** in the Sensors window jams every channel
  of the networks you choose at once (no interception): 1 box per 3 Flux used, within the standard range ÷ 20. While
  you keep jamming, your vehicle is easier to find: Signature −1 per 2 Flux (not below 2).

### Special vehicle operations (Rigger 2 p.33–36)
The vehicle sheet's Rigger 2 panel: **Pull / lift** (a Pull Test against the weight over the Load Rating, with its
speed and Stress side effects), **Arm Test**, **Arm skill** and **Arm melee** for a vehicle with mechanical arms (arm
Strength = Body × Body + Strength bought up), and **Takeoff / landing** for aircraft (the runway, and the Driving Test at
base TN 3 / 4 on an unusual surface). Legged vehicles show walk/run speed and stay out of chases; hovercraft refuse
significant slopes and cap crash damage at Serious; the GM can mark a **Rail vehicle**. Step by step: [How-To
Guides](How-To-Guides#pull-lift-use-arms-and-fly-rigger-2).

### Gunnery, missiles and indirect fire (Rigger 2 p.56–61)
![The attack dialog's Rigger 2 gunnery section, and a missile's Phase 0 card](images/vehicle-r2-gunnery.png)

- Firing a vehicle weapon (or firing from a vehicle) opens the usual attack dialog; its **Tactics** tab has a **Rigger 2
  gunnery** section. **Manual gunnery** is the default: fill in what applies (speeds, relative motion, Maneuver Scores,
  target size, the mount). Standard ranged combat is used instead when both of you are crawling (under 5 m/turn).
- **Sensor-enhanced**: after a Sensor Test locks on, pick it: Gunnery plus half the Sensor Rating against the target's
  Signature, with ECM/ED and the terrain rows.
- **Missiles**: with a guided missile loaded, pick **Launch missile** — continuous lock (you stay on that target; your
  vehicle takes +2 on Driving Tests) or fire-and-forget. Nothing is rolled yet. At the end of the Combat Turn a **Phase 0**
  card appears for each missile; the gunner clicks **Missile Attack Test** (the Turn waits for every missile). A lock lost
  by then means the missile doesn't hit; the GM can use the 📡 button to add or strike ECM fields the missile flew
  through.
- **Indirect fire**: the spotter clicks 🎯 (Combat tab, or the vehicle's Sensors panel) with the target targeted and rolls
  the **Indirect Fire Test** (needs a BattleTac FDDM on the spotter, the weapon and the deck — or a target designator).
  The firer then picks **Launch missile — indirect** and the spotter's lock. The spotter is at +2 on everything else
  until it strikes. If the spotter loses the target, the card offers an **area-effect attack** with its scatter.
  A damaged vehicle adds its damage modifier to both tests (Rigger 2 p.49).
- Under Rigger 2 every shot and reload goes through the GM, so two players can't spend the same rounds.

## Rigging
A rigger with a vehicle control rig links to the vehicle, takes **Control** of it, and toggles **jacked in**:
initiative switches to the rig's bonuses (Reaction +2 and +1D6 per level), less the worst damage among the vehicles
under control (p.106). The Control Pool (Reaction + 2 per rig level) adds at most the skill's rating to a test
(p.85). Set a manual rig level on the Vehicles tab if the character has no Vehicle Control Rig item.

### The rigger under Rigger 2 (p.12–19)
- **Control Pool** = Reaction from *natural* Quickness (cyberware Quickness doesn't count; Intelligence enhancers do)
  + 2 per rig level. **Move-by-wire** fights the rig: each level takes 1 off the rig's effective level for Reaction
  and Initiative, and 1 die off the Control Pool (VCR 3 + MBW 1: +4 Reaction, +2D6, pool 9 of 10).
- **Gunnery through the rig:** Combat Pool dice at most the Gunnery Rating — none when defaulting.
- **Defaulting by the rig** (rigged Driving Tests): +1 per Skill Web dot instead of +2, from Reaction or another
  vehicle skill to a vehicle skill. Car → Motorboat is 4 dots: +4, not +8.
- **Riggers who deck** take +1 on every test in the Matrix and lose Hacking Pool dice equal to their rig level. A
  **decker datajack** (tick it on the Vehicles tab) avoids both, and so does a **reflex-triggered VCR switched off**.
  The reflex trigger is an option on the VCR item (+13,000¥, +0.2 Essence) that must be set before it's installed;
  switched off (Vehicles tab), the character has no rig at all.
- **Encephalon:** a vehicle activesoft runs without skillwires, but only while you control the vehicle by the rig
  (the skillsoft shows a brain icon).
- **Reflex recorders** don't help a Driving skill used through the rig; improved datajacks' Perception dice come with
  sensors (Part 4).

### Remote-control networks and drones (Rigger 2 p.62–67)
Under the Rigger 2 ruleset an **RC deck** (gear or cyberware carrying the `rc-deck` rule — the Rigger 2 module's decks
do) opens a **deck panel** from the Vehicles tab. One deck = one network.

![The deck panel: connected, jumped into the Roto-Drone as primary, the Doberman holding a standing order; drones affiliated during a running combat sit out that Turn (Rigger 2 p.64)](images/rc-deck-panel.png)

![A player affiliates a third drone, connects, jumps into the Doberman and commands the surveillance drone: the Comprehension Test's successes become its standing order](images/rc-network.gif)

- **Subscribe** up to 2 × the deck's Rating vehicles (editing the list is not an action) and **Affiliate** up to its
  Rating of them (a Simple Action each; a drone affiliated this Combat Turn sits out the rest of the Turn). A vehicle
  needs rigger adaptation and a Pilot Rating, belongs to one network at most, and can't be both affiliated and under a
  crew's Control. Drones out of the deck's Flux range (recorded whenever a token moves) can't be commanded: they act on
  their last order or hold.
- **Connect** makes you the network's operator; **Disconnect** jacks out (never a dump). Every affiliated drone then
  runs in one of three modes:
  - **Captain's chair** (nobody jumped in): each drone uses its **Pilot** in place of your skill, with no Combat or
    Control Pool; you keep your Task Pool and your Initiative bonuses.
  - **Primary** (Jump in: a Simple Action, needs a VCR and jacking in): you drive it rigged, with your pools and rigger
    bonuses. One primary across all your networks; Return to the captain's chair to leave it. Jacking out returns you.
  - **Secondary**: your other drones while you're jumped in — Pilot only, and your commands to them are at +2.
- **Command** (a Complex Action): the GM rates the command on the Skill Success Table; the drone rolls its
  Comprehension Test (Pilot + your Non-Matrix Programming specialization dice, at most its Pilot). The successes become
  its standing order. **Group command** gives several drones (up to the deck's Rating) one order from ONE test at the
  group's lowest Pilot.
- **BattleTac IVIS**: with the IVIS master unit on the deck and a receiver module in every drone of the group, a group
  command first rolls the **IVIS Test**: Vehicle Tactics vs TN 5, or a Skill Web default to the Tactics Concentration
  (TN 6) or Military Theory (TN 8) — the dialog offers only the paths you have (Rigger 2 p.66, Companion p.48). Put any
  of its successes on the Comprehension Test;
  the rest become the group's shared **IVIS Pool**, drawn on any group drone's own test, refreshed each Combat Turn until
  you **End task** (or give a drone another order, which takes it out of the group). Never on a drone you're jumped into.
- **In a chase** a network drone has no crew driver: its operator acts for it, on the drone's Pilot unless it's the
  primary. Jumping in, returning or disconnecting before a reserved roll is applied makes that roll "not counted".
- **Weapons**: the operator fires their primary rigged; any other drone fires on its own Pilot — your "Fire a weapon
  system" in the captain's chair, or a secondary carrying out its command.
- **Hardwiring** (p.64): a deck installed in a rigger-adapted vehicle and connected through one of its Electronics Ports
  can be **Hardwired** from the panel: that vehicle is permanently affiliated (it counts against both limits), takes
  engine Flux boosts for the deck, and its operator aboard drives it with datajack or manual controls — or rigs it by
  jumping in. The GM can un-hardwire it.
- **Dump shock** (p.64): deleting a connected deck dumps its operator — +2 on all Success Tests for 10 Combat Turns, a
  card to resist (deck Rating + 4)S Stun with Willpower (Sensitive Neural Structure / Spike Resistance apply), and a
  Willpower (4) Test that shortens the disorientation to ⌈⌈30 ÷ successes⌉ ÷ 3⌉ Turns.
- **Robots** (vehicles with the `robot` design trait) roll their own Initiative: Reaction 2 × Pilot, Learning Pool + 1
  dice (max 4). Any other network drone has no Initiative: it acts in its operator's phases (players can't add one to
  the tracker). A **Learning Pool** (a robot's = its Pilot; printed ones like the MK-Guyver's "2 (for Search & Rescue)"
  are on the sheet data) adds dice to the vehicle's own tests; a scoped pool needs the "within its scope" tick and the
  GM can veto it on the card. A chase roll is applied the moment it's rolled, so there a scoped pool is offered only
  when the GM rolls it (ask the GM). It refreshes each Combat Turn and each phase the vehicle acts.

### Electronic warfare against networks (Rigger 2 p.68–72)
A connected network transmits on three **channels** — command (orders), simsense (what the drones sense) and system
(position, damage, indirect fire) — each with a 10-box **Signal Monitor** (Light from 1 box, +1 TN; Moderate from 3,
+2; Serious from 6, +3; 10 = the carrier is lost). Everything is on the deck panel's **Electronic warfare** section.

![Electronic warfare: the target deck (left) lists the intruder's boxes per channel with Regenerate; the intruder's deck (right) shows the intercepted channels with Read, MIJI and Intercept](images/rc-ew-panels.png)

- **Intercept** another network (Complex Action): your deck's rating in dice vs their deck rating + 3 (+2 for every time
  they've been alerted). Each success intercepts a channel — the ones you name first; the GM picks the rest. An
  **encrypted** network must be broken first: Electronic Warfare + your decryption module vs the encryption rating + 4,
  needing more successes than half their deck rating (failure alerts them).
- **Read** an intercepted channel (Complex Action): you learn its traffic, but the network rolls to detect you; if it
  does, it switches frequencies and every intercept of it is lost.
- **MIJI** (Complex Action, an intercepted channel): **meaconing** (protocol emulation; command or system) throws off the
  drones' own Driving, Gunnery and IVIS tests; **intrusion** (protocol emulation; any channel) plants a bogus object the
  drones believe; **jamming** (ECM; any channel) degrades Comprehension and IVIS Tests (command), the rigger's own tests
  and Initiative through a remotely rigged drone (simsense), or indirect fire (system). You roll your device's Flux vs
  their deck rating; they get a **Resist** card (their deck's Flux vs your protocol emulation or ECM rating). Your net
  successes are boxes on the channel. A full command channel cuts the drones off (they keep their last orders); a full
  simsense channel dumps a rigger jumped into one of its drones.
- **Defending**: **Regenerate** (ECCM module: its rating vs the intruder's rating + 3; every 2 successes clear one of
  that intruder's boxes), **Reconnect** a lost carrier (Control Systems vs 4 + the channel's modifier + your damage;
  needs more successes than filled boxes and at least one clear box), **Block** a bogus object (ECCM vs their protocol
  emulation, cumulative).
- Every roll is a card on your own client; the GM's client checks it against these rules and counts it once. Task
  Pool dice are offered, up to your Electronics.
- **Taking over a channel** (p.70): meaconing or intrusion that fills a channel hands it to the intruder. Holding the
  **command** channel, they command the network's drones from their own deck panel (the drone's Comprehension Test,
  their skills) while the owner can't; the **system** channel feeds them its data with no detection roll; the
  **simsense** channel shuts the owner out. It ends when the owner reconnects the carrier, the frequencies switch, or
  the intruder disconnects.
- **Interference: taking a whole network** (p.72). With a protocol emulation module and their **system** channel
  intercepted, click **Interfere** on your deck panel. It's an opposed test: your deck's Flux vs their deck rating;
  they resist with their deck's Flux vs your protocol emulation rating. Whoever LOSES takes the net successes as boxes
  on their OWN system channel. Both panels then show an **Interference contest** row with each side's boxes, and either
  side may start the next exchange with its own **Interfere**. When one side's system channel reaches 10, or one side
  disconnects while the other stays, the loser's network belongs to the winner: its drones obey the winner, who starts
  in the captain's chair; a loser jumped into a drone is dumped. A taken network answers only to its taker (and the GM)
  until the taker disconnects it. If both sides leave, the contest is withdrawn; if a deck gets a new operator, is
  deleted or (an implant) is uninstalled, its contests are void. Each step is recorded before it's applied, so a
  crash mid-takeover finishes on the next network action.

  ![An interference contest: the target deck (left) shows the intruder's 7 boxes on its system channel; the intruder's deck (right) lists the contest with both sides' boxes and an Interfere button](images/rc-contest-panels.png)

### The security rigger (Rigger 2 p.77–80)
A **security system (CCSS)** is an item (type *CCSS*) on whoever holds the site: Technical Rating, Vigilance Code
(Blue/Green/Amber/Red = 1/2/3/4 successes per access step), encryption (Amber and Red always), its radio decryption
rating, the deck rating that limits drone commands, and its **components** (rooms, corridor sections, device groups,
with their size and devices). It is its own remote-control deck: open it from the item to get the deck panel. It is
hardwired, so no Signal Interception or MIJI reaches it.

![A security system's deck panel: the rigger assuming the body, the components it can jump into](images/ccss-panel.jpg)

**The security rigger**
- Connect to the CCSS like any deck. **Assuming the body** (the whole system), you have the **Karma Pool only**; jump
  into a drone, or **Control a Room** (a room under 100 m², a corridor under 25 m, or a device group — Complex
  Action) and your pools return (p.78).
- The GM's **Perception Test** button rolls your Intelligence secretly against the Rigger Perception Tests Table
  (door 5, attempted tampering 3, successful tampering 3 × successes, device destroyed 4, carefully deactivated 6;
  −2 on alert); a triggered alarm needs no test.

**Breaking in (the intruder)** — your remote-control deck's panel lists every security system with its next step:
1. **Find a hardwire access point**: the GM's narration. At an open slave port the GM ticks **Slave port** (no tap).
2. **Tap into a dataline**: dataline tap rating + Electronics (+ Task Pool) vs the Technical Rating.
3. **Defeat encryption** (encrypted systems): decryption module + Intelligence (+ Task Pool). A failure puts the
   system **on alert**.
4. **Adjust to system protocols**: only once the GM ticks **Protocols known**; protocol emulation module +
   Intelligence (+ Task Pool). A failure puts the system on alert.
5. **Rigger combat**: **Engage**. If nobody is jacked in, the system is yours at once.

Each step needs as many successes as the Vigilance Code.

![An intruder's deck panel: the next access step and the GM's marks](images/ccss-access.jpg)

**Rigger combat (p.80)** — the system rolls both riggers' Initiative; each acts at their score and every ten phases
lower. **Attack** is opposed Willpower Tests (against the other's Willpower). The side with more successes deals
(Willpower)L Stun, +1 level per 2 net successes, and the loser **Resists** with Body. An intruding rigger, and a
security rigger assuming the body, have the Karma Pool only (p.78). Passing out, or **Disengaging** (Free Action),
hands the system to the other side.

**A decker** (Matrix tab → **Rigged system**): a cyberdeck with a rigger protocol emulation module, the software
confirmed by the GM; steps 1–3 only; in combat no Matrix programs, +2 TN on all tests, Initiative −2 and no Response
Increase dice, a Control Pool of half the emulation module (rounded up) each Combat Turn, damage as non-lethal black IC
(Body; Hardening lowers the Power).

### Edges and Flaws that matter to riggers (p.14–16)
These work under either ruleset: having the quality is the opt-in. The quality sheet shows which rule it carries.

| Quality | Effect |
|---|---|
| Vehicle Empathy (Edge 2) | −1 Handling in physical contact: manual controls or jacked into the vehicle itself, never a drone rigged remotely. |
| Simsense Vertigo (Flaw −2) | +1 to all TNs and −1 Initiative while rigging, decking, firing through a smartlink, or with *Using simsense* ticked. |
| Sensitive Neural Structure (−2/−4) | Willpower −1/−2 (never below 1) resisting black IC, psychotropic IC and dump shock. |
| Spike Resistance (+2/+4) | Willpower +1/+2 against the same. |
| Computer Illiterate (−3) | +1 TN on Computer and Electronics (B/R too), Matrix tests, and Driving Tests by datajack or rig. |
| Gremlins (−1 to −4) | GM clicks the dice icon when the character handles equipment: 2D6, a 2 breaks it per the tier. |
| Bio-Rejection | Can't run a VCR: the Bio tab warns. |

Adrenaline Surge, Blind, Deaf, Night Vision and Night Blindness change only how the GM rates them for a rigger (p.14–15).

### Maintenance overhead (p.18–19)
Vehicles cost money to keep running. The GM decides when a month has passed:
- **Month ends** (GM, Actors sidebar): each vehicle linked to a character gets its overhead for the month — 1% of its
  cost value (the vehicle plus its accessories and modifications at listed prices) + 10¥ per Stress Point it took that
  month. A month still unpaid when the next one ends is **missed**, and the vehicle takes 1 Stress.
- **Overhead** (Vehicles tab): tick the months to pay. A Middle, High or Luxury Lifestyle takes 200¥, 1,500¥ or
  3,000¥ off each month's total (shared among your vehicles), and each point of Good Karma covers 500¥. A missed month
  is paid together with the current one.
- **Restore** a paid missed month: 1 Good Karma and a Vehicle Build/Repair (4) Test; success removes that Stress Point.
- **Mechanics** (p.19): repair and installation cards quote the labour — Level 1 contact 100¥ an hour (8 hours a day,
  5 days a week; faster costs time and a half), Level 2 50¥, Level 3 25¥ or free. Outside Seattle the GM adjusts it.

### Building and repairing with several skills (p.14)
When an installation needs more than one Build/Repair skill, every test must succeed. A passed test is kept: the
next **Installation Test** rolls only the failed skill, at +1 TN for each time that worker failed that skill on this
item (until the skill rises). If every test fails, it's just a failed attempt. A test that comes up all 1s is a
disastrous failure, and the GM decides what broke.

## The Vehicle Workshop
With the **Rigger 2** module, the Workshop designs a vehicle by the book's rules (Rigger 2 p.108–146): chassis,
power plant, design options, modifications, Mark-Up, review. A live summary shows the stats, Cargo and Load left,
the Design Points (each line with its page) and the price, and lists anything the rules don't allow.

![The Vehicle Workshop's review step: the stat line, Load used, Design Points and the price](images/workshop-review.png)

- **Open it** from the Actors sidebar (**Vehicle Workshop**), a character's Vehicles tab (**Design a vehicle** links
  the new vehicle to them), or a vehicle's **Design** tab (**Open the Workshop**).
- **Modifications change the stats** as Rigger 2 prints: turbocharging, drive-by-wire, suspensions, armor (+1
  Handling per 6 points), baffles, RAM, turrets, aircraft floats, sidecars.
- **Artwork:** a new vehicle gets its chassis' picture as portrait and token (the closest Rigger 2 or core vehicle, or
  a picture made for that chassis), sized by its Body, rotation locked. Redesigning swaps it only while it's still a
  default, so a picture you chose stays.
- **Weapon mounts** (p.131–135): a design with any mount takes the security- or military-grade Mark-Up multiplier.
  Weapons from the core book, Rigger 2 and the Street Samurai Catalog, Fields of Fire, Corporate Security Handbook,
  Cyberpirates and Neo-Anarchists' Guide go on the mounts (the chargen app's Vehicle Workshop puts them there; the
  Workshop checks them). Missile/rocket mounts carry missiles and rockets only, one item per missile, and change the
  Signature (−1 on a ground vehicle, −1 per two mounts on an aircraft). See [[Rulings]].
- **Drone autosofts** (p.99–100): TAPS Sharpshooter and IPA ClearSight are drone options (design or Customize).
  TAPS adds its Rating to a drone's own Gunnery dice; ClearSight adds its Rating to Perception Tests made with the
  drone, and a rigger jacked in may add it to their Intelligence (up to that Intelligence), never on a combat-related
  test. The Sensors window has a **Perception Test** button for a drone, or for the rigger jacked into the vehicle.
  Subsystem damage reduces an autosoft like any device. See [[Rulings]].
- **Redesigning:** an owner can reopen the Workshop on their vehicle and change the design. Mods added on the sheet
  afterwards are *customizations*: they take space but cost no Design Points, and the Workshop never touches them.
  Redesigning a vehicle that wasn't built in the Workshop asks first and shows what changes.

Step by step: [[How-To Guides|How-To-Guides#design-a-custom-vehicle]].

## Customizing a vehicle
A vehicle that already exists — bought, inherited or designed — takes modifications by the customization rules
(Rigger 2 p.118). On its sheet, **Customize** lists everything it can take with the parts price (Street Index
included), Availability, the Installation Test and its base time, and the room it needs. **Buy** sends the purchase to
the GM's client for approval; the payer's nuyen is taken and the parts arrive on the vehicle ("parts bought": they
don't work yet). **Test** rolls the Installation Test (the vehicle's Build/Repair skill, sometimes Computers or
Electronics too); the card says how long the work takes. When that time has passed in play, **Finish**: the
modification works from then on. Removing a bought modification is final.

The maximum counts what the vehicle already has (a design's levels too), tires matter for suspensions (p.146), and
military-only parts need the GM. See [[How-To Guides|How-To-Guides#customize-a-vehicle]].

![The Customize window beside a vehicle with turbocharging installed](images/customize-vehicle.png)

