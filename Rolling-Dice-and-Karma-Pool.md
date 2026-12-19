# Rolling Dice and Karma Pool

## Success tests
Roll a handful of d6 against a **Target Number**; every die that meets or beats it
is a success. A 6 rerolls and adds (the Rule of Six), so TNs above 6 are possible.

- **Click** an attribute, skill, weapon or spell on the sheet. A dialog opens with
  the TN, modifiers and dice pools; adjust and roll.
- On the Skills tab, click a skill's **(concentration)** or **[specialization]** tag
  to roll that instead.
- **Defaulting:** rolling a skill you don't have follows the Skill Web (p.68–69).
  The dialog picks the cheapest route, through a related skill you have or an
  attribute, at +2 TN per step. Where the web has no path you can't default.
- The card shows each die and where it came from (skill, pool, Karma). Each player
  can choose how that's shown in Settings.

## Dice pools
Combat, Magic, Hacking and Control Pool dice are added in the roll dialog and
spent for the turn. **Refresh dice pools** on the sheet (or a new Combat Turn)
refills them. It does not give back Karma Pool: that returns once per encounter (below).

## Initiative
**Roll Initiative** on the sheet or in the Combat Tracker. In combat each action
costs 10 Initiative, the tracker always jumps to the highest remaining total, and a
new Combat Turn re-rolls everyone (p.100–101).

## Karma Pool (p.190)
![A success test card with its Karma Pool buttons](images/success-test-card.png)

- **Before a roll:** add Karma Pool dice in the roll dialog.
- **After a roll:** the chat card has buttons to **reroll failures** or **buy a
  success**. Buying successes is permanent Karma, as the book says.
- Karma spent after an attack still reaches its damage card, until the target has
  resisted.
- **Karma Pool dice are paid when you roll.** The GM's client writes every Karma
  spend, so a GM must be connected. If two spends need your last point, only one
  gets it; the other shows a warning.
- **When a test decides something** (a resistance, a Driving Test, a treatment,
  an astral attack), it closes. Karma spent before that counts; after it, the
  card refuses Karma.
- **Refresh (p.191):** the Karma Pool returns once per encounter: at the end of
  combat, or when the GM runs **Refresh Karma Pool**. Bought successes stay gone.
- **Team Karma** (optional world setting): players contribute to a shared pool
  and draw from it, from the sheet. The sheet shows "available / full". A drawn
  point you do not use returns to the pool at the next encounter; a drawn point
  that buys a success is gone.
- **Luck roll** (a table house rule, not in the book): click the dice icon next to **Karma Pool** in the
  sheet header. You roll your full Karma Pool rating in dice against the target number you type. It spends no
  Karma and takes no wound or other modifiers. The GM names the target number.

## Damage
- A damage card has a **Resist** button for the target's owner. It rolls Body plus
  Combat Pool against the Power minus armour and stages the damage on net
  successes (p.112). Wounds land on the condition monitor and show as token
  markers.
- The + and − buttons on the condition monitors adjust damage by hand.
- **Healing** (p.112–115): **Recover Stun** (rest), **Recover** (your own Physical healing) and **Treat…** (First
  Aid on someone else, with your Biotech) are on the sheet. See [Treat a wounded runner](How-To-Guides#treat-a-wounded-runner).
  - **Recover** heals one Damage Level of *your own* wound and tells you how long it takes. Without a
    doctor, a natural Body test first decides whether the wound can heal on its own. A
    Deadly wound always needs a doctor. Tick **A doctor or clinic is involved** to use the Doctoring
    Table — a professional, not a runner's Biotech (p.113).
  - **Treat…** is First Aid: the medic rolls Biotech, then **Apply** on the card; the GM's client heals the patient,
    so you can treat another player's runner. It lowers a wound by one level at most; on a Deadly wound it can only
    stabilize the patient.
  - A magician treated without the +2, or healed of a Deadly wound, checks for Magic loss.
  - **Treat** and **Heal** (p.155) heal overflow first, and each casting's card applies once.
  - **With Calendaria active, healing takes game time.**
    - Healing and Stun recovery finish on their own when the time has passed, and a
      natural-healing stage gets a calendar note.
    - A dying character who isn't stabilized loses a box every 10 minutes.
    - Damage interrupts rest.
    - The GM has controls for these on the sheet.
    - The **Healing on the game clock** setting turns all of this off.
  - **A Deadly wound** asks for a permanent-damage roll (Body plus dermal armor vs 4).
    - On a failure, an attribute drops by 1 for good (organ damage) or a limb is lost.
    - Either result makes healing take longer, and organ damage needs a doctor's care.
    - The GM can undo a result from the sheet.
  - **Bioware damage** (optional setting, Shadowtech p.6): a single Deadly physical hit can damage
    a character's bioware. At Serious or worse an implant stops working until healed; past Deadly
    it is destroyed. Heal a damaged implant from its row on the gear tab, in half the usual time.
