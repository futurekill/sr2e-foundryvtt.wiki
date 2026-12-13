# Creating a Character

SR2E uses the **Priority system** (p.44–45). The character sheet checks your
budget as you go. In Foundry, the *SR2E Player Guides* compendium has the same
walkthrough, plus the Priority Table.

![A character sheet](images/character-sheet.jpg)

1. **Create the actor.** In the Actors sidebar, **Create Actor → Character**.
2. **Priorities** (Bio tab): give a grade A–E to Attributes, Skills, Resources, Magic
   and Race. In standard mode each grade is used once (picking a used grade swaps the
   two). The GM can switch on the optional Sum-to-10 variant (Shadowrun Companion
   p.20) on the Bio tab: A=4 … E=0, grades may repeat, total no more than 10.
3. **Race:** drag your metatype from the **SR2E Metatypes** compendium onto the
   sheet. Racial modifiers and maximums apply at once. Only Race priority A allows
   a metahuman. With the Shadowrun Companion module, you can drop a **metavariant**
   instead (Cyclops, Fomori, Giant, Minotaur, Koborokuru, Menehune, Gnome, Hobgoblin,
   Ogre, Oni, Satyr, Wakyambi, Dryad, Night One; Companion p.39–44). It takes the base
   metatype's priority and maximums, with its own modifiers and abilities: the header
   shows "Troll (Cyclops)" and the variant's notes. A Cyclops has no depth perception
   (+2 TN on ranged attacks, applied automatically); a Cyclops, Fomori or Giant has no
   dermal armor. A magical Oni may take Race B with Resources A and Magic C, if the GM
   allows (p.42). Dropping a core metatype removes the variant.
4. **Attributes** (Attributes tab): spend Attribute Points on Body, Quickness,
   Strength, Charisma, Intelligence and Willpower. Reaction, Essence and Magic are
   calculated for you.
5. **Skills** (Skills tab): every skill costs Skill Points (p.46) — Active,
   Build/Repair, Knowledge, Language and (with the GM's approval) Special — up to 6.
   Two languages are free: your native language at Intelligence + 2 and, with a Street
   lifestyle, a local dialect at half Intelligence. Open the language skill and set
   **Free at creation** so the budget doesn't charge it.
6. **Magic** (Magic tab): with Magic priority A–C, set your magician type and
   tradition (drag one from **SR2E Traditions**). Buy spells with Force Points.
   Adepts spend Power Points on adept powers. Only magicians get Force Points (p.46);
   an adept is a magician (p.124), so a physical adept gets them too and can bond a
   weapon focus, the only focus it can use. A character with no magic gets none.
7. **Resources** (Gear tab): tick **Creation in progress** on the Bio tab first, so
   purchases charge list price. Then drag gear, cyberware, weapons and a lifestyle
   onto the sheet. Each drop opens a Buy dialog (see [[Gear, Buying and Drugs]]).
   **Vehicles and drones** (p.264): drop one on the character and choose **Buy at creation**
   (its list price comes out of Resources and is listed under the Resources row, with a ✕ to
   undo) or **Link only** (someone else's vehicle). A vehicle the book lists as "Restricted"
   has no price and can only be linked.
8. **Finish:** you start with two free contacts (drag them from **SR2E Contacts**),
   Karma Pool 1, and a lifestyle. Change a contact's **Type** to **Friend For Life** to raise it to
   Level 3 for 10,000¥ (Shadowrun Companion p.62).
9. **Lock it in:** when every budget row is at or under its allotment, untick
   **Creation in progress**. From then on purchases pay street price.

**Shortcut:** the **SR2E Sample Runners** compendium has five ready-to-play
characters to copy.

## Nuyen and Good Karma
The sheet's header shows **Nuyen** and **Good Karma** as read-only numbers. The pen
button next to each one opens a small window: **Add / subtract** an amount (a
negative number takes it away) or **Set to** a new value. Nuyen can't go below 0.
Purchases, sales and awards change these for you. Total Earned karma is edited on
the Bio tab.

![The nuyen window](images/nuyen-edit.jpg)

## Other creation methods (Shadowrun Companion)
The creation panel's **Method** offers, besides Standard:

- **Sum-to-10** (p.20): A counts 4, B 3, C 2, D 1, E 0; letters may repeat; the five add up to at most 10.
- **Point-based** (p.20–21): no letters. Set the GM's **Building Points** (100 by default) and a **nuyen tier**; a
  magician may trade Force Points (+1 buys 2, −1 sells 2, at most his 30). The panel shows the Building Points spent:
  metahuman 10, magician 20 (with 30 Force Points), physical adept 15 (no Force Points), 2 per Attribute Point, 1 per
  Skill Point, the tier (0¥ gives 5 back … 1,000,000¥ costs 30). Tick **Edges/Flaws in BP** if the GM lets Edges cost
  Building Points and Flaws add them. A shapeshifter uses Standard.

## Edges & Flaws
With the Shadowrun Companion module, drag edges and flaws from **SC Edges & Flaws**
(Companion p.22–35). Set each one's value on its sheet where the book allows several
(Allergy −1 to −4, Lightning Reflexes 2, 4 or 6…), and its attribute for Bonus
Attribute Point or Exceptional Attribute. The creation panel checks them the
Companion's way:

- Edges and Flaws must add up to **0**.
- Each value must be one the Edges/Flaws Table allows. Blind, Bio-Rejection and
  Sensitive System are worth −2 for a magically active character (adepts too).
- Each is taken once: the attribute Edges once per attribute; Aptitude, Allergy,
  Phobia and the like once per subject (name it in the notes).
- A Bonus Attribute Point past the racial maximum costs 2 points (and needs
  Exceptional Attribute).

What applies automatically: Bonus Attribute Point and Exceptional Attribute;
**Bonus Skill Point** adds skill points, **Bonus Force Point** 2 Force Points per
point (magicians only), **Extra Contact** one more free contact; **Lightning
Reflexes** +1 Reaction per 2 points (riggers too); **Will to Live** one more overflow
box before death per point. The rest are played at the table.

## Giving the character to a player
Set the player as **Owner** (right-click the actor → Ownership), and set them as
the actor's user under **User Configuration**. Make sure the actor's prototype token
is **linked** (it is by default for characters), or changes to the token won't
reach the sheet. See [[Troubleshooting]].
