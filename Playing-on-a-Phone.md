# Playing on a Phone

A phone or tablet smaller than 1024 × 768 that opens your Foundry address gets the
**mobile companion**: your character as a touch screen, with no map. Keep the map
on your computer and roll from your phone.

## What it does
- **Status:** condition monitors (+ / −), attributes (tap to roll), Initiative,
  dice pools, Karma Pool and armour.
- **Skills:** tap a skill, concentration or specialization to roll.
- **Combat:** a target list, your weapons with ammo and Reload; tap a weapon to
  attack.
- **Magic:** cast, Sustain / Drop, and Conjure.
- **Chat:** the latest cards, with their buttons (Karma rerolls and so on).

The roll dialogs are the same ones the computer uses.

<img src="images/phone-status.jpg" alt="The companion's Status tab" width="300"> <img src="images/phone-magic.jpg" alt="The companion's Magic tab" width="300">

## Targets
The Combat and Magic tabs list the tokens on your character's scene, combatants
first, then nearest. Tap one to target it: it's targeted on your computer's map
too, and targeting on the computer updates the phone.

## Sound
The phone is **silent by default**, so sound comes only from your computer. To hear it on the
phone too, scroll to the bottom of the Status tab and tap **Sound on this phone**. Your
computer's sound is never touched, and leaving companion mode gives the phone its own volume
back.

## Things that need the map
Aiming a grenade at a point, placing an area spell, and placing a conjured spirit's
token are done from the computer. The phone says so and spends nothing.

## Switching
- **Open full Foundry on this device** goes back to the normal interface.
- `?companion=1` at the end of the address forces companion mode; `?companion=auto`
  returns to automatic.

## Already logged in on your computer?
Foundry's join page won't offer your user twice, so do this instead:
1. On the computer, open the **Settings** sidebar and click **Open on phone**.
2. If the address in the dialog says `localhost`, type the address your phone can
   reach (for example `http://192.168.1.20:30000`); the QR code updates.
3. Scan the QR code with your phone's camera.
4. Enter your Foundry password (leave it blank if you don't have one) and tap **Join**.

The phone gets its own login and opens the companion. Your computer stays logged
in, and logging out on one doesn't log out the other. Needs sr2e 0.103.1 or later.

## Foundry v14
On Foundry v14 the QR opens Foundry's own join page instead. Leave it open on your phone,
click **Let my phone in** on the computer (it goes offline for a moment, and your name
lights up on the phone), sign in on the phone with your password, then click **I'm in**:
the computer reloads and both devices are you. If your name stays grey, Foundry is still
open for you in another tab or device. GMs use a separate phone user.
