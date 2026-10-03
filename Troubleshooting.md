# Troubleshooting

**A sheet won't save, or changes on the token don't reach the sheet.**
The token is probably **unlinked**: it has its own copy of the actor. Open the
token's config, Identity tab, and tick **Link Actor Data** (or drag a fresh token
from the actor). Characters are linked by default; NPCs aren't.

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
