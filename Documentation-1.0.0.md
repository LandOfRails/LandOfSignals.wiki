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

## Converting v1 to v2 contenpacks

**TODO:** Will take some time to make that.

# LandOfSignals

## Signs

We've added some signs similar to some found in GSAR!

![Our new signs!](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/block_signs.png)

The following types are currently available:
* Metal Rod
* NE 1
* SH 2 (half, without light)
* SH 2 (full, without light)
* Hecto sign
* BU 5
* LF 2
* LF 3
* NE 2
* NE 5
* BU 2
* BU 3
* BU 4
* LF 1
* LF 6
* LF 7
* RA 10 (a)
* RA 10 (b)
* RA 11 (a)
* RA 11 (b)

# Stellwand

## Deprecated

Bla bla bla

# FAQ

Bla bla bla