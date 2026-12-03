# The Matrix

The core-book Matrix is implemented: persona attributes, system operations with
alert escalation, cybercombat against IC, Host actors, and dump shock. The full
reference is [docs/MATRIX.md](https://github.com/futurekill/sr2e-foundryvtt/blob/main/docs/MATRIX.md).
An optional *Virtual Realities 2.0* ruleset is in the world settings (see below).

## Decking from the sheet
Equip your cyberdeck on the Gear tab (that makes it the active deck; the Matrix tab
uses its ratings) and toggle **Jack In** on the Matrix tab. Run system
operations, Matrix Perception and programs from there; attack IC with your attack
programs. Link IC to a Host (each IC's sheet) and the Host's Security Code applies.

## Jackpoints: going into the Matrix on a map
For a Matrix map the decker's view moves to, while everyone else stays in meat
space:

![Jacking in at a desk terminal](images/jackpoint-jack-in.gif)

**GM setup, once per location**
1. Make a separate **Matrix scene** with an entry Region.
2. On the real scene, draw a Region over the terminal or data port and add the
   **Matrix jackpoint** behaviour. Point it at the entry Region; optionally name it
   and link the Host.
3. That's all: each decker's persona token appears in the entry area when they jack
   in, and goes when they jack out. (You can still place and mark one by hand from its
   token HUD; a hand-placed persona is used instead and stays.)

**At the table**
- The decker stands in the jackpoint and clicks **Jack in** on their token HUD.
  Only their screen switches to the Matrix scene; their body stays on the map with
  a cyan outline.
- **Jack out** (on the persona or the body), being dumped, or the GM switching off
  Matrix mode brings them back.

![A decker jacks in with no persona placed: it appears in the entry area, and goes on jack-out](images/persona-tokens.gif)

**The persona's look.** Set an optional **Matrix icon** in the Persona box on the
decker's Matrix tab (Virtual Realities 2.0 p.84: the icon is the persona's MPCP
iconography). Blank uses the token image.

![The Matrix icon field in the Persona box](images/matrix-icon.jpg)

Player characters with linked tokens only; NPC deckers use the sheet toggle. Every
field, step by step, with screenshots: [How-To Guides](How-To-Guides#set-up-a-matrix-jackpoint).

## The Virtual Realities 2.0 ruleset
**Settings → Matrix ruleset → Virtual Realities 2.0** (the GM; every client reloads).
Core Rulebook is the default.

- **Hacking Pool** is (Intelligence + the deck's MPCP) ÷ 3, rounded down (VR2.0 p.18), instead of the core Computer +
  Reaction. Intelligence counts its cyberware and magic boosts. (System 0.147.1; before that, VR2.0 used the core pool.)
  A Math SPU adds half its rating to that Intelligence. With an encephalon and a slotted Computer activesoft rated at
  least your own Computer, the encephalon's Task dice move into the Hacking Pool (p.19). The optional setting **VR2.0
  multiple improvements** counts only the largest Intelligence bonus.
- **Hosts** get five subsystem ratings (Access, Control, Index, Files, Slave) and a
  Security Value (left at 0, it is the System Rating).
- **System Operation** is a System Test: your Computer against the subsystem, minus
  the loaded utility the operation uses (Deception for a logon). The host rolls its
  Security Value against your Detection Factor; you need more successes. The host's
  successes go on your **security tally** for that host, shown on your Matrix tab and
  the host sheet. What the tally triggers is the GM's call.
- **Matrix Attack:** pick the host and whether the target is intruding or legitimate.
  An attack utility needs a Damage Level (L/M/S/D), which also sets its size; the
  dialog asks once and saves it. The target clicks **Resist (Matrix)**. Ten boxes
  crash an icon, and a crashed persona dumps its decker.
- **Decks** have an ASIST mode (hot, cool or tortoise), *DNI only* and *ICCM*. They
  change Matrix initiative, simsense overload from white or gray IC, and dump shock.
- **Jacking out** offers a **Graceful Logoff** (its System Test; a success means no
  dump shock) or a plain jack-out. A plain jack-out or a crash posts a dump-shock card:
  Stun damage, resisted with Body and no armour.
- **Maneuvers** (target an icon, then *Maneuver*): evade detection, parry, or position
  for your next attack. **Improvise** builds a one-shot attack from Bod and Evasion points.
- **Utilities wear:** Armor after a hit gets through, Shield and Medic per use. *Swap
  Memory* on the program row loads a fresh copy.
- **IC** can be set to a VR2.0 program (killer, or an acid/binder/jammer/marker crippler)
  with shield, shift or armor defenses. When your attack crashes IC, choose *Suppress*
  (−1 Detection Factor) or *Let it register* (+its rating to your tally).
- **Hosts** can carry a Probe rating and a **security sheaf**: steps that whisper the GM,
  or raise the alert, as your tally climbs.

### The rest of the IC (VR2.0, system 0.116.0)
**A GM must be online** while deckers are in the Matrix under VR2.0: the GM's
client resolves connections, IC attacks and jacking out. Anything waiting for it is
listed on the decker's Matrix tab.

![A decker's Matrix tab under VR2.0](images/matrix-tab-vr2.jpg)

- **Jacking out** is a request. Dump shock (unless you finished a **Graceful Logoff**,
  which now runs its System Test) posts once. While connected you can't switch decks.
- **Black IC** (set an IC's program to *Black IC*): its first hit locks you in.
  - **Resist** rolls twice: your icon's Bod and your body (Body, or Willpower against
    non-lethal or psychotropic IC). Hardening comes off the Power.
  - To leave, **Jack out** offers *Willpower (rating)*, or *Pull the plug*. Either way
    the IC makes one more attack, which the GM rolls.
  - With your icon down you can only try to leave, and the IC is +2.
  - If it kills you, it takes a shot at your MPCP as you drop.
- **Psychotropic IC** can leave a condition (cyberphobia, Judas, Matrix maniac,
  positive conditioning). It's listed on the Matrix tab with a **Recovery test**.
- **Gray IC:** blaster, sparky, rippers and tar pit damage the *deck*, which shows
  "chip damage" until the GM fits a **New MPCP chip** or **New persona chip**.
- **Tar baby / tar pit:** after your System Test the GM may have tar strike the utility
  you used. A crashed utility comes back with *Swap Memory*. A corrupted one needs
  **Reload** after jacking out.
- **Trace IC:** when it hits, the GM clicks **Start location cycle**.
  - Your Matrix tab counts down the turns.
  - **Relocate** (a Simple Action) spoofs a turn; **Keep frozen** holds it, at a point
    of Detection Factor.
  - When it finishes, IC attacks on you are −1 TN, your tally gains +1 each time, and
    the GM gets the security response times.
- **Data bombs, scramble, worms and traps** come up on the GM's card after the System
  Test that triggers them. New operations: Analyze IC, Icon and Subsystem; Decrypt
  Access, File and Slave; Disinfect; Redirect Datatrail; Defuse.
- **Host shutdown:** a sheaf step, or **Start shutdown** on the host sheet, counts down.
  Everyone still on it is dumped, and it refuses connections until **Reset**.

### Optional IC: expert, cascading and party IC (system 0.126.0)
Each is a choice on the IC's own sheet. IC that don't use them behave as before.
- **Expert IC** shifts 1–3 dice between its attack and its damage resistance.
- **Cascading IC** gets better as the fight goes on.
  - Each missed attack adds 1 to the Security Value it attacks with.
  - Each hit you fully shrug off adds 1 to its rating.
  - It starts over when it crashes or the GM clicks **Reset**.
- **Party IC:** select IC tokens and use **Form party IC with selected**. A party of N attacks at +N TN, and you hit a
  member at +N unless you tick *Area-effect utility* in the attack dialog.

### Constructs, and Shield against black IC (system 0.127.0)
- **Constructs:** tick *Construct* on an IC and add its programs: one icon, one Condition Monitor.
  - It attacks with the program the GM picks, rolling the host's Security Value plus Threat dice.
  - The sheet checks the build limits. When its monitor fills, every program stops.
- **Shield against black IC:** when a black IC hits you, you may use Shield first. If Shield cancels every success, the
  attack stops: no damage and no hold on you.

### Utilities (system 0.128.0)
- **Black Hammer / Killjoy:** your own black IC.
  - A hit hooks the target, so jacking out takes them a Willpower test and gives you one last attack.
  - The hook lets go when you crash or jack out.
- **Track:** a hit their Evasion can't match locks onto their datatrail, like trace IC. **Relocate** breaks it.
- **Hog:** a virus that drains the target's best program, then the next, every Combat Turn. Purge it from the Matrix
  tab, which costs the infected program.
- **Slow:** costs proactive IC its actions.
- **Steamroller:** Deadly against tar only.
- **Restore:** repairs icon attribute damage.
- **Evaluate:** decays at the end of a run (GM macro *Evaluate decay*). Buy points back with Karma from its row.
- The GM can **waive** a lock's last attack from its whisper, so a missing player can't hold a jack-out open.

### Decoy, Null Operation and Scan Icon (system 0.131.0)
Two new **System Operations** and a new button on the Matrix tab.

![A decker runs Decoy; the killer IC's 1D6 draws its attack to the decoy, and the GM clicks Hit the decoy](images/decoy.gif)

- **Decoy** (Control, Mirrors; VR2.0 p.112) makes a decoy copy of your icon, as strong as your successes.
  - When a proactive IC attacks you, the system rolls 1D6. If the roll is **at or below** your successes, the IC
    attacks the decoy instead.
  - Trace IC isn't fooled.
  - The decoy has no defences and no resistance. The GM clicks **Hit the decoy** on the card: the damage, staged by
    the attack's successes, goes on its 10-box monitor, and at 10 it's gone.
  - One decoy at a time: a new successful Decoy replaces the old one. Logging on to another host or jacking out ends it.
  - Step by step: [How-To Guides](How-To-Guides#draw-ic-off-with-a-decoy-vr20).
- **Null Operation** (Control, Deception; p.117) is for waiting: give the **waiting period** in the dialog.
  - The host rolls its base Security Value plus +1 (10 seconds or more), +2 (a minute or more), +4 (an hour or
    more), +1 more for every further 12 hours.
  - The GM can tick **Roll it secretly** and run it for the decker: every message then goes to the GMs only.
  - If it trips a trigger, the GM decides when in the wait the host responds.
- **Scan Icon** (Scanner; p.117): target a decker's icon you can see, then **Scan Icon** on the Matrix tab.
  - Computer against its Masking, lowered by your Scanner (its Sleaze counts against you).
  - Each success buys one fact: **Choose a fact** on the card (MPCP, one Persona rating, or Response Increase).
  - Only what you choose is shown, to you and the GM.

  ![A Scan Icon card with one fact bought](images/scan-icon-card.jpg)

### Grids and jackpoint kinds (system 0.132.0)
**Settings → VR2.0 grid topology** (off by default). With it on, the Matrix has a shape: a decker can log on only
where the book allows from where they are (Virtual Realities 2.0 pp.14–30). Off, any host is reachable from anywhere,
as before.

![A host's Grid section: attached to an LTG, a linked second-tier host, and what's reachable from here](images/host-grid.jpg)

- **Grids are Host actors with a kind** (LTG, RTG or PLTG), set in the host sheet's **Grid** section.
  - An LTG names its RTG.
  - A host is *attached to* an LTG or PLTG (open access), or reached only through its **links** (tiered or
    host-to-host networks; links work both ways).
  - A PLTG lists its **entry points**: the LTGs it's entered from.
  - **Unlisted** hides an address until the decker knows it.
  - *Reachable from here* shows what a decker standing on this place could log on to.
- **New grid** (Actors directory, GM) creates any RTG from the book's tables (p.26–27), or a German LTG with its RTG,
  with the printed ratings. It can also roll an unlisted grid (Easy less 2). **Create LTG** on an RTG copies its
  ratings.
- **Where a decker can go** (p.29–30):

  | From | Logon to LTG | Logon to RTG | Logon to Host | Other operations |
  |---|---|---|---|---|
  | a trid jackpoint (legal or illegal) | its LTG | — | — | — |
  | a workstation, remote device or console | — | — | the host it's wired to | — |
  | an LTG | a PLTG it's an entry point of | its RTG | its hosts | Redirect Datatrail |
  | an RTG | its LTGs | another RTG | — | Locate Access Node, Make Comcall, Redirect Datatrail |
  | a PLTG | its entry points | any RTG | its hosts | everything an LTG or RTG allows |
  | a host | — | — | the other hosts on its grid, and its links | every host operation, on that host |

  - The System Operation dialog lists only what each operation can reach. The GM can open **Why not?** to see why the
    others can't.
  - **Disconnect to grid** on the Matrix tab takes a decker from a host back to its grid with no test (p.14).
  - A failed logon leaves the decker where they were. A Karma reroll that turns it into a success moves them. The
    Matrix tab shows where they are.
  - Jacking out before logging on to anything is clean: no Graceful Logoff needed, no dump shock.
- **One tally across a grid** (p.29):
  - An RTG and all its LTGs share one security tally, and the **RTG's** sheaf fires (an LTG's own sheaf is ignored
    under its RTG).
  - Logging on to a PLTG brings that tally along when the logon succeeds, and the PLTG's triggers fire then.
  - Another RTG starts fresh.
  - A public LTG remembers a failed first logon for 1D3 × 5 minutes of game time (p.116). Another jackpoint starts
    fresh.
- **Addresses** (p.114): Locate Access Node's dialog sets your goal (vague +1, definite −1). On a success, the GM's
  **Reveal an address…** tells you one. The GM can also tick known addresses on your Matrix tab.
- **Variable LTG ratings** (p.28), a separate optional setting: **Roll variable ratings** on an LTG's sheet gives
  −1, 0 or +1 to every rating.
- **Jackpoint kinds** (p.28–29), whenever the Matrix uses VR2.0. The jackpoint behaviour's **kind** sets its Trace
  Factor and Access modifier:
  - legal −2/−2, illegal +0/+0, workstation −4/−4, remote device +4/+4, satellite Access +2;
  - a console has Trace −6 and halves the system's Access Rating and Security Value in Access Tests, rounded up.

  The Access modifier counts in every Access Test (the logons, Graceful Logoff, Decrypt Access). A jackpoint's kind
  and wiring are fixed for the run when the decker connects. **Wired to** is the LTG for a trid jackpoint, or the host
  for a device.
- Step by step: [How-To Guides](How-To-Guides#set-up-the-grids-vr20).

### Trace on a grid, host networks and redirects (system 0.133.0)
These come with **VR2.0 grid topology** on.

![A decker on a hub finds its connections with Analyze Subsystem, then logs on to the host behind it; the hub's trace IC crashes](images/hub.gif)

- **A grid's trace IC** (trace IC whose host is an LTG or RTG) keeps hunting while you move between that RTG and its
  LTGs. It loses interest once you log on to a host, a PLTG or another RTG (p.47), even if you come straight back.
  - A trace that has already located your jackpoint stays located.
  - Suppressed IC stay suppressed across the RTG's grids, as the book requires.
- **Dump on locate** (p.47): if the trace comes from the RTG that serves your jackpoint (or one of its LTGs), the GM's
  "locates the jackpoint" card has **Dump the decker**. No killer is needed.
- **Host networks** (p.36): a hub (a host on a grid, with hosts linked behind it) hides its connections.
  - Run **Analyze Subsystem** on the hub's Access before logging on to a host behind it. The GM can hide them in
    another subsystem with *Connections hidden in* on the hub's sheet.
  - A logon along a host link, either way, counts as a Graceful Logoff from the host you leave. Its trace IC add their
    ratings to your TN. On a success they crash, and that host forgets your tally.
  - On a hub, Locate File and Locate Slave cover the whole network: the GM says which host has it.
- **Redirect Datatrail** (p.117): one per grid. The host's opposing test uses your Detection Factor less your
  jackpoint's trace modifier (a legal jackpoint, −2, makes it harder for the host; a remote device, +4, easier).
- Step by step: [How-To Guides](How-To-Guides#get-past-a-hub-vr20).

### Frame cores and loading (system 0.135.0)
Frames are programs that run on their own on a host (VR2.0 pp.105–107). This release covers building them: the
**frame core**, and **loading** programs onto it. Uploading and running frames comes later.

![A smart frame core's sheet: kind, attributes, Initiative points, what its programs may total](images/frame-core.jpg)

- **The core is a program.** On its sheet, set **Frame core** to *Dumb* or *Smart*, then its Bod, Evasion, Masking and
  Sensor: together no more than the Core Rating (the program's rating).
  - **Smart** cores need **DINAB**, which is the frame's Computer skill. They can put Core points into **Initiative**:
    Reaction = Core Rating, 1D6 plus a die per point. Those points come off what the programs may total.
  - **Size:** Core² × 2 (dumb) or × 3 (smart), sized at Core + DINAB. The book's Genie core, 12 with DINAB-8, is
    1,200 Mp.
  - **Options:** DINAB, optimization and squeeze only, whether or not *VR2.0 utility options* is on.
  - **Writing it:** the programming button, as for any program. The Core Rating is capped at your Computer × 1.5,
    rounded down, and DINAB at your Computer. A core's attributes can't be rearranged: change them and you must write
    it again.
- **Loading** (p.106): **Load programs…** on the core's row picks whole copies of your written programs.
  - Their ratings (options not counted) may total the Core Rating less its Initiative points.
  - It's a task like programming: Loading Rating = total ÷ 2 (rounded up), base time = LR² × 2 days, and a Computer
    Test against the average rating (rounded up). Tools and teams count.
  - The finished load is a set of copies. Editing the programs later doesn't change it. A new load replaces it; an
    abandoned one leaves the old load in place.
  - The row shows what's loaded and the frame's size (the core plus its programs): Genie's frame is 1,392 Mp.
- Step by step: [How-To Guides](How-To-Guides#build-and-load-a-frame-core-vr20).

### Running frames (system 0.136.0)
A written, loaded frame core can now be **uploaded** to a host, where it runs as its own icon (VR2.0 pp.105–107).

![A decker uploads a frame; the GM finishes the upload and the frame appears, with its sheet](images/frame-upload.gif)

- **Uploading:** log on to a host, then click the upload icon on the core's row.
  - It takes the frame's size ÷ your deck's I/O bandwidth in seconds (1,392 Mp at 20 MePS is 70 seconds, 24 Combat
    Turns).
  - In combat each round counts; outside it, the GM clicks **Upload finished**.
  - A squeezed frame must be decompressed first, a Complex Action.
  - Leave the host before it finishes and the upload is lost.
- **The frame** is a new actor type, owned by your player. Its programs are locked copies of what you loaded, with
  their own wear.
  - If your persona token is on a Matrix scene, the frame's token appears beside it.
  - Your Matrix tab lists the frames you're running.
- **Lifetimes:**
  - a **dumb** frame crashes when you leave that host, even if you come straight back;
  - a **smart** frame keeps running without you;
  - any frame ends when its 10-box monitor fills, when its host shuts down, or when its host or decker is deleted.
- **Fighting frames:**
  - IC and deckers can attack a frame. It resists with its Bod plus its Armor copy, and may use its Shield copy.
    Black IC does plain Matrix damage to it.
  - Cripplers and attribute utilities lower a frame's attributes (from 0.137.0); track, hog and black utilities
    target deckers only.
  - Scan Icon reads a frame, and Locate Frame tells the GM which smart frames run on the host.
- Step by step: [How-To Guides](How-To-Guides#upload-and-run-a-frame-vr20).

### Commanding dumb frames (system 0.137.0)
A dumb frame does nothing until you tell it to (VR2.0 pp.106–107). Smart frames, which act on their own, come next.

![A decker commands a frame: an operation through it, then a Decoy that makes it a decoy frame](images/frame-command.gif)

- **Command…** on the frame's row (Matrix tab, *Frames running*) gives one order:
  - a **System Operation** the frame has the utility for (it only executes programs, so no utility, no operation);
  - an **attack** on the targeted icon, with the frame's attack or attribute programs: a weapon carrier;
  - **Scan Icon** or a **combat maneuver** against the targeted icon;
  - **Set an event trigger**.
- **Who does what:**
  - each command is **your Simple Action**, even for a Complex operation, and one command is one action;
  - **you** roll: your Computer, your Hacking Pool, your Karma;
  - **the frame's** programs and attributes count: its Masking and Sleaze for the Detection Factor, its Sensor for
    Analyze Icon, its Evasion and Cloak in a maneuver;
  - the frame shares **your datatrail**: the host's successes land on your tally, and you must be on the frame's host.
- **A frame core's DINAB** can run one of the frame's programs by itself, once per action of yours, with no pools: a
  failed run costs the frame a point of DINAB, and all 1s crash that program.
- **Decoy frames:** a Decoy command through a frame sends **all** of security after the frame, with no die roll, for
  as long as you stay inactive.
  - Your own action (anything except a Null Operation) ends it for good; so does the frame crashing.
  - Trace IC still hunts you: the frame has your datatrail.
  - The GM rolls IC attacks on you while a decoy frame is up.
- **Event triggers:** the frame needs Sensor, and analyze (host events) or scanner (other deckers and users), at
  half the host's Security Value or more. The GM fires it from the frame's sheet, and the report reaches you if you're
  on that host. Waiting for it may call for Null Operations.
- Tar that strikes a frame's command crashes the frame's copy, never yours; a data bomb the frame sets off hits it.
- Step by step: [How-To Guides](How-To-Guides#command-a-dumb-frame-vr20).

### Smart frames (system 0.138.0)
A smart frame runs on its own, whether you're logged on or not (VR2.0 pp.105–107).

![A smart frame takes an order, then acts on its own from its sheet](images/smart-frame.gif)

- **Act…** on the frame's sheet (its owner's player or the GM): a System Operation, an attack, Scan Icon or a
  maneuver.
  - It rolls its **DINAB rating as its Computer skill**, with its own programs and attributes; no Hacking Pool, no
    Karma.
  - Its actions are its own: they never use yours, and it keeps acting after you jack out.
- **Its own security tally** on its host, shown on its sheet. IC it triggers goes after the frame. Trace IC can't
  trace it: it has no jackpoint of its own.
- **Order…** on your frame row gives it a basic order (a Free Action) while you're on its host. The order shows on
  its sheet, and the player plays it out. An order can also set an event trigger.
- **Initiative:** Reaction = its Core Rating, 1D6 plus one die per Core point given to Initiative. It joins a started
  combat you fight in, once; if the GM removes it from the tracker, it stays out.
- Its locks and Tracks end when it crashes; its Slow can suppress a hung IC on its own Detection Factor.
- Decoy and Redirect Datatrail aren't for smart frames: decoy frames are dumb, and it has no datatrail.
- Step by step: [How-To Guides](How-To-Guides#run-a-smart-frame-vr20).

### Semi-autonomous knowbots (system 0.139.0)
SKs are mobile programs, "personas without cyberdecks": rare, expensive assets of the major powers, run by the GM
(VR2.0 pp.140–141).

![The GM creates an SK, allocates its Utility Pool and logs it on to another host](images/sk.gif)

- **New SK** (Actor Directory, GM): its native host, MPCP 1D6 + 6, persona ratings (each up to the MPCP, together up
  to MPCP × 3, or a preset from the book), and a Utility Pool of MPCP + 1D6.
- **Utility Pool:** **Allocate…** on its sheet, a Free Action. One point per rating point, up to its MPCP; black
  hammer and killjoy cost 2 a point; 1, 3 or 5 points buy 2D6, 3D6 or 4D6 Initiative. Restore and medic points can't
  be moved until it has been home to regenerate. Allocated utilities are real programs, so every utility rule works.
- **Acting:** **Act…**, like a smart frame: its MPCP is its Computer skill, its own tally on each host, and trace IC
  can't trace it.
- **Moving:** **Graceful Logoff** leaves a host (it can't jack out); **Logon to Host…** arrives, with the tally on the
  host it logs on to. Its native host lets it in without a test (its passcode).
- **Repair:** going home repairs it fully and unlocks the pool; **Regenerate** at home heals it at Medic or Restore
  strength equal to its MPCP, without spending pool points.
- At ten boxes it crashes for good; its sheet stays as your record.
- The book's sample table says "Pool: 9 to 17" for MPCP-8: that's a misprint for 9 to 14 (MPCP + 1D6).
- Step by step: [How-To Guides](How-To-Guides#run-an-sk-vr20).

### Command sets (system 0.140.0)
Orders a decker leaves on a host to run later: open a door at 02:00, erase a file when a signal comes (VR2.0
pp.104–105).

![A decker leaves a command set: the task's test, then settling it; the host sheet counts down](images/command-set.gif)

- **Command set…** on the Matrix tab, while you're on the host: a name, the orders, and the Subsystem Tests it needs
  (Slave for a device, Files for a file, Access for a SAN; Control when in doubt). The GM decides which.
- **Each test** is the *Command Set* operation, lowered by Deception. Roll it from your Matrix tab, spend any Karma,
  then click **Settle step** on its card. A failed test means the set doesn't work.
- **Complex sets** need a program written in advance: **New command-set program** rolls its size (1D6 × 20 Mp). Pick
  it in Command set…: it uploads like a frame, then a Control Test loads it before its tasks.
- **How long it lasts:** 24 ÷ the host's successes against its tests, in hours (48 if the host scored none). Then
  security finds and purges it. The host sheet shows the countdown on world time.
- **The GM** marks it Executed or Purged, cancels an unfinished one, or changes its remaining tests.
- Finish a set in the session you started it: leave the host and only the GM can cancel what's left.
- Step by step: [How-To Guides](How-To-Guides#leave-a-command-set-vr20).

### Satellite links (system 0.134.0)
With **VR2.0 grid topology** on, a decker can jack in through a communications satellite (VR2.0 p.30).

![A decker at a satellite uplink locks onto ComSat 7, logs on to it, then reaches an RTG on the far side of the world](images/satellite.gif)
- **The deck:** tick **Satlink** on the deck, or in the manual cyberdeck block, and pick the dish. A large portable dish
  is −1 to locate a satellite; a fixed-base earth station −2 (p.88).
- **The satellite:** the GM makes one with **New grid → Create satellite**: Orange-Average, Orange-Hard, or Red-Hard
  for military and corporate comsats. Its ratings are rolled with no reduction (p.31).
- **The jackpoint:** a Matrix jackpoint of kind **Satellite uplink** (Access +2). It can be wired to one satellite.
- **Getting on:**
  - **Locate satellite** on the Matrix tab is a Computer Test against the conditions: open country 2, 3 or 6;
    suburban 3; light urban 6; downtown 8. Bad weather is +2, less the dish.
  - A success locks onto that satellite, taking 3 minutes ÷ successes. A miss can be retried in about five minutes.
  - Then **Logon to LTG** onto it.
- **From the satellite:** Logon to RTG reaches any RTG on earth, and Logon to Host reaches the hosts that use it. Its
  security tally follows you into the RTG.
- Step by step: [How-To Guides](How-To-Guides#deck-through-a-satellite-vr20).
- **The catch:** signal lag costs −2 Reaction, and the higher Access TN is the uplink's +2.
- **The prize:** a trace finds only the satellite, so there's no physical response and no dump. You are still traced
  (+1 to tally increases, −1 to IC attacks).

### Utility options and programming (system 0.129.0)
**Settings → VR2.0 utility options** (off by default; the GM, every client reloads).

![A program's Options section](images/program-options.jpg)

**Options** go on the program's own sheet. Each one changes the program's size, its design size (what it takes to
write) and its price. An option the utility can't take is shown struck through, with the reason.

**Attack options**

![An Area-2 attack: the decker targets two IC, ticks the second in the dialog, and each IC resists its own card](images/area-attack.gif)

- **Area:** one Attack Test against up to Area-rating targets, each at +1 TN per target. Tick the extra targets in the
  attack dialog; each gets its own card. Armor gets +2 against it. Karma on that shared roll is the GM's call.
  Step by step: [How-To Guides](How-To-Guides#hit-several-ic-with-an-area-attack-vr20).
- **Chaser:** ignores shift's +2. **Penetration:** ignores shield, and a defending decker gets no Shield test.
- **Targeting:** −2 TN. **Limit:** works only on one type of target.
- **Skulk:** crashing IC adds less to your tally.

**Use and loading**
- **One-shot:** fires once, then it's gone until **Swap Memory**. If tar wins against it, every one-shot copy goes.
- **DINAB:** the program runs itself. Tick *Run by DINAB* in the dialog.
  - It's a Free Action, with no dice pools or Karma.
  - It loses a point when it fails, and it crashes on all 1s. Swap Memory restores it.
  - It runs once per phase, and never in a phase where you ran it yourself.
- **Squeeze:** after loading, click **Decompress** on the row (a Complex Action) before you can use it.

**Size and hosts**
- **Optimization:** smaller.
- **Sensitive:** works only on hosts from the program's manufacturer. Hosts have a Manufacturer field.

**Programming:** writing your own programs. Step by step, with an animation: [How-To Guides](How-To-Guides#write-a-program-vr20).
- **Write a new program** (the code button on the Programs header) starts a project that doesn't exist until it's
  written. The code button on any program row writes, or rewrites, that program.
- The Computer test against the program's rating sets how many days it takes. Your Software concentration or Matrix
  Programming specialization rolls instead if it's higher.
- **Log work** for days spent, with your tools, or with a team's bonuses. The first day of work locks the test's
  successes, so spend any Karma on it before then.
- Until it's finished the program can't be used, and its design can't be edited. The ⊘ button abandons it. A new
  project then stays unwritten; a program you already had goes back to working.
- The sheet checks the caps: Black Hammer and Killjoy at half your Computer, rounded up, and team size.

**Upgrading** (system 0.141.0, p.107): the ↑ button on a program row. Step by step: [How-To Guides](How-To-Guides#upgrade-a-program-vr20).
- Raise its rating and/or add options. The base time is the new version's less the current one's; the Computer test
  is against the new rating. Log days as for writing.
- The program keeps working at its current version until the upgrade is done. Then the GM's client writes the new
  version; a loaded copy counts as new object code (a spent one-shot is back).
- It needs the source code. A program bought **object code only** (a checkbox on its sheet, 25% off) can't be
  upgraded until you write it yourself. Command sets and frame cores can't be upgraded.
- Adding Limit makes the design smaller, so there's no base time: it's done on the test, with no days to log.
- Prices follow the design size: adding an option to a bought program on its sheet charges the difference.
