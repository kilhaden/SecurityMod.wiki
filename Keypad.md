## Description

The Keypad is used by right-clicking it, and introducing a numerical passcode. 
Once the keycode is set, right-clicking the keypad will allow you to enter the code. 
If it's correct, the keypad will emit redstone power for 3 seconds (Can be set with the config `keypadBlockAutolockTime`)

## Recipe

![Recipe](resources/recipes/keypad.png)


## Properties

- Ownable: This is resistant to explosions, and can only be broken by the owner using the BlockRemover.
- WireNetworkSignalEmitterDevice: Emits a signal through connected wires when unlocked.


## Demo
![Demo](resources/demos/keypad_door.gif)
![Demo](resources/demos/keypad_redstone.gif)