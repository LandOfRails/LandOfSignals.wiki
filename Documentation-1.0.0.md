# Whats new?

With 1.0.0 there are a lot of changes happening. See the listing below:

## LandOfSignals

We have added:
 - Signs (Can be added via contentpack)
 - Deco (Can also be added via contentpack)
 - New contentpack-system v2
 - Mapper for contentpack-system v1 (Still supported for now)
 - Signal prioritization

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

**INFO** See down below.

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
To find out which signs are writable or not, take a look at each tooltip.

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

Important note:
The hitboxes of the ticketmachines changed from 1x2x1 to 1x1x1.
This will be changed in the future by adding the possibility of customizing hitboxes.

![Hitbox of the ticketmachines](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/block_ticket_machine_hitbox.png)

## Signal prioritization

![Image of the signal prioritization GUI](https://raw.githubusercontent.com/LandOfRails/LandOfSignals/feature/issue-69-100-bugfixing-testing-and-documentation/docs/assets/1.0.0/signal_prioritization.png)

**Current situation**

With the new contentpacksystem we changed the logic for the signals as well.\
With the previous version, the latest set texture was used to display the signal.\
Previous set signals are being overridden by the latest one.

Signals coming from a v2 contentpack will function differently.\
The signals stated in the contentpack should be ordered by signal priority.\
The signals will store each signal set by a signalbox and display the one with the highest priority.\
If that set signal gets deactivated, the next signal with the highest priority will be displayed.\
If no signal is set, the signal with the lowest priority will be displayed. 

**What is signal prioritization and for what do we need it?**

The new logic makes it possible to rearrange the signal priority.\
This can be done for signals from **v1** and **v2** contentpacks.\
This can/has to be done for each signal.

**Usage**

![Image of the signal prioritization GUI with scrollable index](https://raw.githubusercontent.com/LandOfRails/LandOfSignals/feature/issue-69-100-bugfixing-testing-and-documentation/docs/assets/1.0.0/signal_prioritization_large_index.png)

Usage is quite simple:

After clicking on the wanted signal, the above GUI will open itself.\
On the top, there is a button labelled "Group: ...". This will show you the current group you've selected and lets you cycle through them. If you signal only has one group, it will show "Group: -" and be disabled.\
Below that, there will be 3 columns of buttons.\
On the left, there is "^" which will move the signal-state one up. This will move the signal-state above one row down. If the signal is already at the top, it will be disabled.\
In the middle, is the index and the name of the signal-state. Clicking on it will select it and display it on the right-hand side.\
On the right, there is "v" which will move the signal-state one down. This will move the signal-state below one row up. If the signal is already at the bottom, it will be disabled.\
The button on the buttom labelled "Index: ..." shows the index of the signal-states. This has to be used if the signal has more than 6 states. Moving it left and right will change the index (left is the top, right is the bottom). This will be disabled if there is less than 7 states.

Once you change the priority of a state, it will be saved. After closing the GUI the signal should refresh the priority and display another state if needed.

---

## Removement of the item selectors

We had a lot of feedback regarding the menu for the selection of items.
As one of the improvements, we decided to remove the menu completely.\
All items will be available in each creative tab directly grouped by each contentpack.

![New signals creative tab](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/creative_inventory_signals.png)

## Fixed issue with mc versions (>= 1.15.x)

If you tried using LandOfSignals 0.0.5 or 0.0.6 with Minecraft 1.15.x or 1.16.x you likely have seen the following issue:

```
-- Head --
Thread: Render thread
Stacktrace:
	at java.util.Formatter.checkText(Formatter.java:2579) ~[?:1.8.0_51] {}
-- MOD universalmodcore --
Details:
	Mod File: UniversalModCore-1.16.5-forge-1.1.3.jar
	Failure message: Universal Mod Core (universalmodcore) has failed to load correctly
		java.util.UnknownFormatConversionException: Conversion = ' '
	Mod Version: 1.1.3
	Mod Issue URL: https://github.com/TeamOpenIndustry/UniversalModCore/issues
	Exception message: java.util.UnknownFormatConversionException: Conversion = ' '
Stacktrace:
	at java.util.Formatter.checkText(Formatter.java:2579) ~[?:1.8.0_51] {}
	at java.util.Formatter.parse(Formatter.java:2565) ~[?:1.8.0_51] {}
	at java.util.Formatter.format(Formatter.java:2501) ~[?:1.8.0_51] {}
	at java.util.Formatter.format(Formatter.java:2455) ~[?:1.8.0_51] {}
	at java.lang.String.format(String.java:2928) ~[?:1.8.0_51] {}
	at cam72cam.mod.ModCore.info(ModCore.java:358) ~[?:1.1.3] {re:classloading}
	at cam72cam.mod.gui.Progress$Bar.step(Progress.java:38) ~[?:1.1.3] {re:classloading}
	at net.landofrails.stellwand.contentpacks.loader.StaticLoader.init(StaticLoader.java:40) ~[?:1.16.5-forge-0.0.5] {re:classloading}
```

This is fixed with the new version. A wrong code snippet triggered this issue. MC <= 1.14.x could handle the issue, newer versions couldn't.

## Changed Block IDs

To make sure IDs stay unique, they now contain the contentpackId (contentpackId + `:` + blockId).

![Image of the new tooltip info](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/item_name_and_tooltip.png)

Tooltips now display the pack and the blockId.

![Signalitems after update](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/item_old_signal_after_update.png)

Signalitems must be converted by clicking once into the air with each broken signal.
They will try and fetch the corresponding blockId/itemId.

![Signalboxitems after update](https://raw.githubusercontent.com/LandOfRails/LandOfSignals/develop/docs/assets/1.0.0/item_old_signalbox_after_update.png)

Signalbox-Items will break as well, but can be refreshed by clicking into the air with each broken box.

## Moved stellwand blocks to LandOfSignal signals

With the 1.0.0 version of LandOfSignals we moved most of the Stellwand Blocks to LandOfSignals-Signals.

![Creative-Tab containing Stellwandblocks](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/creative_inventory_signals.png)

They are fully functional and work with the default signalbox.\
The magnifying glass is currently missing and will be added in one of the next minor updates (planned for 1.1.0). 

## Deactivated Manipulator Tool (Will be reactivated in one of the next minor versions [~ 1.1.0])

The Manipulator Tool is currently deactivated.\
Blocks that you already shifted might shift somewhere else after this update.\
This is due to changes in the rendering logic needed for contentpack v2.

![Image of a shifted signal](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/block_old_shifted_signals_after_update.png)

Red = Blockplacement, Blue = Original shifted position, Yellow = New shifted position 

Non-shifted signals will stay in their positions.

We have planned to improve the GUI of the tool as well, which we'll reactivate in one of the next minor versions (planned for 1.1.0).

# Stellwand

## Deprecated

Originally "Stellwand" came from the 1.7.10 mod made for our ZnD server.\
After some time, it was decided to add this to LandOfSignals with UniversalModCore.\
Due to the difference in logic needed for LandOfSignals (Textures) and Stellwand (OBJ-Groups),\
it was internally split into two. Different tabs, different renderers, different contentpacksystem and so on.\
This is bad in many ways. That's why we decided to unify both systems into one.\
**Important: Old blocks still work for now but need to be replaced with the ones found under "Signals".**

Existing blocks will look like this:

![Image of the old stellwand blocks](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/blocks_deprecated_stellwand.png)

Except of the receiver and the magnifying glass every item/block has been ported to LandOfSignals.
You find them under the following tabs:
 - Signals
   - Signal Diagonal Track [DL, DR, UL, UR]
   - Dwarfsignal [bottom, top]
   - Signal HSig [Left, Right]
   - Signal Straight Track
   - Signal Straight Unisolated
   - Streckenblock
   - Track switch ["Left -> Right, Down", "Left -> Right, Up", "Right -> Left, Down", "Right -> Left, Up"]
   - 
   - Signalbox (Stellwand)
   - Signalbox Microchip (Stellwand)
   -
   - Connector
 - Assets
   - Block Filler
   - Straight track
   - Diagonal track [down - left, down - right, up - left, up - right] 

What happens if I try to place one of the old blocks?

![Warning of deprecated stellwand block](https://github.com/LandOfRails/LandOfSignals/raw/develop/docs/assets/1.0.0/message_deprecated_stellwand.png)

# New contentpacksystem v2

## Creating a new contentpack

### A example pack

Files:\
`/landofsignals.json`

`/assets/landofsignals/`streckenblock/streckenblock.json\
`/assets/landofsignals/`streckenblock/streckenblock.obj\
`/assets/landofsignals/`streckenblock/[Textures, MTL, a.s.o.]

`/assets/landofsignals/`formsignal/formsignal.json\
`/assets/landofsignals/`formsignal/formsignal.obj\
`/assets/landofsignals/`formsignal/[Textures, MTL, a.s.o.]

`/assets/landofsignals/`pedestrianlight/pedestrianlight.json\
`/assets/landofsignals/`pedestrianlight/pedestrianlight.obj\
`/assets/landofsignals/`pedestrianlight/[Textures, MTL, a.s.o.]

Files and/or paths marked as `code` need to be taken over as is and can't be changed.

### Contentpack base

**landofsignals.json**
```json
{
    "name": "Stellwand: Streckenblock",
    "packversion": "1.1",
    "author" : "SeltixSub aka Danielxs01",
    "addonversion": "2",
    "content": {
        "assets/landofsignals/streckenblock/streckenblock.json": "BLOCKCOMPLEXSIGNAL",
        "assets/landofsignals/formsignal/formsignal.json": "BLOCKCOMPLEXSIGNAL",
        "assets/landofsignals/pedestrianlight/pedestrianlight.json": "BLOCKSIGNAL"
    }
}
```

| Field        | Description                                                                                                                                  |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| name         | The name of your contentpack. Will be used for the IDs saved in each block.<br>Shouldn't be changed later and should be unique.              |
| packversion  | The version of your contentpack.<br>Can be changed later on.                                                                                 |
| author       | The author of this contentpack.<br>Can be changed later on.                                                                                  |
| addonversion | The addonversion used. Should be "2" (latest).<br>Can be changed later on. (Take a look at "Converting v1 to v2 contentpacks")               |
| content      | The content field is used for registering all your blocks. It contains paths to files with the type afterwards.<br>Can be extended later on. |

content-types:
- `BLOCKSIGNAL` Signals with different states (basically the same as with v1)
- `BLOCKCOMPLEXSIGNAL` Signals with different states and groups (more complex, more features)
- `BLOCKSIGN` Signs that have one state (text rendering will follow with another version)
- `BLOCKSIGNALBOX` Signalboxes that have one state (can be connected to signals)
- `BLOCKDECO` Assets that have one state

### Contentpack signalboxes and deco

```json
{
  "id": "my-deco-block",
  "name": "My Decoblock",
  "rotationSteps": 90,
  "base": {
    "mydecoblock/decoblock.obj": [
      {
        "textures": [
          "white"
        ],
        "obj_groups": [],
        "item": {
          "DEFAULT": {
            "translation": [
              0.5,
              0,
              0.5
            ],
            "rotation": [],
            "scaling": [
              0.5,
              0.5,
              0.5
            ]
          }
        },
        "block": {
          "translation": [
            0.5,
            0,
            0.5
          ],
          "rotation": [
            0,
            180,
            0
          ],
          "scaling": [
            1,
            1,
            1
          ]
        }
      }
    ]
  },
}
```

#### General fields
| Field         | Default | Description                                                                                                                                                     |
|---------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id            | -       | The ID of the block.<br>Shouldn't be changed later and should be unique.                                                                                        |
| name          | -       | The name of the block<br>Can be changed later on.                                                                                                               |
| rotationSteps | 10      | The steps in which the block can be rotated.<br>Optional. Allowed values: 10 - 90                                                                               |
| references    | -       | The references contain values that can be linked via the name.<br>More informations below.                                                                      |
| base          | -       | The base contains all OBJs used for rendering including textures, obj-groups and so on.<br>Can be used for all contentpack entries, it will always be rendered. |

#### Base field

| Field | Default | Description                                                                                  |
|-------|---------|----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The base field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

#### OBJ fields

| Field      | Default | Description                                                                                                            |
|------------|---------|------------------------------------------------------------------------------------------------------------------------|
| textures   | -       | The textures wanted for the OBJ.<br>If empty, MTL textures will be used.                                               |
| obj_groups | -       | The groups wanted for the OBJ.<br>If empty, all groups will be used. Will filter for values that start with the name.  |
| item       | -       | The item field contains rendering properties for the various item-types.<br>Can be replaced with "itemRefs".           |
| block      | -       | The block field contains rendering properties for the block.<br>Can be replaced with "blockRef".                       |
| itemRefs   | -       | The itemRefs contain item-types and reference-names.<br>Optional. Replaces "item".                                     |
| blockRef   | -       | The blockRef contains the reference-name.<br>Optional. Replaces "block".                                               |

item-types:
 - `DEFAULT` Used for all item-types. (In-Hand, Inventory, Dropped Item, a.s.o.)

 Will be extended with a future version. (Needs new UMC version as well)

**obj_groups** will filter for groups that start with the same name.\
For example you have the following groups: "white", "white1", "yellow", "red".\
If you added `"obj_groups": ["white"]`, the renderer would render the group "white" and "white1" as they start with this entry.

### Contentpack signs

```json
{
  "id": "my-sign",
  "name": "My Sign",
  "rotationSteps": 90,
  "writeable": true,
  "base": {
    "mysign/mysign.obj": [
      {
        "textures": [
          "text_de"
        ],
        "obj_groups": [],
        "item": {
          "DEFAULT": {
            "translation": [
              0.5,
              0,
              0.5
            ],
            "rotation": [
              0,
              90,
              0
            ],
            "scaling": []
          }
        },
        "block": {
          "translation": [
            0.5,
            0,
            0.5
          ],
          "rotation": [
            0,
            180,
            0
          ],
          "scaling": [
            1,
            1,
            1
          ]
        }
      }
    ]
  },
}
```

#### General fields
| Field         | Default | Description                                                                                                                                                     |
|---------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id            | -       | The ID of the block.<br>Shouldn't be changed later and should be unique.                                                                                        |
| name          | -       | The name of the block<br>Can be changed later on.                                                                                                               |
| rotationSteps | 10      | The steps in which the block can be rotated.<br>Optional. Allowed values: 10 - 90                                                                               |
| writeable     | false   | The writable attribute determines if you can write onto that sign.<br>Optional. Allowed values: `true`, `false`                                                 |
| references    | -       | The references contain values that can be linked via the name.<br>More informations below.                                                                      |
| base          | -       | The base contains all OBJs used for rendering including textures, obj-groups and so on.<br>Can be used for all contentpack entries, it will always be rendered. |

`writable` currently activates the GUI for entering and saving a text.
There is no validation nor rendering of the text.
This will be added in the future with the new UMC version.
This feature may change in the future as well. (According to the functions available)

#### Base field

| Field | Default | Description                                                                                  |
|-------|---------|----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The base field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

#### OBJ fields

| Field      | Default | Description                                                                                                            |
|------------|---------|------------------------------------------------------------------------------------------------------------------------|
| textures   | -       | The textures wanted for the OBJ.<br>If empty, MTL textures will be used.                                               |
| obj_groups | -       | The groups wanted for the OBJ.<br>If empty, all groups will be used. Will filter for values that start with the name.  |
| item       | -       | The item field contains rendering properties for the various item-types.<br>Can be replaced with "itemRefs".           |
| block      | -       | The block field contains rendering properties for the block.<br>Can be replaced with "blockRef".                       |
| itemRefs   | -       | The itemRefs contain item-types and reference-names.<br>Optional. Replaces "item".                                     |
| blockRef   | -       | The blockRef contains the reference-name.<br>Optional. Replaces "block".                                               |

item-types:
 - `DEFAULT` Used for all item-types. (In-Hand, Inventory, Dropped Item, a.s.o.)

 Will be extended with a future version. (Needs new UMC version as well)

**obj_groups** will filter for groups that start with the same name.\
For example you have the following groups: "white", "white1", "yellow", "red".\
If you added `"obj_groups": ["white"]`, the renderer would render the group "white" and "white1" as they start with this entry.

### Contentpack signals (BLOCKSIGNAL)

**Pedestrian light**

This is like before with v1 with a little more options available now

Signals: green, red

```json
{
  "id": "pedestrian-light",
  "name": "Pedestrian light (green/red)",
  "model": "pedestrianlight/pedestrianlight.obj",
  "rotationSteps": 10,
  "translation": [
    0.5,
    0,
    0.5
  ],
  "itemTranslation": [
    0.5,
    0,
    0.5
  ],
  "scaling": [
    1,
    1,
    1
  ],
  "itemScaling": [
    1,
    1,
    1
  ],
  "states": [
    "green",
    "red"
  ],
  "itemState": "red",
  "useBase": true,
  "base": "basetexture"
}
```

##### General fields
| Field           | Default   | Description                                                                                                                                                     |
|-----------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id              | -         | The ID of the block.<br>Shouldn't be changed later and should be unique.                                                                                        |
| name            | -         | The name of the block<br>Can be changed later on.                                                                                                               |
| model           | -         | The OBJ used for this block<br>Shouldn't be changed later on.                                                                                                   |
| rotationSteps   | 10        | The steps in which the block can be rotated.<br>Optional. Allowed values: 10 - 90                                                                               |
| useBase         | false     | The useBase attribute states if a base texture should be used.<br>Optional. Allowed values: true, false                                                         |
| base            | -         | The base can be set to render the OBJ with the given texture ignoring any states<br>Optional. (EXPERIMENTAL)                                                    |
| states          | [null]    | The signals field contains all textures/states.<br>Can be extended later on.                                                                                    |
| scaling         | [1, 1, 1] | The scaling used for the block. Comes before translation.<br>Optional.                                                                                          |
| translation     | [0, 0, 0] | The translation used for the block. Comes after scaling.<br>Optional. Shouldn't be too large. (>2)                                                              |
| itemState       | states[0] | The states attribute can be used to specify a specific texture for the item.<br>Optional. If not set, first state from `states` will be used.                   |
| itemScaling     | [1, 1, 1] | The item-scaling used for the item. Comes before item-translation.<br>Optional.                                                                                 |
| itemTranslation | [0, 0, 0] | The item-translation used for the item. Comes after item-scaling.<br>Optional.                                                                                  |


### Contentpack complex signals (BLOCKCOMPLEXSIGNAL)

#### Signal 1 (Simplest - one group, no references)

This will be the simplest of signals.
Containing only one group without any references.

Group: main_lamp (Name: "Main lamp")

Signals: off (Name: "Off"), white (Name: "White"), red (Name: "Red")

```json
{
  "id": "simple-single-lamp",
  "name": "Simple Single Lamp Signal",
  "rotationSteps": 10,
  "base": {
    "singlelampsignal/singlelampsignalbase.obj": [
      {
        "textures": [
          "base"
        ],
        "obj_groups": [],
        "item": {
          "DEFAULT": {
            "translation": [
              0.625,
              0.125,
              0
            ],
            "rotation": [
              0,
              180,
              0
            ],
            "scaling": [
              0.8,
              0.8,
              0.8
            ]
          }
        },
        "block": {
          "translation": [
            0.5,
            0,
            0.5
          ],
          "rotation": [
            0,
            180,
            0
          ],
          "scaling": [
            1,
            1,
            1
          ]
        }
      }
    ]
  },
  "signals": {
    "main_lamp": {
      "groupName": "Main lamp",
      "states": {
        "off": {
          "signalName": "Off",
          "models": {
            "singlelampsignal/singlelampsignal.obj": [
              {
                "textures": [
                  "off"
                ],
                "obj_groups": [],
                "item": {
                  "DEFAULT": {
                    "translation": [
                      0.625,
                      0.125,
                      0
                    ],
                    "rotation": [
                      0,
                      180,
                      0
                    ],
                    "scaling": [
                      0.8,
                      0.8,
                      0.8
                    ]
                  }
                },
                "block": {
                  "translation": [
                    0.5,
                    0,
                    0.5
                  ],
                  "rotation": [
                    0,
                    180,
                    0
                  ],
                  "scaling": [
                    1,
                    1,
                    1
                  ]
                }
              }
            ]
          }
        },
        "white": {
          "signalName": "White",
          "models": {
            "singlelampsignal/singlelampsignal.obj": [
              {
                "textures": [
                  "white"
                ],
                "obj_groups": [],
                "item": {
                  "DEFAULT": {
                    "translation": [
                      0.625,
                      0.125,
                      0
                    ],
                    "rotation": [
                      0,
                      180,
                      0
                    ],
                    "scaling": [
                      0.8,
                      0.8,
                      0.8
                    ]
                  }
                },
                "block": {
                  "translation": [
                    0.5,
                    0,
                    0.5
                  ],
                  "rotation": [
                    0,
                    180,
                    0
                  ],
                  "scaling": [
                    1,
                    1,
                    1
                  ]
                }
              }
            ]
          }
        },
        "red": {
          "signalName": "Red",
          "models": {
            "singlelampsignal/singlelampsignal.obj": [
              {
                "textures": [
                  "red"
                ],
                "obj_groups": [],
                "item": {
                  "DEFAULT": {
                    "translation": [
                      0.625,
                      0.125,
                      0
                    ],
                    "rotation": [
                      0,
                      180,
                      0
                    ],
                    "scaling": [
                      0.8,
                      0.8,
                      0.8
                    ]
                  }
                },
                "block": {
                  "translation": [
                    0.5,
                    0,
                    0.5
                  ],
                  "rotation": [
                    0,
                    180,
                    0
                  ],
                  "scaling": [
                    1,
                    1,
                    1
                  ]
                }
              }
            ]
          }
        }
      }
    }
  }
}
```

##### General fields
| Field         | Default | Description                                                                                                                                                     |
|---------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id            | -       | The ID of the block.<br>Shouldn't be changed later and should be unique.                                                                                        |
| name          | -       | The name of the block<br>Can be changed later on.                                                                                                               |
| rotationSteps | 10      | The steps in which the block can be rotated.<br>Optional. Allowed values: 10 - 90                                                                               |
| references    | -       | The references contain values that can be linked via the name.<br>More informations below.                                                                      |
| base          | -       | The base contains all OBJs used for rendering including textures, obj-groups and so on.<br>Can be used for all contentpack entries, it will always be rendered. |
| signals       | -       | The signals field contains all groups (This can be a single lamp or a constellation of signals that need to be switched together).<br>Can be extended later on. |

`signals` contains group-ids and the group itself.
A group can be a single lamp or connected lamps.
If your signal contains lamps that can be switched independetly, they can be seperated into different groups.
There needs to be atleast one group!

##### Base field

| Field | Default | Description                                                                                  |
|-------|---------|----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The base field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

OBJ fields can be found under "Model field"
"Model field" equals "Base field"

##### Signals field

| Field      | Default | Description                                                                                                              |
|------------|---------|--------------------------------------------------------------------------------------------------------------------------|
| "Group ID" | -       | The group ID contains the group itself. It needs to be unique and will be used internally.<br>Can't be changed later on. |

##### Group field

| Field     | Default | Description                                                                                                              |
|-----------|---------|--------------------------------------------------------------------------------------------------------------------------|
| groupName | -       | The groupName will be displayed in the signalbox on the button to switch through the groups.<br>Can be changed later on. |
| states    | -       | The states the group can have. (On, Off or Black, White, Yellow, Red for example.)<br>Can be extended later on.          |


##### States field

| Field      | Default | Description                                                                                                              |
|------------|---------|--------------------------------------------------------------------------------------------------------------------------|
| "State ID" | -       | The state ID contains the state itself. It needs to be unique and will be used internally.<br>Can't be changed later on. |

**Important** States are displayed by *priority*. Sort them in your contentpack by least important (off?) to most important (red?).

##### State field

| Field      | Default | Description                                                       |
|------------|---------|-------------------------------------------------------------------|
| signalName | -       | The signalName will be displayed.<br>Can be changed later on.     |
| models     | -       | The OBJ models that will be rendered.<br>Can be changed later on. |

##### Model field

| Field | Default | Description                                                                                   |
|-------|---------|-----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The state field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

##### OBJ fields

| Field      | Default | Description                                                                                                            |
|------------|---------|------------------------------------------------------------------------------------------------------------------------|
| textures   | -       | The textures wanted for the OBJ.<br>If empty, MTL textures will be used.                                               |
| obj_groups | -       | The groups wanted for the OBJ.<br>If empty, all groups will be used. Will filter for values that start with the name.  |
| item       | -       | The item field contains rendering properties for the various item-types.<br>Can be replaced with "itemRefs".           |
| block      | -       | The block field contains rendering properties for the block.<br>Can be replaced with "blockRef".                       |
| itemRefs   | -       | The itemRefs contain item-types and reference-names.<br>Optional. Replaces "item".                                     |
| blockRef   | -       | The blockRef contains the reference-name.<br>Optional. Replaces "block".                                               |

item-types:
 - `DEFAULT` Used for all item-types. (In-Hand, Inventory, Dropped Item, a.s.o.)

 Will be extended with a future version. (Needs new UMC version as well)

**obj_groups** will filter for groups that start with the same name.\
For example you have the following groups: "white", "white1", "yellow", "red".\
If you added `"obj_groups": ["white"]`, the renderer would render the group "white" and "white1" as they start with this entry.

#### Signal 2 (one group, with references)

This will be a simple signal.
Containing only one group but references.

```json
{
  "id": "simple-single-lamp",
  "name": "Simple Single Lamp Signal",
  "rotationSteps": 10,
  "references": {
    "contentPackItemRefs": {
      "defaultItem": {
        "translation": [
          0.625,
          0.125,
          0
        ],
        "rotation": [
          0,
          180,
          0
        ],
        "scaling": [
          0.8,
          0.8,
          0.8
        ]
      }
    },
    "contentPackBlockRefs": {
      "defaultBlock": {
        "translation": [
          0.5,
          0,
          0.5
        ],
        "rotation": [
          0,
          180,
          0
        ],
        "scaling": [
          1,
          1,
          1
        ]
      }
    }
  },
  "base": {
    "singlelampsignal/singlelampsignalbase.obj": [
      {
        "textures": [
          "base"
        ],
        "obj_groups": [],
        "itemRefs": {
          "DEFAULT": "defaultItem"
        },
        "blockRef": "defaultBlock"
      }
    ]
  },
  "signals": {
    "main_lamp": {
      "groupName": "Main lamp",
      "states": {
        "off": {
          "signalName": "Off",
          "models": {
            "singlelampsignal/singlelampsignal.obj": [
              {
                "textures": [
                  "off"
                ],
                "obj_groups": [],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "white": {
          "signalName": "White",
          "models": {
            "singlelampsignal/singlelampsignal.obj": [
              {
                "textures": [
                  "white"
                ],
                "obj_groups": [],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "red": {
          "signalName": "Red",
          "models": {
            "singlelampsignal/singlelampsignal.obj": [
              {
                "textures": [
                  "red"
                ],
                "obj_groups": [],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        }
      }
    }
  }
}
```

##### General fields
| Field         | Default | Description                                                                                                                                                     |
|---------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id            | -       | The ID of the block.<br>Shouldn't be changed later and should be unique.                                                                                        |
| name          | -       | The name of the block<br>Can be changed later on.                                                                                                               |
| rotationSteps | 10      | The steps in which the block can be rotated.<br>Optional. Allowed values: 10 - 90                                                                               |
| references    | -       | The references contain values that can be linked via the name.<br>More informations below.                                                                      |
| base          | -       | The base contains all OBJs used for rendering including textures, obj-groups and so on.<br>Can be used for all contentpack entries, it will always be rendered. |
| signals       | -       | The signals field contains all groups (This can be a single lamp or a constellation of signals that need to be switched together).<br>Can be extended later on. |

`signals` contains group-ids and the group itself.
A group can be a single lamp or connected lamps.
If your signal contains lamps that can be switched independetly, they can be seperated into different groups.
There needs to be atleast one group!

##### References field

| Field                  | Default | Description                                                                                     |
|------------------------|---------|-------------------------------------------------------------------------------------------------|
| translationRefs        | -       | Contains translations and their referencenames.<br>Optional. Arrays of 3 decimals.              |
| rotationRefs           | -       | Contains rotations and their referencenames.<br>Optional. Arrays of 3 decimals.                 |
| scalingRefs            | -       | Contains scalings and their referencenames.<br>Optional. Arrays of 3 decimals.                  |
| textureRefs            | -       | Contains texture references and their referencenames.<br>Optional. Arrays with text/strings.    |
| obj_groupRefs          | -       | Contains OBJ groups and their referencenames.<br>Optional. Arrays with text/strings.            |
| contentPackItemRefs    | -       | Contains rendering properties for the various item-types and their referencenames.<br>Optional. |
| contentPackBlockRefs   | -       | Contains rendering properties for the blocks and their referencenames.<br>Optional.             |

item-types:
 - `DEFAULT` Used for all item-types. (In-Hand, Inventory, Dropped Item, a.s.o.)

 Will be extended with a future version. (Needs new UMC version as well)

##### Base field

| Field | Default | Description                                                                                  |
|-------|---------|----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The base field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

OBJ fields can be found under "Model field"
"Model field" equals "Base field"

##### Signals field

| Field      | Default | Description                                                                                                              |
|------------|---------|--------------------------------------------------------------------------------------------------------------------------|
| "Group ID" | -       | The group ID contains the group itself. It needs to be unique and will be used internally.<br>Can't be changed later on. |

##### Group field

| Field     | Default | Description                                                                                                              |
|-----------|---------|--------------------------------------------------------------------------------------------------------------------------|
| groupName | -       | The groupName will be displayed in the signalbox on the button to switch through the groups.<br>Can be changed later on. |
| states    | -       | The states the group can have. (On, Off or Black, White, Yellow, Red for example.)<br>Can be extended later on.          |


##### States field

| Field      | Default | Description                                                                                                              |
|------------|---------|--------------------------------------------------------------------------------------------------------------------------|
| "State ID" | -       | The state ID contains the state itself. It needs to be unique and will be used internally.<br>Can't be changed later on. |

**Important** States are displayed by *priority*. Sort them in your contentpack by least important (off?) to most important (red?).

##### State field

| Field      | Default | Description                                                       |
|------------|---------|-------------------------------------------------------------------|
| signalName | -       | The signalName will be displayed.<br>Can be changed later on.     |
| models     | -       | The OBJ models that will be rendered.<br>Can be changed later on. |

##### Model field

| Field | Default | Description                                                                                   |
|-------|---------|-----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The state field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

##### OBJ fields

| Field      | Default | Description                                                                                                            |
|------------|---------|------------------------------------------------------------------------------------------------------------------------|
| textures   | -       | The textures wanted for the OBJ.<br>If empty, MTL textures will be used.                                               |
| obj_groups | -       | The groups wanted for the OBJ.<br>If empty, all groups will be used. Will filter for values that start with the name.  |
| item       | -       | The item field contains rendering properties for the various item-types.<br>Can be replaced with "itemRefs".           |
| block      | -       | The block field contains rendering properties for the block.<br>Can be replaced with "blockRef".                       |
| itemRefs   | -       | The itemRefs contain item-types and reference-names.<br>Optional. Replaces "item".                                     |
| blockRef   | -       | The blockRef contains the reference-name.<br>Optional. Replaces "block".                                               |

item-types:
 - `DEFAULT` Used for all item-types. (In-Hand, Inventory, Dropped Item, a.s.o.)

 Will be extended with a future version. (Needs new UMC version as well)

**obj_groups** will filter for groups that start with the same name.\
For example you have the following groups: "white", "white1", "yellow", "red".\
If you added `"obj_groups": ["white"]`, the renderer would render the group "white" and "white1" as they start with this entry.

#### Signal 3 (multiple groups, with references)

This will be a moderate signal.
Containing multiple groups and references.

```json
{
  "id": "streckenblock",
  "name": "Streckenblock (Off, White, Red)",
  "rotationSteps": 45,
  "references": {
    "contentPackItemRefs": {
      "defaultItem": {
        "translation": [
          0.625,
          0.125,
          0
        ],
        "rotation": [
          0,
          180,
          0
        ],
        "scaling": [
          0.8,
          0.8,
          0.8
        ]
      }
    },
    "contentPackBlockRefs": {
      "defaultBlock": {
        "translation": [
          0.5,
          0,
          0.5
        ],
        "rotation": [
          0,
          180,
          0
        ],
        "scaling": [
          1,
          1,
          1
        ]
      }
    }
  },
  "base": {
    "streckenblock/streckenblock.obj": [
      {
        "textures": [],
        "obj_groups": [
          "generalCube"
        ],
        "itemRefs": {
          "DEFAULT": "defaultItem"
        },
        "blockRef": "defaultBlock"
      }
    ]
  },
  "signals": {
    "group_top_left": {
      "groupName": "Top left lamp",
      "states": {
        "off": {
          "signalName": "Off",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "topLeftBlack"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "white": {
          "signalName": "White",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "topLeftWhite"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "red": {
          "signalName": "Red",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "topLeftRed"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        }
      }
    },
    "group_top_right": {
      "groupName": "Top right lamp",
      "states": {
        "off": {
          "signalName": "Off",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "topRightBlack"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "white": {
          "signalName": "White",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "topRightWhite"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "red": {
          "signalName": "Red",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "topRightRed"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        }
      }
    },
    "group_bottom_left": {
      "groupName": "Bottom left lamp",
      "states": {
        "off": {
          "signalName": "Off",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "bottomLeftBlack"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "white": {
          "signalName": "White",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "bottomLeftWhite"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "red": {
          "signalName": "Red",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "bottomLeftRed"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        }
      }
    },
    "group_bottom_right": {
      "groupName": "Bottom right lamp",
      "states": {
        "off": {
          "signalName": "Off",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "bottomRightBlack"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "white": {
          "signalName": "White",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "bottomRightWhite"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        },
        "red": {
          "signalName": "Red",
          "models": {
            "streckenblock/streckenblock.obj": [
              {
                "textures": [],
                "obj_groups": [
                  "bottomRightRed"
                ],
                "itemRefs": {
                  "DEFAULT": "defaultItem"
                },
                "blockRef": "defaultBlock"
              }
            ]
          }
        }
      }
    }
  }
}
```

##### General fields
| Field         | Default | Description                                                                                                                                                     |
|---------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| id            | -       | The ID of the block.<br>Shouldn't be changed later and should be unique.                                                                                        |
| name          | -       | The name of the block<br>Can be changed later on.                                                                                                               |
| rotationSteps | 10      | The steps in which the block can be rotated.<br>Optional. Allowed values: 10 - 90                                                                               |
| references    | -       | The references contain values that can be linked via the name.<br>More informations below.                                                                      |
| base          | -       | The base contains all OBJs used for rendering including textures, obj-groups and so on.<br>Can be used for all contentpack entries, it will always be rendered. |
| signals       | -       | The signals field contains all groups (This can be a single lamp or a constellation of signals that need to be switched together).<br>Can be extended later on. |

`signals` contains group-ids and the group itself.
A group can be a single lamp or connected lamps.
If your signal contains lamps that can be switched independetly, they can be seperated into different groups.
There needs to be atleast one group!

##### References field

| Field                  | Default | Description                                                                                     |
|------------------------|---------|-------------------------------------------------------------------------------------------------|
| translationRefs        | -       | Contains translations and their referencenames.<br>Optional. Arrays of 3 decimals.              |
| rotationRefs           | -       | Contains rotations and their referencenames.<br>Optional. Arrays of 3 decimals.                 |
| scalingRefs            | -       | Contains scalings and their referencenames.<br>Optional. Arrays of 3 decimals.                  |
| textureRefs            | -       | Contains texture references and their referencenames.<br>Optional. Arrays with text/strings.    |
| obj_groupRefs          | -       | Contains OBJ groups and their referencenames.<br>Optional. Arrays with text/strings.            |
| contentPackItemRefs    | -       | Contains rendering properties for the various item-types and their referencenames.<br>Optional. |
| contentPackBlockRefs   | -       | Contains rendering properties for the blocks and their referencenames.<br>Optional.             |

item-types:
 - `DEFAULT` Used for all item-types. (In-Hand, Inventory, Dropped Item, a.s.o.)

 Will be extended with a future version. (Needs new UMC version as well)

##### Base field

| Field | Default | Description                                                                                  |
|-------|---------|----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The base field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

OBJ fields can be found under "Model field"
"Model field" equals "Base field"

##### Signals field

| Field      | Default | Description                                                                                                              |
|------------|---------|--------------------------------------------------------------------------------------------------------------------------|
| "Group ID" | -       | The group ID contains the group itself. It needs to be unique and will be used internally.<br>Can't be changed later on. |

##### Group field

| Field     | Default | Description                                                                                                              |
|-----------|---------|--------------------------------------------------------------------------------------------------------------------------|
| groupName | -       | The groupName will be displayed in the signalbox on the button to switch through the groups.<br>Can be changed later on. |
| states    | -       | The states the group can have. (On, Off or Black, White, Yellow, Red for example.)<br>Can be extended later on.          |


##### States field

| Field      | Default | Description                                                                                                              |
|------------|---------|--------------------------------------------------------------------------------------------------------------------------|
| "State ID" | -       | The state ID contains the state itself. It needs to be unique and will be used internally.<br>Can't be changed later on. |

**Important** States are displayed by *priority*. Sort them in your contentpack by least important (off?) to most important (red?).

##### State field

| Field      | Default | Description                                                       |
|------------|---------|-------------------------------------------------------------------|
| signalName | -       | The signalName will be displayed.<br>Can be changed later on.     |
| models     | -       | The OBJ models that will be rendered.<br>Can be changed later on. |

##### Model field

| Field | Default | Description                                                                                   |
|-------|---------|-----------------------------------------------------------------------------------------------|
| "OBJ" | -       | The state field must contain atleast one "OBJ" path. Same OBJ can be inserted multiple times. |

##### OBJ fields

| Field      | Default | Description                                                                                                            |
|------------|---------|------------------------------------------------------------------------------------------------------------------------|
| textures   | -       | The textures wanted for the OBJ.<br>If empty, MTL textures will be used.                                               |
| obj_groups | -       | The groups wanted for the OBJ.<br>If empty, all groups will be used. Will filter for values that start with the name.  |
| item       | -       | The item field contains rendering properties for the various item-types.<br>Can be replaced with "itemRefs".           |
| block      | -       | The block field contains rendering properties for the block.<br>Can be replaced with "blockRef".                       |
| itemRefs   | -       | The itemRefs contain item-types and reference-names.<br>Optional. Replaces "item".                                     |
| blockRef   | -       | The blockRef contains the reference-name.<br>Optional. Replaces "block".                                               |

item-types:
 - `DEFAULT` Used for all item-types. (In-Hand, Inventory, Dropped Item, a.s.o.)

 Will be extended with a future version. (Needs new UMC version as well)

**obj_groups** will filter for groups that start with the same name.\
For example you have the following groups: "white", "white1", "yellow", "red".\
If you added `"obj_groups": ["white"]`, the renderer would render the group "white" and "white1" as they start with this entry.

## Converting v1 to v2 contentpacks

This part of the documentation is about how to convert your contentpack to v2.

### landofsignals.json

**Old**
```json
{
  "name": "My contentpack",
  "packversion": "1.0.0",
  "author": "MarkenJaden",
  "signals": [
    "assets/landofsignals/mycontentpack/mysignal/mysignal.json",
    "assets/landofsignals/mycontentpack/mysignal2/mysignal2.json",
    "assets/landofsignals/mycontentpack/mycontentset/mycontentset.json",
    "assets/landofsignals/mycontentpack/mycontentset2/mycontentset2.json"
  ]
}
```

**New**
```json
{
  "name": "My contentpack",
  "packversion": "1.0.0",
  "author" : "MarkenJaden",
  "addonversion": "2",
  "content": {
    "assets/landofsignals/mycontentpack/mysignal/mysignal.json": "BLOCKSIGNAL",
    "assets/landofsignals/mycontentpack/mysignal2/mysignal2.json": "BLOCKSIGNAL"
  },
  "contentpackset": [
    "assets/landofsignals/mycontentpack/mycontentset/mycontentset.json",
    "assets/landofsignals/mycontentpack/mycontentset2/mycontentset2.json"
  ]
}
```

Its important that the new "addonversion" is stated.\
Your signals (even if its a signal with only one state) need to be extended with "BLOCKSIGNAL".\
Be aware that "content" (previously "signals") now moved from being a list (`[]`) to a map (`{}`).\
You dont have to increase your version, but it would be appropriate to do so.

### Contentsets

**Old**

```json
{
  "name": "My content set",
  "signalparts": [
    "assets/landofsignals/mycontentpack/mysignal3/mysignal3.json",
    "assets/landofsignals/mycontentpack/mysignal4/mysignal4.json"
  ]
}
```

**New**

```json
{
  "name": "My content set",
  "content": {
    "assets/landofsignals/mycontentpack/mysignal3/mysignal3.json": "BLOCKSIGNAL",
    "assets/landofsignals/mycontentpack/mysignal4/mysignal4.json": "BLOCKSIGNAL"
  }
}
```

Your signals (even if its a signal with only one state) need to be extended with "BLOCKSIGNAL".\
Be aware that "content" (previously "signalparts") now moved from being a list (`[]`) to a map (`{}`).\

### Signals

**Old**

```json
{
  "id": "mysignal",
  "name": "My Signal",
  "model": "mycontentpack/mysignal/mysignal.obj",
  "translation": [
    0.77,
    -1.2,
    0.77
  ],
  "itemTranslation": [
    0.5,
    -1.0,
    0.0
  ],
  "scaling": [
    0.63,
    0.63,
    0.63
  ],
  "states": [
    "off",
    "red"
  ]
}
```

**New**

```json
{
  "id": "mysignal",
  "name": "My Signal",
  "model": "mycontentpack/mysignal/mysignal.obj",
  "translation": [
    0.77,
    -1.2,
    0.77
  ],
  "itemTranslation": [
    0.5,
    -1.0,
    0.0
  ],
  "scaling": [
    0.63,
    0.63,
    0.63
  ],
  "states": [
    "off",
    "red"
  ]
}
```

This can simply stay the same :)

# FAQ

Q1)
After upgrading to LandOfSignals 1.0.0 my signals won't render/crash my game although the contentpacks stayed exactly the same.

A1)
To improve performance, UMC uses a cache to store the textures for fast access.\
It will store all that information beyond your session which will help start the game faster after one/a few starts.\
It contains texture from all mods using UMC, which means it also contains the cached textures for ImmersiveRailroading as well.\
The cache can be corrupted after the update. You can safely delete it and start the game afterwards.\
This will force UMC to cache everything once again (from all mods including IR if installed!).\
You can find the cache folder under `.minecraft/cache`.

**Note *(1)*:** You may have to start your game multiple times if you get `OutOfMemory` Exceptions.\
This can happen if you have a lot of contentpacks and/or high resolution textures.\
If this occurs and the game is still running (did not close), keep it open for 5-20 minutes. UMC will usually keep caching the textures in the background.\
To view the current status of the caching process, you can take a look at the logs/console if available.

**Note *(2)*:** If you use the Technic Launcher, your launcher will automatically delete the cache folder after an update.\
This should prevent the issue to begin with. Exception: cache-folder is included in the modpack.

---

TODO Fill with more questions once there are any.