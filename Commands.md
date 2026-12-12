# Commands

The access level required to use `ban`, `unban` and `banlist` can be configured with the config `requiredPermissionLevelToBanRecipes`, 
and the one for `clearAllWireConnections` and `clearAllWireConnectionsInChunk` with `requiredPermissionLevelToClearAllWireConnections`.

### `/security ban [<itemId>]`

Bans the recipe of the item that the user has in the main hand.

`[<itemId>] ` if provided bans the recipe of the item with this identifier. 


### `/security unban [<itemId>]`

Unbans the recipe of the item that the user has in the main hand.

`[<itemId>] ` if provided unbans the recipe of the item with this identifier.

### `/security banlist`

Shows the list of the recipes banned.

### `/security clearAllWireConnections`

Clears all the wire connections.

### `/security clearAllWireConnectionsInChunk`

Clears all the wire connections in the current player's chunk. 

### `/security reload`

Reloads the config file (`config/security.json5`) without restarting. Requires permission level 2, like the vanilla `/reload`.

The new values apply at once and are sent to the connected players.
