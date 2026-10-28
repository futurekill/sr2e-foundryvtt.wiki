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
3. Drag each decker onto the Matrix scene once and mark that token **Matrix
   persona** from its token HUD.

**At the table**
- The decker stands in the jackpoint and clicks **Jack in** on their token HUD.
  Only their screen switches to the Matrix scene; their body stays on the map with
  a cyan outline.
- **Jack out** (on the persona or the body), being dumped, or the GM switching off
  Matrix mode brings them back.

Player characters with linked tokens only; NPC deckers use the sheet toggle. Every
field, step by step, with screenshots: [How-To Guides](How-To-Guides#set-up-a-matrix-jackpoint).

## The Virtual Realities 2.0 ruleset
**Settings → Matrix ruleset → Virtual Realities 2.0** (the GM; every client reloads).
Core Rulebook is the default.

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
