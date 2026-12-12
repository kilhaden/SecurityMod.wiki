## Description

A two blocks tall tower that zaps nearby enemies. The owner can turn it on and off by right-clicking it.

It zaps the nearest visible target within 8 blocks of its top. Players are prioritized over hostile mobs, including when the zap jumps to another target.
The zap never misses and then jumps to up to 2 more targets, each the nearest one within 4 blocks of the previous target that it can see.
Each jump deals 25% less damage: 4, 3 and 2.25 (2 = one heart).

- The damage goes through armor.
- Every target gets Slowness II for 2 seconds.
- It does not zap through walls, its owner, spectators or players in creative mode, unless they wear an [Incognito Mask](Incognito-Mask).

The Tesla Coil is best at close range, against groups of mobs and against players in armor.

## Recipe

![Recipe](resources/recipes/tesla_coil.png)

(Reinforced Iron Block)

## Properties

- Ownable: This is resistant to explosions, and can only be broken by the owner using the Block Remover.

## Configs

- `teslaCoilAttacksPlayers`
    - **Description:** Whether the Tesla Coil attacks other players
    - **Type:** `bool`
    - **Default:** `true`

- `teslaCoilAttacksHostileMobs`
    - **Description:** Whether the Tesla Coil attacks hostile mobs
    - **Type:** `bool`
    - **Default:** `true`

- `teslaCoilDamage`
    - **Description:** Damage dealt by each attack to its first target (2 = one heart). Damage bypasses armor
    - **Type:** `int`
    - **Default:** `4`
    - **Range:** 0 or more

- `teslaCoilAttackInterval`
    - **Description:** Time between zaps, measured in ticks (20 ticks = 1 second)
    - **Type:** `int`
    - **Default:** `20`
    - **Range:** 1 or more

- `teslaCoilRange`
    - **Description:** Maximum distance in blocks from the top of the Tesla Coil at which visible targets can be zapped
    - **Type:** `int`
    - **Default:** `8`
    - **Range:** 1 to 32

- `teslaCoilChainTargets`
    - **Description:** Number of additional targets each zap jumps to, up to 4 blocks away from the previous target. Each jump deals 25% less damage
    - **Type:** `int`
    - **Default:** `2`
    - **Range:** 0 to 8

- `teslaCoilSlownessTime`
    - **Description:** Duration of the Slowness II effect applied by each zap, measured in ticks
    - **Type:** `int`
    - **Default:** `40`
    - **Range:** 0 or more
