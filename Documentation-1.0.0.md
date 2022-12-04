# Whats new?

With 1.0.0 there are a lot of changes happening. See the listing below:

## LandOfSignals

We have added:
 - Signs (Can be added via contentpack)
 - Deco (Can also be added via contentpack)
 - New contentpack-system v2
 - Mapper for contentpack-system v1 (Still works, still should be converted to v2, see more below)

We have changed:
 - Removed item selector (items will be available in creative tab)
 - Fixed issue with mc versions (>= 1.15.x)
 - Changed Block IDs\
   (They now contain the contentpack ID, blocks convert themselves, click into air with the item to convert it)
 - Moved stellwand blocks to LandOfSignal signals
 - Moved SO12, Ticketmachine DB/SBB to Deco (Need to be clicked on to change to new block)
 - Deactivated Manipulator Tool (Will be reactivated in one of the next minor versions [~ 1.1.0])

## Stellwand

We have changed:
 - Depracted stellwand blocks (Can be replaced with LandOfSignal signals)
 - Blocks can't be placed anymore

Informations:
 - Magnifying glass still exists (will be moved to LandOfSignals with one of the next minor versions [~ 1.1.0])

# General

## New contentpacksystem

With the merge of LandOfSignals and Stellwand, a new contentpack was needed.

Old signals: One group containing a signalstate. Only the texture can be changed.
New signals: Multiple groups containing a signalstate. Textures, OBJs, Rotation, Translation and Scaling can be changed.

Important note: Old contentpacks will be converted to the new system. This is only within the mod and will only be supported until `2.0`.

The contentpacksystem supports the addition of Signals, Signalboxes, Signs and Assets (Deco).
Whats also possible now, is the addition of custom items for your blocks (OBJ/textures/scaling/etc.).

## Converting v1 to v2 contenpacks

**TODO:** Will take some time to make that.

# LandOfSignals

## Signs

We've added some signs similar to some found in GSAR!

![Our new signs!](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/block_signs.png)

The following types are currently available:
* Metal Rod
* NE 1
* NE 2
* NE 5
* SH 2 (half, without light)
* SH 2 (full, without light)
* Hecto sign
* LF 1
* LF 2
* LF 3
* LF 6
* LF 7
* BU 2
* BU 3
* BU 4
* BU 5
* RA 10 (a)
* RA 10 (b)
* RA 11 (a)
* RA 11 (b)

Some signs are writable, the text is currently not being rendered.
That feature is planned for a future version, which is gonna rely on a new UMC version.

## Deco

Blocks like SO12, Ticketmachine (DB/SSB) only have a cosmetic use.
That is the reason why we have grouped them under Assets (Deco).

![Image of the assets creative inventory ](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/creative_inventory_assets.png)

### What will happen with the old items and blocks

#### Items
They'll be removed from the game and will just disappear.

#### Blocks
They'll not be rendered anymore and will look like this:

![Broken SO12 and ticketmachines after update to 1.0.0](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/block_old_ticket_machines_and_so12.png)

To fix those blocks, just click on them, afterwards they should look like this:
![Broken SO12 and ticketmachines after clicking on them](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/block_old_ticket_machines_and_so12_after_click.png)

The signallever is not affected with this change as it will stay as its own block for now.

## Removement of the item selectors

We had a lot of feedback regarding the menu for the selection of items.
As one of the improvements, we decided to remove the menu completely.\
All items will be available in each creative tab directly grouped by each contentpack.

![New signals creative tab](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/creative_inventory_signals.png)

# Stellwand

## Deprecated

Bla bla bla

# FAQ

Bla bla bla