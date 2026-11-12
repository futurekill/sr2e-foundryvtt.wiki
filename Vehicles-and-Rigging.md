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
Vehicle List. Vehicle combat (Position, Ram, Escape, Crash) stays the core rules for now, and says so.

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

## Rigging
A rigger with a vehicle control rig links to the vehicle, takes **Control** of it, and toggles **jacked in**:
initiative switches to the rig's bonuses (Reaction +2 and +1D6 per level), less the worst damage among the vehicles
under control (p.106). The Control Pool (Reaction + 2 per rig level) adds at most the skill's rating to a test
(p.85). Set a manual rig level on the Vehicles tab if the character has no Vehicle Control Rig item.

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

