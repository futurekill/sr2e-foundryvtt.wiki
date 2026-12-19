# Troubleshooting

**A sheet won't save, or changes on the token don't reach the sheet.**
The token is probably **unlinked**: it has its own copy of the actor. Open the
token's config, Identity tab, and tick **Link Actor Data** (or drag a fresh token
from the actor). Characters are linked by default; NPCs aren't.

**"The Combat Turn is changing — try again in a moment" won't go away.**
At the start of each Combat Turn the GM's client re-rolls Initiative and refreshes Dice Pools, and pool dice are
refused until that finishes. Each player's client refreshes its own character's pools and answers the GM. If an
answer gets lost, the GM's client asks again every few seconds (up to 5 times), then whispers the GM which player
it is waiting for. The GM sees a **Resume round change** button at the top of the combat tracker: press it. If
it still waits, that player reloads Foundry. The message names the step that is waiting, and the browser console
(F12) logs which encounter holds the lock. A GM loading the world is also told about any encounter left
unfinished.

**A player can't summon a spirit.**
Give them **Create New Actors** under Game Settings → Configure Permissions.

**An implant or item does nothing after an update.**
Foundry copies an item onto a character when you drag it and never updates that
copy. Run the **Repair Stale Implants** macro, or drag the item again from the
compendium.

**A drug does nothing.**
Drug items dragged in before sr2e 0.99.0 lack their data. Drag them again from the
Shadowtech compendium.

**A module won't enable.**
It needs a newer system. Update sr2e first.

**The projection form doesn't appear.**
A GM must be connected: the GM's client creates the astral form token.

**A phone shows the desktop interface.**
Add `?companion=1` to the address once. See [[Playing on a Phone]].

**Compendium content looks out of date after an update.**
The packs are rebuilt with every release. Items already in your world or on
characters are copies and don't change; drag them again.

Still stuck? Open an [issue](https://github.com/futurekill/sr2e-foundryvtt/issues).
