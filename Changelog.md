# Changelog

## 0.2.0
- Added: Incognito Mask and Admin Inspector.
- Added: Security creative tab with all of the mod's blocks and items.
- Added: `/security reload` command to reload the config without restarting.
- Added: Reinforced variants of more building blocks.
- Added: More Secret Doors, Disguised mines and Pitfall Trap variants.
- Changed: Disguised mines no longer explode when the block below them is removed, except for those disguised as sand, red sand or gravel.
- Changed: Sentry is now a block and can be stacked.
- Changed: Tesla Coil and Sentry damage and ranges.
- Changed: Ownership is now checked using player UUIDs.
- Changed: Block Remover, Remote Detonator and Wire Tool no longer require sneaking.
- Changed: Keypads, Keycard Readers and Access Blocks now start locked.
- Changed: Block Reinforcer only loses durability when it reinforces a block.
- Changed: Block Remover only loses durability when it removes a block.
- Changed: Reinforced Doors and Reinforced Trapdoors now stay open as long as their wire or any device owned by the same player placed next to them is active.
- Changed: Retinal Scanners can now be connected with the Wire Tool.
- Changed: Pitfall Traps collapse when a solid block is placed on them.
- Changed: Tesla Coil lightning animation.
- Fixed: Reinforced Chest items not rendering when the other half of a large chest was missing.
- Fixed: Block Remover not working on the upper half of Reinforced Doors and other double blocks.
- Fixed: Wire Tool not working on the upper half of Reinforced Doors.
- Fixed: Secret Doors could not be connected with the Wire Tool.
- Fixed: Various Wire Tool and wire bugs.

## 0.1.7
- Fixed: Reinforced Keypad Chest.

## 0.1.6
- Added: Large Reinforced Chests, Large Reinforced Keypad Chests and Large Reinforced Retinal Chests.
- Added: Terracotta and Concrete can now be reinforced.
- Added: Reinforced Trapdoor.
- Changed: Reinforced Levers and Reinforced Buttons can now open Reinforced Doors and Reinforced Trapdoors.
- Changed: Keypads can now be placed facing up or down.
- Fixed: Ctrl + click on items in Reinforced Chests now transfers items to the first slot instead of the last one.
- Fixed: Transparency issues with the Pitfall Trap and Reinforced Door models.

## 0.1.5
- Fixed: Reinforced Keypad Chest for version 1.20.1.

## 0.1.4
- Added: Coil and Tesla Coil.
- Added: Keycard.
- Added: Keycard Writer.
- Added: Keycard Reader and Access Block.
- Added: Remote Detonator.
- Added: Default config values file.
- Added: Config to highlight reinforced blocks with a darker tint.
- Changed: Increased default Block Reinforcer Level 2 uses from 3000 to 4500.
- Changed: Sentry now attacks hostile mobs.

## 0.1.3
- Added: Reinforced Lever and Reinforced Button.
- Fixed: Orphan connections when a connected device is removed.
- Fixed: Bug in the Block Reinforcer GUI where blocks placed in the input slot would disappear if the output slot was not empty.

## 0.1.2
- Changed: The Retinal Scanner can now open Reinforced Doors.
- Fixed: Previously, any user could use the wire tool. Now only the owner of the device can use it.
- Fixed: Previously, any user could link a camera. Now only the owner can do so.
- Added: Support for version 1.20.1.

## 0.1.1
- Added: Recipes for Fake Water Bucket and Fake Lava Bucket.
- Added: Camera Monitor and Security Camera.
- Added: Wire Tool.
- Fixed: Secret Doors now drop their item when broken.