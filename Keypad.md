## Description

The Keypad is used by right-clicking it, and entering a numerical passcode. 
Once the keycode is set, right-clicking the keypad will allow you to enter the code.
When unlocked the keypad will emit redstone power for 3 seconds (Can be set with the config `keypadBlockAutolockTime`)

It also opens the [Reinforced Doors](Reinforced-Door) and [Reinforced Trapdoors](Reinforced-Trapdoor) of the same owner next to it.

## Recipe

![Recipe](resources/recipes/keypad.png)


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

## Demo
![Demo](resources/demos/keypad_door.gif)
![Demo](resources/demos/keypad_redstone.gif)