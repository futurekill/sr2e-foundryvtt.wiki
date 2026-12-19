# Rulings: where the books needed a call

The system and its modules follow the books as written. Sometimes that isn't possible: two pages print different
numbers, an example contradicts the rule it illustrates, a sentence can be read two ways, or the book simply never
says. This page lists every place we had to decide, what we chose and why, so you can see what is the book and what
is ours, and overrule us at your table.

Each entry names the book page(s), what the problem was (**conflict**, **ambiguous**, **misprint** or **gap**), and
what the software does. Most were decided by the project owner after reading the printed page; the date is when.

Disagree with one, or found a call that isn't listed? Open an issue with the page number: the
[system tracker](https://github.com/futurekill/sr2e-foundryvtt/issues/new/choose), or the module's own tracker
(choose **Wrong or missing book content**).

**Contents:** [SR2E system](#sr2e-system) · [Rigger 2](#rigger-2) · [Cybertechnology](#cybertechnology) ·
[The Grimoire](#the-grimoire) · [Queen Euphoria](#queen-euphoria) · [Cyberpirates!](#cyberpirates) ·
[Rigger Black Book](#rigger-black-book) · [Corporate Security Handbook](#corporate-security-handbook) ·
[Paranormal Animals of Europe](#paranormal-animals-of-europe) · [Fields of Fire](#fields-of-fire) ·
[Street Samurai Catalog](#street-samurai-catalog) · [Open questions](#open-questions)

---

## SR2E system

### Core rulebook (SR2, corrected 11th printing)

- **Luck roll** (house rule, not in the book; 2026-12-18, 0.184.0). At the table's request: roll the Karma Pool rating
  (not what's left) against a TN the GM names, as a luck check. It spends nothing and takes no character modifiers.
- **A spell category focus helps to resist only combat spells automatically** (gap; p.137; 2026-12-10, 0.182.0). The book
  lets its dice "assist in resisting a spell cast by another magician from within that category". The system rolls a
  Spell Resistance Test itself only for combat spells, so a combat focus offers its dice there; for a resisted
  detection, health, illusion or manipulation spell the GM adds the focus dice by hand. Those dice come from the same
  budget as casting and Drain.
- **Armor against bows, crossbows and thrown weapons is Impact** (ambiguous; p.87, p.238; ruled with the GM
  2026-11-25, 0.164.0). The ranged procedure says only "the target's Armor Rating"; the book calls these weapons
  "Impact Projectile Weapons" (p.238) and melee uses Impact (p.100). Firearms and heavy weapons meet Ballistic.
- **Thrown weapons are ranged attacks** (p.87, p.96 — the book, not a ruling; fixed in 0.164.0): they used the
  opposed melee test before. Their ranges are their own Weapon Range Table rows (p.88), not the grenade table.

- **Gear prices: the Street Gear list wins** (conflict; p.254+ vs the rules chapters). The core book prints most gear
  twice and the two disagree (Remington 950: 1,300¥ in the combat chapter, 800¥ in Street Gear; Defiance T-250:
  1,400¥ vs 500¥, both still in the 11th printing). Street Gear is the buying table and the only one with Street
  Index and Availability, so its prices are used everywhere.
- **Karma Pool share of an award rounds up** (conflict; p.190 vs p.191). p.190 says to round "in favor of Good
  Karma"; the Karma Pool's own section (p.191) says the Pool gets one-tenth "(round up)". The Pool's own section is
  followed: an award of 5 is 4 Good Karma and 1 Pool.
- **NPC experience and Threat Rating helpers** (core p.187, p.68; ruled 2026-11-27, 0.171.0; used by the chargen app's
  NPC builder):
  - **Rounding** (gap): p.187's "+10 percent" per two years prints no rounding. Each value is rounded to the nearest
    whole number, halves up — p.68's "Taking the Time" rounds fractions to the nearest whole unit.
  - **Which value grows**: the NPC's own value (an attribute's base, a skill's rating, nuyen); a cyberware or effect
    bonus stays as it is.
  - **Combat Pool bonus**: an NPC field `combatPoolBonus` adds dice to the Combat Pool, for a bonus baked into a stat
    block (an adept's Combat Sense on an NPC made from an archetype). It is 0 for every existing NPC.
- **Treating the wounded** (core p.113, p.115, p.250; ruled 2026-11-27 with the user, 0.173.0):
  - **A runner's Biotech is not a "doctor"** (RAW p.113: "a real medical degree, not just Biotech Skill"). Biotech is
    First Aid and continuous care for organ damage; the Doctoring Table needs a professional.
  - **A medkit for an untrained user** (gap): p.250 says the kit's expert system (Biotech 3) "will advise the user".
    A character with no Biotech who uses a medkit rolls its **3 dice** with no defaulting penalty.
  - **Professional help** (p.115: "better equipped … or with a better Biotech Skill Rating"): after a failed
    stabilization, another attempt needs a higher Biotech than every earlier attempt's, or the GM's "better
    equipped". A failed trauma patch never counts as a medic's attempt.
  - **Karma before Apply**: the medic may reroll or buy successes, then applies; after Apply the test is closed. A
    treatment refused because the wound changed in between refunds its medkit/patch but not the Karma.
  - **The golden hour** (with the healing clock): a wound over an hour old is refused; one with a newer injury inside
    the hour only with the GM's "new injuries" ruling.
- **NPC Threat Ratings in play** (core p.187; ruled 2026-11-27, 0.172.0):
  - **Opt-in per NPC** (p.187 "If using Threat Ratings"): the sheet's "Roll Threat dice" box. Off by default, because
    the schema's default Threat Rating is 1 and an old default can't be told from a deliberate 1.
  - **Every test, every time** (p.187 "any tests" and "always available and need not refresh"): the Threat dice go on
    every test the NPC rolls, in and out of combat — the same reading the system uses for robots. The phrase "available
    for multiple tests within a Combat Phase" is read as "not used up", not as one shared allotment per phase.
  - **Full Defense** (gap): p.103 trades the Combat Pool on the defender's own Attack Success Test for the clean miss.
    A Threat-dice NPC pays the same price with its Threat dice: that test is rolled without them, and the Threat
    successes on its resistance test count toward the clean miss. The same holds in astral combat.
  - Not added to Initiative (p.187). No Karma Pool for NPCs, so Karma dice are unaffected.
- **NPC and critter Essence has no upper limit** (gap; p.217). Critters print values like 2D6 or 8, and Essence
  Drain's cap is per creature type, so nothing caps an NPC's Essence; the GM decides.
- **Spell modifiers** (re-read, 2026-10-24). A whole-book search for what else modifies a Spell Success Test found:
  movement (p.83: walking +1, rough ground +2, running +4) applies to spellcasting; barriers use twice their rating
  against combat spells (p.98), so a combat spell's Ram is compared with 2 × the Barrier Rating; the Moving Target
  Table (p.108) is worded for shooting, so it isn't applied to spells (the GM's "other TN" covers a ruling).
  Grimoire special spells post a "GM resolves" card.
- **Treat and Heal drain** (ambiguous and gap; p.155): the Drain Level follows the subject's PHYSICAL Wound Level only
  (both spells heal physical damage, so a merely stunned subject presents nothing to heal); an uninjured subject
  counts as Light, since the book gives no drain for one.
- **Language skills get two +2s** (ambiguous; p.70, p.74; ruled 0.77.0): every language gets the structural +2 of a
  specialization (a LinguaSoft too, p.248), and one taken at character creation gets a further +2 for a native
  speaker; its family is 4 below the language, at least 1. The other reading (one +2, family at rating − 2) was
  weighed and rejected.
- **An elemental sustaining a spell** (gap; p.142): the Combat Turn in which it takes the spell over is free, then each
  Combat Turn costs 1 Force (a Force 3 elemental holds it for 3 full Turns).
- **A re-called elemental** (ambiguous; p.141): calling a vanished elemental back costs 1 service, and starting aid or
  sustaining again costs another, as every service does.
- **Fast astral movement** (gap; p.146) is offered to astral projections only: the book gives no fast rate for
  spirits.
- **Contact archetypes** (gap): Arms Dealer, Fence, Decker and the other "custom" contacts are invented for the system
  and say so; they once cited p.41, which is a full-page illustration.
- **Removed: entries no book prints** (2026-11-15). The **Launch Weapons** and **Pilot** skills and **Subsonic**
  ammunition came from the system's first scaffold (March 2026; Subsonic's "SR2E p.241" was made up: p.240–241 has
  silencers and suppressors but no subsonic rounds). Searched: every text-layer book, and all twelve scanned books
  OCR'd page by page (Rigger 2, Cybertechnology, CSH, VR2.0, Neo-Anarchists, Missions, Cyberpirates, Rigger Black
  Book, Street Samurai Catalog, Paranormal Animals, Double Exposure, Queen Euphoria). None prints them; "launch
  weapons" appears only as prose (Cyberpirates p.174). So they're gone: grenade launchers use Firearms and missile /
  rocket launchers and mortars Gunnery (core p.75), and the vehicle skills are SR2's own (core p.72). **If a book
  turns up that prints any of them, they come back** — tell us the page.
- **Removed: Fake SIN and Fake License** (2026-12-12). They cited core p.249, which prints neither (checked on a new OCR
  of every core page and on the price lists, p.257–262). A false SIN is now the Neo-Anarchists' Guide's **Forged
  Credstick and ID** (p.103), priced by Rating; Cyberpirates' "False SINs" column only scales a Seattle price by region.
  No book prints a price for a fake license, so there is none (gap): the GM sets one. Owned copies stay.
- **Forged credstick above Rating 13** (gap; Neo-Anarchists' Guide p.103 prints "13+"): the item lists Ratings 1–16 at
  Rating × 250,000¥ from 13. Its Illegal legality is ours; the table prints none.
- **Removed (2026-11-25, 0.164.3): the H&K VP225, a Combat Knife and a Baseball Bat** from the core weapons. Same
  search (every text-layer book; the twelve scanned books OCR'd page by page): no book prints them — a "combat knife"
  and "baseball bats" appear only in prose. A knife for melee is the core **Knife** ((STR)L, p.254). Also from the
  scaffold: an "Ares Light Fire 75", replaced by the printed **Ares Light Fire 70** (p.278).
- **Pole Arm damage: the Equipment Table's (STR)S** (conflict: p.254 prints (STR)S, the melee table on p.101 prints
  (Str + 3)S; ruled 2026-11-25). The Equipment Table is the gear reference the system follows for every weapon stat
  and price; a GM who prefers p.101 edits the item.
- **Mortars use Gunnery** (gap): core p.75 gives Gunnery "heavy weapons … on tripods, vehicle mounts … or fixed
  emplacements"; a man-portable mortar is fired from its bipod as one.
- **Learning a spell** (ambiguous; p.132–133; ruled 2026-09-25): "dice from the character's Sorcery and Magical
  Theory Skills" means both, added; the days (Force ÷ successes, at least 1) round up.
- **An elemental's Spell Defense dice** (ambiguous; p.141): they protect only against spells of the elemental's own
  category.
- **DataSoft price** (gap): the core book prints none ("varies with value of data"); Fields of Fire's Mp × 100¥ is used
  as a floor, and a price the GM enters wins.

- **Vehicle weapon mounts** (p.251–253; ruled 2026-11-26, 0.166.0, used by the chargen app's Garage): a
  description that says a vehicle "can mount" or "can carry up to" N points, or "one or two", allows up to N
  (optional); "has" / "carries" N means it comes with N. Only the Harley Scorpion prints a price per point (1,000¥ per
  firmpoint); every other vehicle's points are in its list price. The Hughes WK-2 Stallion's "armed (two hardpoints,
  two firmpoints) military variants" are a different vehicle: the Stallion the catalog sells has none. A hardpoint
  takes the heavy weapons that fire from a mount (MMG, HMG, Panther Assault Cannon, Missile/Rocket Launcher); the
  missiles and rockets are the launcher's ammunition (cargo), and the under-barrel grenade launcher is an accessory. A
  firmpoint takes "any firearm smaller than a heavy weapon", the Ingram Valiant LMG included (a Firearms weapon in the
  core book).
- **The core Vehicle Weapons** (p.253, p.265; ruled 2026-11-26, 0.167.0): the Autocannon, the Launcher (shipped as
  "Vehicle Launcher") and the Water Cannon are the "special weapons designed for vehicles" a hardpoint accepts
  (p.251). Being designed for vehicles they need no adaptation, so a mount does not double their price. The core book
  prints no range, weight or concealability for them: ranges and weights come from Fields of Fire p.110, which types
  the Autocannon "Cannon" (Assault Cannon ranges) and the Water Cannon "Shotgun" (Shotgun ranges); the Launcher uses the
  Missile Launcher ranges (p.253: "the same missiles as a shoulder-fired launcher"). Where Fields of Fire disagrees with
  the core book on firing mode (it lists the Autocannon SA), the core book wins: "Single-shot firing only". The Water
  Cannon's "no recoil penalty" is recoil compensation 10 (its burst is always 10 shots); its knockdown Strength Test
  (TN 5) is not automated.

### Rigger 2 rules in the system

- **Weapons on Rigger 2 mounts** (R2 p.131–135; ruled 2026-11-26, 0.169.0):
  - A fixed **hardpoint** takes a small arm too. The book says what must go on hardpoints and what can go on
    firmpoints; it never refuses a small arm on a hardpoint.
  - **Pistols and shotguns** don't go in turrets: the Weapon Values Table gives them no value. Tasers count as pistols.
  - **Remote mini, small and medium turrets** (HOUSE RULING): the book prints only the micro's Weapon Value (1); they
    take the plain turrets' values (2, 3, 6).
  - **No doubled price under Rigger 2**: core p.251 doubles a weapon's cost for adapting it to a mount; Rigger 2 p.131
    prices the same adaptation as a Firearm Conversion Kit. A Rigger 2 design pays the kit, never both. Weapons built
    for vehicles need neither.
  - The R2 **Man-Portable Missile Launcher** is a personal heavy weapon: it needs the Heavy kit (p.131: "from pistols to
    man-portable heavy weapons"); Weapon Value 2 (AVM/AVR launcher).
- **Other books' weapons and missile mounts** (R2 p.131–135; ruled 2026-12-03, 0.180.0):
  - **Net guns** (SSC, Corporate Security) have no printed class. They count as shotguns: the Rifle/Shotgun/LMG kit,
    and no turret (no Weapon Value).
  - **Disposable launchers** (FF M79B1 LAW, Arbelast II MAW) can't be mounted: a single-shot tube thrown away after
    firing isn't a mounted weapon. Missiles and rockets go on missile/rocket mounts, never on gun mounts.
  - **Machine pistols** printed among the SSC pistols (Crusader MP, Black Scorpion) are pistols; the **Mini-6**
    ("pistol-style") takes the Pistol kit, the **MGL-12** the Rifle kit; neither goes in a turret.
  - **Missile/rocket mounts print no Design Specifications** (p.133). The section is a sub-rule of Fixed Mounts and
    each system "takes up one firmpoint", so they take a firmpoint's: external 10 points, 0.5 CF, 10 kg; internal
    20 points and 10 kg, with the book's own CF (2 CF of actuators, plus 3 CF per 2 missiles for the whole vehicle).
  - **Boats and hovercraft** follow the ground-vehicle missile rules (Body missiles, −1 Signature); zeppelins, blimps,
    helicopters, vectored-thrust and flying drones follow the aircraft rules (p.133 names only those two kinds).
  - **Roll bars** are needed by a civilian ground vehicle (no security or military multiplier) as soon as it has an
    external missile mount.

- **Drone autosofts** (R2 p.99–100; ruled 2026-12-04, 0.181.0):
  - **Unpriced ratings.** The book prints design and parts costs only for TAPS Sharpshooter Ratings 1–2 and IPA
    ClearSight Ratings 1–3; higher ratings are "at the gamemaster's discretion". The Workshop and the Customize window
    offer only the priced ratings. The GM makes a higher one by hand (drag the item onto the drone, set its Rating,
    charge the price); the rules use whatever Rating the item has.
  - **Design CF 0, customization CF 1**, as printed.
  - **TAPS** helps only a drone firing on its own (its own Pilot): weapon fire, Indirect Fire and area-effect
    attacks. A primary drone is fired by its rigger with their own Gunnery, so TAPS gives nothing (p.100).
  - **ClearSight** never helps a combat-related test (p.100). The new Perception Test button asks whether the test is
    combat-related (ticked when the vehicle or rigger is in a running combat); a chase Relocate is always
    combat-related. A Sensor Test (p.28) is not a Perception Test: ClearSight doesn't add to it.
  - **A drone that no rigger directly controls** makes its own chase Relocate test with its Pilot (p.67), not its
    operator's Intelligence (fixed in 0.181.0).
- **A design can't end below 0** (R2 p.115–117; ruled 2026-11-26, 0.168.0): the book prices raising Speed,
  Acceleration, Load and Cargo up to the power plant's or chassis' maximum, and the Workshop also lets you set them
  below the table's start. The book prints no lower limit; a vehicle with a negative rating is impossible, so Speed,
  Acceleration, Load and Cargo may not end below 0.

**Vehicle design** (ruled 2026-11-07):

1. **Acceleration Increase costs 2 Design Points per +1** (misprint; p.113, p.115). The option entry and Rich's
   example both say 2; Steffi's "25 per point" (p.113) is the Handling Improvement price.
2. **With the Rigger 2 module on, the Rigger 2 Vehicle List supersedes earlier vehicle stats** (p.148+, p.108). The
   system's own compendium keeps the core-book stats.
3. **The Handling floor binds everything** (ambiguous; p.116–117). Smart Materials' −1 counts toward it, the final
   rating never goes below half the chassis' original (rounded up), and the Workshop won't sell a point the floor would
   take away (Rich's example pays for 4 → 2 on top of Smart Materials; only 1 point is buyable).
4. **Cargo Factor stays fractional** (conflict between example and rule; p.113, p.115). Steffi's "rounded up to 2"
   is that example's choice, not a rule; Rich's example ends at 0.5 CF.

**Customizing a vehicle** (ruled 2026-11-07):

5. **Installation time is reported, not clocked** (p.118): the mod waits until its owner clicks Finish.
6. **"Original power plant cost" for engine customization** (gap; p.120) = the plant's Design Points × the vehicle's
   Mark-Up × 100¥ for a Workshop design; the GM enters it once for a production vehicle.
7. **Several skills with no printed way to combine them** (gap): base time ÷ the lowest success count among the
   tests, each of which must succeed. Drive-by-wire sums its successes, as p.124 prints.
8. **Level-8 ECM / ECCM / Sensor costs printed "7.5¥", "2.5¥", "1.25¥" are millions** (misprint).
9. **ECCM levels 1 and 3 (110,000¥, 350,000¥) stay as printed**, although they sit above their neighbours.
10. **Rigger adaptation's parts cost is 2,800¥** (misprint): the stray second "2,500¥" line is ignored.
11. **Tires** (p.146): a vehicle's tire type is modelled. Unset means what the book assumes (dual-purpose with
    drive-by-wire or improved suspension, off-road tires with off-road suspension, otherwise standard). Standard tires
    halve (round down) suspension and Handling mods; performance tires negate off-road suspension off-road; off-road
    tires negate improved suspension and drive-by-wire on-road and halve them off-road.

**Driving, chases and damage** (ruled 2026-11-12/13):

- **The Whiz Kid example** (misprint; p.21): its Driving Test rows (5 +1 −1 +2 +2 −2) sum to 7, not the printed 8;
  the rows are followed.

- **R3-1** A driver defaulting on the Driver Points Open Test rolls the default's dice, with no extra penalty (gap).
- **R3-2** Speeding costs 1 Stress once per Combat Turn spent above the Speed Rating (ambiguous).
- **R3-3** Rigger feedback is resisted with Body, no armour, Combat Pool allowed (gap).
- **R3-4** Passengers resist the collision's damage code (after the rammer's Body × successes cut), even when the
  vehicle staged it away; "vehicle-related reductions" means seat belt / restraint, APPS and crash cage (ambiguous).
- **R4-1** The ECM Test uses the ECM suite's Flux from the p.30 table (rating × 1.5, round up: ECM 3 → 5 dice); the
  p.32 example's "Flux 10" is a misprint.
- **R4-2** A sensor lock and an ECM / electronic-deception result hold until contact is lost (the target hides,
  leaves the transmitter's range, the equipment stops, or the GM clears it), not just to the end of the Turn (gap).
- **R6-1** The Damage Severity Table's Light row (p.86, Table 8), clipped in the scan, reads "+1 target modifier"
  (read from a photo of the printed book).
- **R6-2** Barrage-jamming range = every standard range ÷ 20 (500 + Flux × 100 m at Flux 10+); the restated "× 200"
  is a misprint.
- **R6-3** Engine repair costs 40% of (the vehicle's original cost + engine customization spending); the ".6" is a
  misprint.
- **R6-4** Coasting extends by Acceleration per 2 successes (the rule), not per success (the Gray Ghost example).
- **R6-5** VSTOL takeoff fuel is ×.7 per the table; the Wu Pi example's .8 is the STOL row.
- **R6-6** A Footprint reduction lasts until the GM clears it (gap: no expiry is printed).
- **R6-7** An extended-range missile's collision does its warhead damage, not ram damage (ambiguous).
- **R6-8** An extended-range missile in a chase uses the chase formulas with its Intelligence as the driver's skill,
  no pools, and may Ram once its fixed speed covers the remaining distance (gap).
- **R6-9** Coasting distance is split across Turns in proportion to each Turn's speed (gap).

**Drones and remote-control networks** (ruled 2026-11-13 / 15):

- **R5-1** A drone affiliated this Combat Turn sits out the rest of the Turn (the rule, p.64; the example is not
  followed).
- **R5-2** Breaking deck encryption needs MORE successes than half the deck rating, rounded up (the rule; the p.69
  example's "at least 3" is not followed).
- **R5-3** Reconnecting a lost carrier: base TN 4 plus degradation and damage modifiers (gap; p.72 gives no TN).
- **R5-4** Task Pool dice from an encephalon and a cerebral booster add together (ambiguous).
- **R5-5** Regenerating a channel degraded by several intruders: each Regenerate action targets one intruder's boxes,
  at that intruder's TN; the rigger picks which (gap).
- **R5-6** Blocking an intrusion uses p.31's ECCM Test with the intruder's protocol emulation rating in place of the
  ECM rating; cancelling all its net successes ends the bogus object (gap).
- **R5-7** Task Pool dice on an equipment-rolled test (interception, MIJI, regeneration, footprint) are capped at the
  character's Electronics (or the Control Systems / Electronic Warfare concentration in use) (gap; R2 p.16).
- **R5-8** A group command is ONE Comprehension Test at the lowest Pilot in the group, its result for every drone;
  IVIS successes add to that one test (ambiguous; p.66–67).
- **IVIS Test defaults** (conflict; R2 p.66 vs Shadowrun Companion p.48; 2026-11-15). R2 says Skill Web modifiers
  apply when a rigger defaults to the Tactics Concentration or Military Theory; the Companion also says using your own
  general skill for a specialization's task carries no modifier. R2's specific instruction wins: Vehicle Tactics at
  TN 5, the Tactics Concentration at TN 6 (+1), Military Theory at TN 8 (+3).

### Virtual Realities 2.0 (optional Matrix)

- **Damaged utilities**: filled boxes map 1 = Light, 2 = Moderate, 3+ = Serious, using the Condition Monitor Table's
  counts; Deadly also uses 6 (gap).
- **Grids** (ruled 2026-11-04): console access halves Access Rating and Security Value in Access Tests, rounded up
  (gap); leaving a network counts as a Graceful Logoff, in both directions (ambiguous); the jackpoint trace modifier is
  read literally, as `max(2, Detection Factor − trace)` (ambiguous).
- **Frames** (ruled 2026-11-05): the Loading Rating (sum of ratings ÷ 2) rounds up, and so does the loading test's TN
  (the average rating) (gap). A smart frame keeps its own security tally on its host, and Trace IC can't trace it
  (it has no jackpoint of its own); a basic order needs the decker logged on to the frame's host (gap).
- **Command sets** (ruled 2026-11-06): a complex set's program is created with no test (the book gives it no rating,
  so a test would need an invented TN); its upload is timed like a frame's (gap).
- **Crashing a construct** adds its highest program rating to the decker's security tally (gap: the book doesn't
  say).
- **Cascading IC** (gap; p.51): the table's percentage limits round down.
- **Penetration** defeats a decker's Shield as well as an icon's (ambiguous; p.104); shield and shift add +2 to the
  attack's TN; a chaser negates shift and adds +2 against shield (+4 in all); penetration defeats shield and adds +2
  against shift (+4 in all) (p.50, p.103–104; ruled 2026-10-30).
- **An SK's sample pool** (misprint; p.141): "Pool: 9 to 17" for MPCP-8 is 9 to 14 (MPCP + 1D6).
- **Math SPU in the core Hacking Pool** (gap; Shadowtech p.52 with core p.84): the core pool reads the Computer
  skill's rating, so half the SPU's rating is added to the pool directly.
- **Encephalon Task dice into the Hacking Pool** (p.19): only the encephalon's dice move (not a cerebral booster's),
  and they MOVE (they leave the Task Pool), so the same die is never spent twice. They move only when the Hacking Pool
  exists (MPCP above 0). "Own skill" is the Computer rating you bought, not a chip's.
- **Multiple Improvements** (optional, p.19): the system uses "the highest bonus"; there is no player choice. The
  metatype, edges, shapeshifter forms and losses are not improvements; the SPU's half rating is one candidate.

### Cybertechnology rules in the system

- **CCSS table** rounds down to a row: 6+ → DL1, 4–5 → DL2, 1–3 → DL3, 0 → DL4 (gap; ruled 2026-10-22).
- **Incompatible move-by-wire combinations**: the adrenal pump and suprathyroid stop working with move-by-wire; every
  other combination is warned but still counts (ambiguous).
- **TLE-x episodes** are switched on by the GM per scene (Initiative −2, Reaction −1D6); its Perception and social
  effects are reminders (gap). **Seizure damage** is 6M Stun, resisted with Body only.
- **Social TN from Essence loss**: a loss of .5 or less is +0, otherwise half the loss rounded up (1 → +1, 2.4 → +2)
  (gap); applying it is a world setting.
- **Muscle replacement / augmentation discounts** count only FULL cyberarms and cyberlegs, 20% each; for muscle
  augmentation (bioware) the discount comes off its Body Cost (ambiguous; p.57).
- **Adrenal pump + reaction enhancer reductions add**, floor 0% (a cyberleg and an enhancer give 65% off).
- **Suprathyroid** is reduced only by major replacements (full cyberarms/legs −15%, cybertorso −20%); its +1s round
  to 0, so one such replacement makes it useless (ambiguous).
- **Several enhancement types on one limb**: the first type pays list price, every later type +10%, and types bought
  together both pay +10% (gap; ruled 2026-10-21).
- **Body enhancement** is one item per limb pair, priced once (75,000¥ a point), counting only while the pair is
  complete (gap).
- **Unarmed Power**: the cyberhand/foot bonus and bone lacing don't stack; the higher applies.
- **Trolls get no free Strength points**: every point above the troll base 8 costs .4 Essence (ambiguous).
- **Secondary wound effects** (cyberware damage) are recorded as reminders and change no rolls; dermal sheathing uses
  plating's degradation check, only on Deadly wounds, with sealer within 12 hours as its "bonder" (gap; 2026-10-22).
- **Cybermancy's social modifier replaces the cyberware social penalty** (conflict; p.83 vs p.58): a cybermantic
  character takes p.83's Charisma modifier whatever the cyberSocial setting, never both (none when intimidating).

### Shadowtech rules in the system

- **Bioware damage** (ambiguous; Shadowtech p.6; ruled 2026-10-28): only Serious or worse switches bioware off (until
  healed below Serious); Light and Moderate leave it working. It is an optional world setting, off by default.
- **Addiction rest is measured in weeks** (gap; Shadowtech p.85–88; ruled 2026-09-26). The rest period equals the
  Addiction Rating, but the book gives no unit; weeks fits the context best.
- **Hyper and MAO durations** (gap; Shadowtech pp.99–100): the Body Success Test that shortens them prints no TN; it
  uses SR2's default, 4.
- **Enhanced Articulation's +1 die** applies to every Active Skill test, Sorcery, Conjuring, Etiquette and
  Negotiation included (ambiguous; the book says "any Success Test involving an Active Skill"; read as written).
- **The Reflex Recorder's die joins a defaulted test too** (ambiguous; Shadowtech p.27; ruled 2026-11-20). The book
  gives the learned skill "+1 die to all future Success Tests" and sets no minimum rating, so the die is added however
  the test is rolled (trained, a concentration, or defaulted), but never to a skill a chip supplies. It sits with the
  other passive dice (Improved Ability, Enhanced Articulation), which every skill test takes, Matrix (Computer),
  electronic warfare (its dice limit), First Aid (Biotech) and spell learning included; a skill used as a target
  number or a pool's cap stays its rating. Spell learning is one test of two skills: the larger of their passive dice.
- **The synaptic accelerator beside wired or boosted reflexes** (ambiguous; Shadowtech p.28; ruled 2026-11-20). The
  book says they are incompatible and "cannot be combined with either to produce greater effects", but not which one
  works. The system keeps the cyber reflexes: while any wired or boosted reflexes work, the accelerator adds no
  Initiative dice (the move-by-wire panel says so). A reflex trigger that switches the wired reflexes off lets the
  accelerator work again. With move-by-wire, Level 1 is still only a warning ("triple cost", Cybertechnology p.57): the
  GM charges the difference. The chargen app refuses the combination at creation.

- **Encephalon Intelligence** (ambiguous; p.49 says "for certain Technical, Knowledge, and B/R Skills"): skill tests
  do not roll Intelligence, so it is a general Intelligence bonus (ruled 2026-12-03).
- **Math SPU "Sciences"** (gap; p.52): the core book's science Knowledge skills — Biology, Physical Sciences,
  Psychology, Sociology. Mathematics (a GM-made Knowledge skill) gets the full rating. Only on a skill you have.

### Shadowrun Companion rules in the system

- **Shapeshifter regeneration** heals Stun as well as Physical damage (conflict; Companion p.37 says "Damage boxes",
  core p.227 "wounds"; ruled 2026-10-29).
- **Shifting to animal form removes installed cyberware** automatically (Companion p.38: the body "rejects all
  cyberware as soon as they shift").
- **A shapeshifter starts with a Karma Pool of 1** (gap; core p.47 gives the second point to metahumans, and a
  shapeshifter is not one — Companion p.38; ruled 2026-11-19, it was 2 before). It also gets **no free contacts** at
  creation (Companion p.38): the creation budget charges 5,000¥ for the first one.
- **Contact levels at creation** (gap; Companion p.62, core p.43; ruled 2026-12-12). A contact is Level 1, a buddy
  Level 2, a Friend For Life Level 3. Level 3 is a Level 1 contact, free or bought, raised for 10,000¥ (3,000¥ + 7,000¥,
  the book's example). Level 2 is the buddy: 10,000¥ and one only, because the Companion says Level 2 contacts "are
  considered buddies" at creation; a free contact can't become one for the 3,000¥ the example could suggest.
- **Metavariants keep the base metatype's priority and maximums** (gap; Companion p.39 lists only exceptions to "the
  standard … racial modifications"; ruled 2026-11-19). Their Hostile reaction and allergies are notes on the sheet,
  not automated; the Cyclops' +2 TN on ranged attacks is automated.
- **A shapeshifter's human-form modifiers count as racial** when pricing Improved Physical Attributes (gap; adept
  powers work only in human form; ruled 2026-11-19).
- **Edges and Flaws: Addiction is worth −1 to −4** (conflict; the p.35 table lists components −1/−1/−2, the text says
  "−1 or −2"; the table wins; ruled 2026-11-19). "Variable" Edges and Flaws take any whole value from 1 to 6 or −1 to
  −6 (p.23's limits). Each quality is taken once (per attribute or per subject where the book allows more; p.23
  "cannot be combined").

---

- **The Karma Pool refreshes once per encounter** (p.191, "every scene or encounter"): at combat end and from the
  Refresh Karma Pool macro. A dice-pool refresh (each action, each Combat Turn, the sheet's Reset Pools button) does
  not return Karma (it did before 0.178.0).
- **Team Karma Pool** (p.191: it "refreshes every scene or encounter, in the same way as a personal Karma Pool"): a
  point drawn and not used returns at the refresh; a drawn point that buys a success is lost for good, like a personal
  one. A contribution burns the giver's own capacity. The old single number converts at load by value (the points
  characters held then count as drawn).
- **The active GM writes every Karma spend** (design, not a book rule). A GM must be connected for Karma, as for
  vehicle damage. Known limit: if the active GM changes in the middle of a spend, that one spend can be lost or
  repeated (no server compare-and-set); each write checks first that its client is still the active GM.
- **Extended Missile Parry and Karma** (design): the protector does not own the attacker or the target, so the
  protector's client may not close the attack to Karma; the catch reads the live total. The target's own parry closes
  it.

## Rigger 2

- **The security rigger** (R2 p.77–80; ruled 2026-11-27):
  - **Access steps in order** (p.80): tap (skipped at an open slave port, the GM's mark), decrypt (only an encrypted
    system; Amber/Red are always encrypted per the Vigilance table), protocols (only once the GM marks them known). A
    failed TAP has no stated consequence, so none is applied; a failed decrypt or protocol test puts the system on alert.
  - **Opposed Willpower Tests** in rigger combat use the opponent's Willpower as the TN (the core book's opposed-test
    rule); a tie deals nothing.
  - **Initiative**: rigger combat keeps its own order (both riggers' rigged Initiative, every tenth phase as
    standard; a tie acts the defender first). A used-up Combat Turn re-rolls on the next attack.
  - **A decker's software** (p.80: "the software to run it"): no program item exists for it, so the GM confirms it's
    running (a mark per system) before the decker's access steps and combat.
  - **A decker's Control Pool** (⌈emulation ÷ 2⌉) is kept on the combat record per Combat Turn (a decker's sheet has
    none); it can be added to the Willpower and the Body test.
  - **The CCSS's own radio decryption** is equipment shown on the system for the security rigger's standard radio
    tests (core p.184); nothing automates radio traffic.
- **Advanced options, Part 6b** (R2 p.87–90; ruled 2026-12-02, each behind its own optional setting):
  - **Footprint, Josie's example** (conflict, p.87–88): her deck and radio make Flux 8 + 6 = 14 (Footprint 1), but the
    reduction example then starts from a total of 10. The system always starts from the live transmitters' Flux; the
    example is followed only for its arithmetic (−1 Flux per success; rounded to the nearest whole number).
  - **Hot mike jamming** (gap, p.90): only a remote-control deck jams this way (the system has no radio-to-network
    jamming path). The deck's Flux is the jammer's dice and its rating stands in for the ECM rating in the defender's
    target number.
  - **Barrage jamming** (gaps, p.90): it needs an ECM suite (not hot mike). The jammer chooses which opponents'
    networks to hit; an unknown distance counts as in range (as for interception). The boxes land once, when the
    barrage is made; the Signature reduction lasts until the rigger stops or the ECM is switched off. Excess reduction
    below the floor of 2 cancels ECM and electronic-deception raises against the jammer.
  - **Pre-programmed commands** (gaps, p.89): memory and time are not rounded; the GM marks a program ready when its
    hours have passed. The programming dice are the Computer skill's Non-Matrix Programming specialization, else the
    Computer skill.
  - **Breaking a missile's lock** (gap, p.88): outside a chase, the Hide Test uses equal Maneuver Scores and normal
    terrain; in a chase, this Turn's Maneuver Scores. An attempt the GM voids (never rolled) does not count toward the
    +2 per further attempt.
  - **CRD server** (ambiguous, p.89): "the CRD counts as one of the subscribers", so the server network allows one
    subscriber and one affiliated drone fewer. The server deck runs no network of its own while it serves.
  - **Partial MIJI** (gaps, p.90): MIJI on a network now needs its deck within the intruding device's range (the
    book's "normally"); out of range, the drones counted are those at a KNOWN distance within range. A partial
    meaconing or intrusion that fills a drone's command channel hands the intruder that drone's command; a partial
    interference passes each drone whose system channel reaches 10 to the winner's network until it leaves the
    winner's range, when it returns to its own network. An intruder who loses a partial contest takes the boxes on its
    own system channel as in a normal contest.
  - **Extended-range missiles** (data gaps, p.89; ruled 2026-12-02 with the user): the system records no missile
    range, so a guided missile launched at a chase target more than 2 km away flies as an extended-range missile; it is
    anti-air (5,000 m/turn) against an aircraft target, anti-surface (1,000 m/turn) otherwise. Its Ram test is its
    attack test: the warhead's damage is staged by the Ram's successes.
  - **Back-up channels** (gaps, p.89): an intruder naming the busy carrier in an Interception Test takes the −1; two
    channels on one carrier are blitzed once (one multi-channel MIJI cannot hit the same carrier twice); a closed
    channel cannot be regenerated or reconnected until the move ends.
- **The Vehicle List supersedes the core stats** while the module is on (see the system's design ruling 2).
- **Ambiguous Vehicle List templates**: where a row's template could be several chassis, a per-row choice is recorded
  in the generator (e.g. the Hughes "Utility" is the utility helicopter).
- **Folding Bench Seat**: no design load is printed; it uses the standard bench seat's 150 kg (gap; p.143).
- **Customization TNs that divide** (gap): where the book prints no rounding, the TN rounds up like its neighbour's
  (concealed armor, p.127).
- **Unprinted customization fields** (Secondary Controls, Life Support, Ejection Seats, Sidecars, Tires: some Max,
  Availability or Street Index cells) are left blank, never invented (gap).
- **Robots** (ambiguous; p.67): the Vehicle List marks no vehicle a robot, so each is ruled. The **MK-Guyver Search
  and Rescue Robot is a robot** (ruled 2026-11-15): Reaction 2 × Pilot (6), its own Initiative (Learning Pool + 1 dice),
  and its printed Learning Pool of 2 for Search & Rescue stands although p.67 says a robot's pool equals its Pilot (3).
  The Wolfhound, which also prints a scoped pool, stays a drone with a printed pool.

## Cybertechnology

Rulings on printed conflicts live in the module's `data/rulings.tsv` (ruled 2026-10-20/21) and in each item's notes:

- **Optical Scanning Emitter**: the description page's Cost 2,500¥, Availability 8/2 weeks, Street Index 2; the
  master table prints those columns swapped (misprint).
- **Laser Designator**: range 4,000 m, as both tables print; the text's "maximum range 1,000 meters" is treated as
  the misprint (conflict).
- **Eye Dataport levels** (gap): Level 1 is .25 Essence / 2,200¥ (DFR 25), then each level adds .05 Essence and
  doubles the price, to Level 4 at DFR 100.
- **Tactical Computer Levels 3 and 4** ship with the printed "Estimated" Essence (4.5, 5) and 0¥; the price is
  CLASSIFIED in the book, so the GM sets price, Availability and Street Index (gap).
- **Automatic-Medication System**: the row's stray "3P-CC" (an extra column) is its legality; 15,000¥ a refill;
  Availability and Street Index NA as printed (misprint).
- **Spur damage** (gap, 2026-12-14): Cybertechnology prints no damage for spurs (table p.97–98). They use the core
  melee table's **(Str)M** (SRII p.101). The oral spur is "treat as a cyberspur" (p.25), so it is (Str)M too.
  Spurs, razors and hand blades roll **Unarmed Combat**, which "governs the use of … implant weapons" (SRII p.70), to
  attack and to defend.

## The Grimoire

Where a spell's entry and the Table of Spells disagree (ruled 2026-10-18):

- **Stun Bolt** keeps the entry's drain, [(F ÷ 2) − 1]S (the table prints D).
- **Spell Barrier** takes the table's drain, [(F ÷ 2) + 1]M (the entry prints +2M; p.125 says the anti-spell barrier
  drains less).
- **Stabilize** is reprinted revised, so it ships as "Stabilize (Grimoire)" beside the core spell.

The new adept powers (p.34; ruled 2026-11-25, sr2e 0.162.0):

- **Enhanced Centering is one purchase per category.** p.34 prices it "per Skill Category" (1 per Special Skill), so
  each item covers ONE category or Special Skill, chosen on the power; a second category is a second item. A level above
  1 is reported and counts as 1. Its effect is Centering against penalties on that category's tests (0.163.0; weapon
  attacks 0.165.0).
- **Body Control's dice** are added to the Body test on a toxin or drug card. Gas from a weapon is rolled as normal
  damage resistance: the GM adds the dice there (Misc Dice).
- **Attribute Boost and Suspended State** have buttons on the power's chat card (0.163.0); **Missile Parry** a button on a
  bow's or a thrown weapon's damage card (0.164.0).
- **Missile Parry's target number** (0.164.0): 10 − the attack's base range target number from the core table (4/5/6/9,
  p.88). The Grimoire's own example (long range = 8) follows an older table; the core table wins. A catch needs MORE
  successes than the attack (ties to the attacker) and closes the attack to Karma. A protector's 3 m (Extended) is the
  distance between token centres on the attack's scene.
- **An adept's Centering on skill tests** (p.44; ruled 2026-11-25, 0.163.0) is declared in the roll dialog ("Center
  first"), not automatic: it costs a Free Action, which the system doesn't track. It covers the sheet's skill rolls
  ("Roll a Skill…" and chipped skills included) and, since 0.165.0, weapon attacks. Vehicle tests, First Aid and the
  other specialised rolls don't offer it: the GM applies Centering by hand there. It reduces the modifiers the system adds (wounds,
  sustaining, drugs…) and a defaulting penalty; reduction left over is printed for the GM's own situational modifiers,
  which are part of the TN typed in the dialog and which the system can't tell apart.
- **Centering on a weapon attack** (p.44; ruled 2026-11-25, 0.165.0): "it does not reduce the actual target number
  itself". The range bracket SETS the base target number (core p.88: 4/5/6/9), so range is never reduced; every other
  positive modifier is a penalty and is: recoil, visibility, cover, movement, a called shot, multiple targets,
  defaulting, a damaged weapon, an accessory's penalty, the character's own modifiers. A bonus (aim, a smartlink, a
  laser sight) doesn't offset a penalty first. Friends in melee (p.101) is ONE modifier: only its net is a penalty.
- **Attribute Boost's duration** is counted in Combat Turns (Foundry rounds) from the turn it starts; out of combat,
  the card's End button ends it. Its "not compatible" rule refuses the boost while working cyberware or bioware, or a
  spell, raises that attribute.
- **Suspended State** doesn't slow the healing clock's bleeding: its card gives the factor and the GM applies it.
- Adept powers on an **NPC** do nothing automatically (NPC stat blocks are printed), as with the core powers.

## Queen Euphoria

- **Vehicles use the SR2 compendium entries** (ruled twice, 2026-08-02 then 2026-08-03). The adventure prints 1st
  edition vehicles. The first ruling applied core p.283's conversion (armour × 3); the second, which supersedes it,
  uses the existing SR2 entries for the Nightsky, Americar and PRC-42B Wasp, as every weapon in the module was
  converted. The Americar keeps the catalogue's 20,000¥ and stats, not the adventure's.
- **Insect spirit forms** (re-ruled 2026-12-17; supersedes the 2026-08 ruling). The book contradicts itself: "Insects
  Among Us" (p.54) gives a manifested ant Immunity to Normal Weapons against ranged attacks, armour of twice its Force,
  and has mundane melee roll Willpower; the stat blocks (p.51–52) print True Form armour of Force × 1 and no immunity.
  Ruling: **manifested True Forms have SR2 Immunity to Normal Weapons** (core p.227), armour 2 × Essence against
  ordinary weapons (6/6 at Force 3, 10/10 at Force 5, set on the actors); spells, weapon foci and insecticide get past
  it. **Flesh Forms are as printed** (no immunity, no armour; Flesh Soldiers fight with Unarmed Combat 3). **Melee uses
  ordinary skill**; the Willpower rule is not used.
- **Euphoria can't be saved** (p.53, as printed): the module's journals no longer describe the climax as a rescue.
- **Gaps filled and labelled**: the exterior map is original (the book prints no exterior plan); an NPC whose gear the
  book doesn't list takes the archetype's gear the adventure tells you to use; a petrifying spell's drain and target are
  modelled on SR2's Control Thoughts (the nearest Manipulation spell in power), resisted with Body, and its notes say
  so.

## Cyberpirates!

- **The ancestor spirit's attack** rolls Force dice (gap; p.152 names no attack skill): the core water elemental's
  unarmed Stun attack uses Force too.
- **Ship rules** stay as reference journals in the book's own terms (Hull, Bulwark, Sonar, Accommodation, Depth); they
  aren't converted into vehicle stats.
- **Token sizes** are estimates: the book prints no dimensions.

## Rigger Black Book

- A 1st-edition book, converted with the core book's official conversion (SR2 pp.277–284): armour × 3 (0.5.0).
- **Bergen (Cargo Module)**: the book prints no Pilot; the cost sits under that column, checked against a photo of
  p.36.

## Corporate Security Handbook

- **Legality isn't printed** in the catalog, and the items say so rather than guessing.
- **Tilt-wing Acceleration isn't printed**; the sheet holds the cruise speed of the printed 170/350.
- **Enhanced Perception's three tier items are priced together** (p.104; ruled 2026-11-25). The book prices each +1
  by the bonus against the racial maximum Intelligence; the module ships it as three tier items. The system sums the
  levels on all of them and prices that total by the table, so it doesn't matter which tier item holds a level. The dice
  go only to Perception Tests: an Intelligence roll marked "Perception Test", the reflex check, the fat-bacteria search
  and a chase relocation.

## Paranormal Animals of Europe

Notation the book uses without defining (conventions, in the module's docs/NEEDS-CAPTURE.md): Quickness "N×M" is
Quickness N with a ×M movement multiplier; Body "N/A" is Body N with Hardened Armor A; an "N/M" attribute uses the
first value; Reaction "N*" / "N**" means 2D6 / 3D6 Initiative dice; "(A)" Essence means dual-natured.

## Fields of Fire

- **Smoke grenades** are printed on p.48 (Smoke and Smoke (IR)) with their rules on p.85: a grenade's cloud has a
  10 m radius for 2 minutes in still air. (They were listed as unprinted until 2026-11-15: the table's row just says
  "Smoke".)
- The vehicle "B/A" column is Body/Armor (confirmed); firearm ranges follow the FF Weapon Range Table (p.87).
- **Tracer rounds, the −1 TN per tracer** (p.51; **ambiguous**, 2026-11-15): "cumulative with every third round fired
  (−1 after first three, −2 after six…)" doesn't say over what span. We count the tracers in the burst being fired: a
  10-round burst beyond Short range is −3 for a shooter without a smartgun link.
- **Tracer rounds, the clip** (p.51; **gap**, 2026-11-15): the book loads a tracer every third round of a clip but
  doesn't say how the 75¥ price splits between tracers and the ordinary rounds around them. The Tracers item stands
  for tracer-LOADED rounds, priced per 10 and loaded like any other ammo; every third round fired from it counts as a
  tracer.
- **Tracer and EX Explosive prices** (p.51; **gap**): the table prints 75¥ and 100¥ without a unit; like the core
  book's ammunition table we read them as per 10 rounds.

## Street Samurai Catalog

- **Scramble Breaker HD** has no Levels 8–9: the book prints none, so none are offered (gap).
- **Netguns** (p.72): escaping the net is the same test once per turn, its TN falling by 1 for every turn entangled
  (ambiguous: read as a TN modifier); the victim must beat twice ALL the attacker's successes (ambiguous: "extra
  successes"; ruled 2026-10-16). The astral FAB-NG (Corporate Security Handbook p.103) works the same way.

- **Selling gear** (p.188): the GM picks, with the *Selling gear* world setting, between refunding what was paid (the
  table's long-standing house rule, the default) and the book's fence: 30% of the list value, 5% per extra Negotiation
  success, between 10% and 50% (ruled 2026-11-19).

- **Karma awards** (p.190–191): one-tenth of Total Karma, rounded up, is the Karma Pool (p.191 over p.190's "round in
  favor of Good Karma"); an award adds the rest to Good Karma (the Award Karma macros used to add the whole award).

- Unreadable or missing cells were resolved from photos of the printed book (docs/NEEDS-CAPTURE.md lists each); where
  the book prints nothing (e.g. a riot shield's Impact), nothing is invented.

---

## Open questions

Calls not yet made; until then the software does what's described.

_None open right now._

