## Description
The Access Block can be used like a [Keypad](Keypad) or like a [Keycard Reader](Keycard-Reader).
When unlocked will emit redstone power for 3 seconds (Can be set with the config `keypadBlockAutolockTime`)


## Recipe

![Recipe](resources/recipes/access_block.png)


## Properties

- Ownable: This is resistant to explosions, and can only be broken by the owner using the BlockRemover.
- WireNetworkSignalEmitterDevice: Emits a signal through connected wires when unlocked.


## Configs

- `maskCodes`
    - **Description:** Mask codes in inputs like Keypad or AccessBlock
    - **Type:** `bool`
    - **Default:** `false`


- `keypadBlockAutolockTime`
    - **Description:** KeypadBlock autolock time in ticks (20 ticks = 1 second)
    - **Type:** `int`
    - **Default:** `60`