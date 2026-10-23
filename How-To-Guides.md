# How-To Guides

Step-by-step walkthroughs for four features that take a few steps. Page numbers are the
core rulebook's unless noted.

- [Set up a Matrix jackpoint](#set-up-a-matrix-jackpoint)
- [Run a ritual](#run-a-ritual)
- [Conjure and use an elemental](#conjure-and-use-an-elemental)
- [Track a character's addiction](#track-a-characters-addiction)

---

## Set up a Matrix jackpoint
**Goal:** the decker walks up to a terminal on the map, jacks in, and only their screen
moves to a Matrix map. Everyone else stays in meat space.

**GM, once per location**
1. **Make the Matrix scene.** A new scene with the host's map. Draw a **Region** where
   personas arrive (the "entry area"). No behaviour is needed on it.
2. **Mark the jackpoint.** On the real scene, draw a Region over the terminal or data
   port. In its config, add the behaviour **Matrix jackpoint** and fill in:
   - **Entry area on the Matrix scene**: drag the entry Region from step 1 onto it.
   - **What it is** (optional): the text on the Jack in button, e.g. "Strice
     mainframe port".
   - **Host** (optional): the Host actor the decker is most likely working against.
   - **Trace modifier (VR2.0)** (optional): added to the decker's Trace Factor here
     (Virtual Realities 2.0 p.28).
3. **Place each decker's persona once.** Drag the decker's character onto the Matrix
   scene (a linked token) and, in its token HUD, mark it **Matrix persona**. It stays
   there for every run.

**At the table**
1. The decker moves their token into the jackpoint Region.
2. They right-click their token: the HUD now has **Jack in** (with the jackpoint's
   name). Click it.
3. Only that player's screen switches to the Matrix scene. Their body stays on the map
   with a cyan outline.
4. To come back: **Jack out** on the persona or the body. Dump shock, or the GM turning
   off Matrix mode, also brings them back.

*Tips*
- Player characters with linked tokens only. For an NPC decker, use the Matrix mode
  toggle on its sheet.
- The sheet's own **Jack In** button never moves anyone's view: it's for tables that
  don't use Matrix maps.
- More in [[The Matrix]].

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
