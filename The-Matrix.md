# The Matrix

The core-book Matrix is implemented: persona attributes, system operations with
alert escalation, cybercombat against IC, Host actors, and dump shock. The full
reference is [docs/MATRIX.md](https://github.com/futurekill/sr2e-foundryvtt/blob/main/docs/MATRIX.md).
An optional *Virtual Realities 2.0* ruleset is in the world settings (see below).

## Decking from the sheet
On the Matrix tab, activate your cyberdeck and toggle **Jack In**. Run system
operations, Matrix Perception and programs from there; attack IC with your attack
programs. Link IC to a Host (each IC's sheet) and the Host's Security Code applies.

## Jackpoints: going into the Matrix on a map
For a Matrix map the decker's view moves to, while everyone else stays in meat
space:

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

Player characters with linked tokens only; NPC deckers use the sheet toggle.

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
- **Jacking out** asks whether you completed a Graceful Logoff. If you didn't (or you
  crashed), a dump-shock card follows: Stun damage, resisted with Body and no armour.
- **Maneuvers** (target an icon, then *Maneuver*): evade detection, parry, or position
  for your next attack. **Improvise** builds a one-shot attack from Bod and Evasion points.
- **Utilities wear:** Armor after a hit gets through, Shield and Medic per use. *Swap
  Memory* on the program row loads a fresh copy.
- **IC** can be set to a VR2.0 program (killer, or an acid/binder/jammer/marker crippler)
  with shield, shift or armor defenses. When your attack crashes IC, choose *Suppress*
  (−1 Detection Factor) or *Let it register* (+its rating to your tally).
- **Hosts** can carry a Probe rating and a **security sheaf**: steps that whisper the GM,
  or raise the alert, as your tally climbs.
