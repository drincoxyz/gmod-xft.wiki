# GM:GetLerped3D2DHUDAng

> 📙 Client

Returns the lerped angle used for 3D2D HUD elements.

## Returns

1. [Angle](https://wiki.garrysmod.com/page/Category:Angle) The angle.

# GM:EyePos3D2D

> 📙 Client

Returns the position used for drawing 3D2D HUD elements.

## Returns

1. [Vector](https://wiki.garrysmod.com/page/Category:Vector) The position.

# GM:EyeAngles3D2D

> 📙 Client

Returns the angle used for drawing 3D2D HUD elements.

## Returns

1. [Angle](https://wiki.garrysmod.com/page/Category:Angle) The angle.

# GM:DrawHUD3D2D

> 📙 Client

Called to draw 3D2D HUD elements.

> **Note**: This is called during [GM:PostDrawTranslucentRenderables](https://wiki.garrysmod.com/page/GM/PostDrawTranslucentRenderables).

> **Note**: This is a rendering hook with a 3D rendering context. This means that the only rendering functions will work in it are [functions with a 3D rendering context](https://wiki.garrysmod.com/page/Category:3D_Rendering_Functions).

# GM:DrawHealth

> 📙 Client

Called to draw the player's health indicator.

> **Note**: This wont be called if the player is a spectator and isn't spectating another player.

> **Note**: This is a rendering hook with a 3D rendering context. This means that the only rendering functions will work in it are [functions with a 3D rendering context](https://wiki.garrysmod.com/page/Category:3D_Rendering_Functions).

## Arguments

1. [Player](https://wiki.garrysmod.com/page/Category:Player) The player.
2. [number](https://wiki.garrysmod.com/page/Category:number) The player's current health.
3. [number](https://wiki.garrysmod.com/page/Category:number) The player's maximum health.

# GM:StartRound

> 📘 Server

Starts a new round.

# GM:SetDefaultPlayerModel

> 📘 Server

Sets the default player model.

## Arguments

1. [string](https://wiki.garrysmod.com/page/Category:string) The model.

# GM:GetDefaultPlayerModel

> 📘 Server

Returns the default player model.

## Returns

1. [string](https://wiki.garrysmod.com/page/Category:string) The model.

# GM:GetClock

> 📚 Shared

Returns the remaining time left in the match.

## Returns

1. [number](https://wiki.garrysmod.com/page/Category:number) Remaining time.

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