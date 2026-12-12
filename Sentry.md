## Description

A turret that shoots enemies from afar. The owner can turn it on and off by right-clicking it.

It shoots the nearest visible target within 32 blocks, five times per second. Each bullet deals 3 damage (2 = one heart), reduced by armor.
Players are prioritized over hostile mobs.
Bullets travel to the target's position at the moment the Sentry fires, so targets can dodge them by moving sideways, especially at long range. 
The Sentry does not target its owner, spectators or players in creative mode, unless they are wearing an [Incognito Mask](Incognito-Mask).

## Recipe

![Recipe](resources/recipes/sentry.png)

(Reinforced Dispenser and Reinforced Iron Block)

## Properties

- Ownable: This is resistant to explosions, and can only be broken by the owner using the BlockRemover.


## Configs

- `sentryAttacksPlayers`
    - **Description:** Whether the Sentry attacks other players
    - **Type:** `bool`
    - **Default:** `true`

- `sentryAttacksHostileMobs`
    - **Description:** Whether the Sentry attacks hostile mobs
    - **Type:** `bool`
    - **Default:** `true`

- `sentryBulletDamage`
    - **Description:** Damage of each bullet (2 = one heart). Armor reduces it
    - **Type:** `int`
    - **Default:** `3`
    - **Range:** 0 or more

- `sentryAttackInterval`
    - **Description:** Time in ticks between shots (20 ticks = 1 second)
    - **Type:** `int`
    - **Default:** `4`
    - **Range:** 1 or more

- `sentryRange`
    - **Description:** Distance in blocks at which the Sentry shoots targets it can see
    - **Type:** `int`
    - **Default:** `32`
    - **Range:** 1 to 128
