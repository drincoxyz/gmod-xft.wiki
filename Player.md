These functions can be called on [Player](https://wiki.garrysmod.com/page/Category:Player) entities.

# Player:PickupItem

> 📘 Server

Attempts to make the player pick up an item.

## Arguments

1. [Entity](https://wiki.garrysmod.com/page/Category:Entity) The item.

## Returns

1. [boolean](https://wiki.garrysmod.com/page/Category:boolean) The player successfully picked up the item. Can be false if the player is already carrying an item, or if the item is already being carried by another player.

# Player:DropItem

> 📘 Server

Attempts to make the player drop their current item.

## Returns

1. [boolean](https://wiki.garrysmod.com/page/Category:boolean) The player successfully dropped their item. Can be false if the player isn't carrying an item.

# Player:CanJoinTeam

> 📚 Shared

Returns true if the player can join a team.

## Arguments

1. [number](https://wiki.garrysmod.com/page/Category:number) The team ID.

## Returns

1. [boolean](https://wiki.garrysmod.com/page/Category:boolean) The player can join the team.

# Player:GetTeamSlot

> 📚 Shared

Returns the team slot of the player's current team.

## Returns

1. [number](https://wiki.garrysmod.com/page/Category:number) The team slot.

# Player:SetNextTeamSwitch

> 📚 Shared

Sets the next time the player can switch teams again, in [CurTime](https://wiki.garrysmod.com/page/Global/CurTime) format.

## Arguments

1. [number](https://wiki.garrysmod.com/page/Category:number) The next time the player can switch teams again.

# Player:GetNextTeamSwitch

> 📚 Shared

Returns the next time the player can switch teams again, in [CurTime](https://wiki.garrysmod.com/page/Global/CurTime) format.

## Returns

1. [number](https://wiki.garrysmod.com/page/Category:number) The next time the player can switch teams again.

# Player:SetPlayerModel

> 📚 Shared

Sets the player model the player should use.

## Arguments

1. [string](https://wiki.garrysmod.com/page/Category:string) The player model.

# Player:GetPlayerModel

> 📚 Shared

Returns the player model the player should use.

## Returns

1. [string](https://wiki.garrysmod.com/page/Category:string) The player model.

# Player:SetItem

> 📚 Shared

Sets the item the player is carrying.

## Returns

1. [Entity](https://wiki.garrysmod.com/page/Category:Entity) The item.

# Player:GetItem

> 📚 Shared

Returns the item the player is carrying.

## Returns

1. [Entity](https://wiki.garrysmod.com/page/Category:Entity) The item.

# Player:SetLastItemPickup

> 📚 Shared

Sets the last time the player picked up an item, in [CurTime](https://wiki.garrysmod.com/page/Global/CurTime) format.

## Arguments

1. [number](https://wiki.garrysmod.com/page/Category:number) The last time the player picked up an item.

# Player:GetLastItemPickup

> 📚 Shared

Returns the last time the player picked up an item, in [CurTime](https://wiki.garrysmod.com/page/Global/CurTime) format.

## Returns

1. [number](https://wiki.garrysmod.com/page/Category:number) The last time the player picked up an item.

# Player:SetLastItemDrop

> 📚 Shared

Sets the last time the player dropped an item, in [CurTime](https://wiki.garrysmod.com/page/Global/CurTime) format.

## Arguments

1. [number](https://wiki.garrysmod.com/page/Category:number) The last time the player dropped an item.

# Player:GetLastItemDrop

> 📚 Shared

Returns the last time the player dropped an item, in [CurTime](https://wiki.garrysmod.com/page/Global/CurTime) format.

## Returns

1. [number](https://wiki.garrysmod.com/page/Category:number) The last time the player dropped an item.