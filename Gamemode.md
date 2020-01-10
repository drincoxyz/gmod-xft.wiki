# GM:DrawHUD3D2D

> 📙 Client

Called to draw 3D2D HUD elements.

> **Note**: This is a rendering hook with a 3D rendering context. This means that the only rendering functions will work in it are [functions with a 3D rendering context](https://wiki.garrysmod.com/page/Category:3D_Rendering_Functions).

# GM:StartRound

> 📘 Server

Starts a new round.

# GM:SetState

> 📚 Shared

Sets the current state of the game.

## Arguments

1. [number](https://wiki.garrysmod.com/page/Category:number) The game state. Uses the [STATE](https://github.com/drincoxyz/gmod-xft/wiki/Enumerations#state) enumerations.

# GM:GetState

> 📚 Shared

Returns the current state of the game.

## Returns

1. [number](https://wiki.garrysmod.com/page/Category:number) The game state. Uses the [STATE](https://github.com/drincoxyz/gmod-xft/wiki/Enumerations#state) enumerations.

# GM:SetTeam

> 📚 Shared

Assigns a team ID to a team slot.

## Arguments

1. [number](https://wiki.garrysmod.com/page/Category:number) The team slot.
2. [number](https://wiki.garrysmod.com/page/Category:number) The team ID.

# GM:GetTeam

> 📚 Shared

Returns the team ID of a team slot.

## Return

1. [number](https://wiki.garrysmod.com/page/Category:number) The team slot.

# GM:GetTeamSlot

> 📚 Shared

Returns the team slot of a team ID.

## Return

1. [number](https://wiki.garrysmod.com/page/Category:number) The team ID.