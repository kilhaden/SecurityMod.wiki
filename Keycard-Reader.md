## Description

The Keycard Reader can be configured by using a Keycard. The first Keycard used on it sets its code.
The owner can right-click it to set the allowed access levels.

When unlocked, the Keycard Reader will emit redstone power for 3 seconds (Can be set with the config `keypadBlockAutolockTime`)

It also opens the [Reinforced Doors](Reinforced-Door) and [Reinforced Trapdoors](Reinforced-Trapdoor) of the same owner next to it.

## Recipe

![Recipe](resources/recipes/keycard_reader.png)

(Reinforced Dispenser)


## Properties

- Ownable: This is resistant to explosions, and can only be broken by the owner using the BlockRemover.
- WireNetworkSignalEmitterDevice: Emits a signal through connected wires when unlocked.


## Configs

- `keypadBlockAutolockTime`
    - **Description:** KeypadBlock autolock time in ticks (20 ticks = 1 second)
    - **Type:** `int`
    - **Default:** `60`