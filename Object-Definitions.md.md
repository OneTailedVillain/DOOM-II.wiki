# Object Definitions Guide

This guide explains how to define custom DOOM objects (items, enemies, decorations) in the DOOM engine for SRB2.

## Quick Overview

Objects in this engine use Lua definitions that combine sprite data, behavior, and properties. You can create:
1. Items and pickups
2. Monsters and enemies
3. Decorative objects
4. Projectiles and effects

## Registration Functions

- `DefineDoomActor()` - For monsters, projectiles, and general objects
- `DefineDoomItem()` - For pickups with special pickup behavior
- `DefineDoomDeco()` - For decorative objects
- `FreeDoomStates()` - For defining reusable animation states

## Animation States

States control object behavior and animation. Each state contains:
- `frame` - Sprite frame (A, B, C, etc.)
- `tics` - Duration in game tics (35 tics = 1 second)
- `action` - Function to execute (A_DoomChase, etc.)
- `next` - Next state name (or nil for end)

Actors use these state names:
- `stand` - Idle state
- `chase` - Movement state
- `attack` - Attack animation. Goes over both `melee` and `missile` if both of those are missing.
- `melee` - Melee animation
- `missile` - Ranged attack animation
- `pain` - Damage reaction
- `die` - Death animation
- `gib` - Gib death animation

### Basic Object Definition

```lua
-- Define the object properties
local object = {
    sprite = SPR_MYOB,          -- Sprite number
    mass = 20,                  -- Object mass
    radius = 20,     -- Collision radius
    height = 32,     -- Collision height
    
    -- Physics
    flags = MF_SOLID,

    -- DOOM-Engine specific field(s)
    doomflags = DF_COUNTKILL,

    -- Spawn behavior
    health = 20,
    
    -- Sounds
    deathsound = sfx_slop,
}

-- Define animation states separately
local states = {
    stand = {
        {frame = A, tics = 10},
        {frame = B, tics = 10, next = "stand"}
    },
    chase = {
        {frame = A, tics = 3},
        {frame = B, tics = 3, next = "chase"}
    }
}

-- Register the actor with both object and states
DefineDoomActor("MyObject", object, states)
```

## Common DOOM Flags

The `doomflags` field is a bitmask of these values:

```lua
DF_DROPPED = 0x0001           -- Object was dropped by a monster/player
DF_NOBLOOD = 0x0002           -- Object doesn't bleed when damaged
DF_CORPSE = 0x0004            -- Object is a corpse
DF_COUNTKILL = 0x0008         -- Count towards kill total
DF_COUNTITEM = 0x0010         -- Count towards item total
DF_ALWAYSPICKUP = 0x0020      -- Always picked up (unused?)
DF_DROPOFF = 0x0040           -- Can drop off ledges
DF_JUSTHIT = 0x0080           -- Was just hit
DF_SHADOW = 0x0100            -- Shadow effect
DF_DMRESPAWN = 0x0200         -- Respawn in DM 1.0
DF_DM2RESPAWN = 0x0600        -- Respawn in DM 2.0. Inherently also respawns in DM 1.0.
DF_INFLOAT = 0x0800           -- In floating state
DF_TELEPORT = 0x1000          -- Was teleported this tic
```

Combine flags with bitwise OR:

```lua
doomflags = DF_COUNTKILL | DF_DMRESPAWN,
```

## Items and Pickups

### Basic Pickup Item

```lua
local object = {
    doomname = "Stimpack",
    sprite = SPR_STIM,
    
    mass = 20,
    radius = 20,
    height = 16,
    
    doomflags = DF_COUNTITEM,
    
    flags = MF_SOLID,
}

DefineDoomActor("Stimpack", object, {})
```

### Pickup with Touch Action

To make an item give something when picked up, set it up with DefineDoomItem:

```lua
local function GiveHealthCompat(funcs, player, heal, clampMax)
	-- Prefer skin-provided giveHealth if available
	if funcs.giveHealth then
		-- expectedMaxHealth is used for clamping inside giveHealth
		return funcs.giveHealth(player, heal, clampMax)
	end

	-- Fallback: manual get/set
	local health = funcs.getHealth(player)
	local newhealth = min(health + heal, clampMax)

	if newhealth <= health then
		return false
	end

	funcs.setHealth(player, newhealth)
	return true
end

local name = "Stimpack"

local object = {
	radius = 20,
	height = 16,
	doomednum = 2011,
	deathsound = sfx_itemup,
	sprite = SPR_STIM,
	doomflags = DF_ALWAYSPICKUP|DF_DM2RESPAWN
}

local states = {
		{frame = A, tics = INT32_MAX},
}

local function onPickup(item, mobj)
	if not mobj.player then return true end

	local player = mobj.player
	local funcs = P_GetMethodsForSkin(player)

	local health = funcs.getHealth(player)
	local maxhealth = funcs.getMaxHealth(player)

	if health >= maxhealth then return true end

	if GiveHealthCompat(funcs, player, 10, maxhealth) then
		DOOM_DoMessage(player, "$GOTSTIM")
	end
end

DefineDoomItem(name, object, states, onPickup)
```

### Weapon Pickups

```lua
-- Define the MakeWeaponPickup function
local function MakeWeaponPickup(def)
    return function(item, mobj)
        -- Ensure the object is picked up by a player
        if not mobj.player then
            return true
        end

        local player = mobj.player
        local funcs = P_GetMethodsForSkin(player)

        -- Handle duplicate pickups in Deathmatch
        if gametype == GT_DOOMDM then
            if funcs.hasWeapon(player, def.weapon) then
                return true
            end
        end

        -- Attempt to give the weapon to the player
        local result = funcs.giveWeapon(player, def.weapon, item.doom.flags)
        if not result then
            return true
        end

        -- Display the pickup message
        DOOM_DoMessage(player, def.message)

        return true
    end
end

-- Define the weapon object
local object = {
    radius = 20,
    height = 16,
    doomednum = 2001,  -- Unique identifier for the object
    deathsound = sfx_wpnup,
    sprite = SPR_SHOT, -- Sprite for the weapon
    doomflags = DF_COUNTITEM | DF_DMRESPAWN
}

-- Define the animation states
local states = {
    {frame = A, tics = 6},
}

-- Register the weapon with its pickup behavior
DefineDoomItem("Shotgun", object, states,
    MakeWeaponPickup{
        weapon = "shotgun",
        message = "$GOTSHOTGUN"
    }
)
```

## Monsters and Enemies

### Basic Monster

```lua
local name = "Imp"

local object = {
	health = 60,
	radius = 20,
	height = 56,
	mass = 100,
	speed = 8,
	painchance = 200,
	doomednum = 3001,
	seesound = sfx_bgsit1,
	activesound = sfx_bgact,
	painsound = sfx_popain,
	deathsound = sfx_bgdth1,
	sprite = SPR_TROO,
	doomflags = DF_COUNTKILL
}

local states = {
	stand = {
		{action = A_DoomLook, frame = A, tics = 10},
		{action = A_DoomLook, frame = B, tics = 10, next = "stand"}
	},
	chase = {
		{action = A_DoomChase, frame = A, tics = 3},
		{action = A_DoomChase, frame = A, tics = 3},
		{action = A_DoomChase, frame = B, tics = 3},
		{action = A_DoomChase, frame = B, tics = 3},
		{action = A_DoomChase, frame = C, tics = 3},
		{action = A_DoomChase, frame = C, tics = 3},
		{action = A_DoomChase, frame = D, tics = 3},
		{action = A_DoomChase, frame = D, tics = 3, next = "chase"},
	},
	attack = {
		{action = A_DoomFaceTarget, frame = E, tics = 8},
		{action = A_DoomFaceTarget, frame = F, tics = 8},
		{action = A_DoomTroopAttack, frame = G, tics = 6, next = "chase"},
	},
	pain = {
		{action = nil, frame = H, tics = 3},
		{action = A_DoomPain, frame = H, tics = 3, next = "chase"},
	},
	die = {
		{action = nil, frame = I, tics = 8},
		{action = A_DoomScream, frame = J, tics = 8},
		{action = nil, frame = K, tics = 6},
		{action = A_DoomFall, frame = L, tics = 6},
		{action = nil, frame = M, tics = -1},
	},
	gib = {
		{action = nil, frame = N, tics = 5},
		{action = A_DoomXScream, frame = O, tics = 5},
		{action = nil, frame = P, tics = 5},
		{action = A_DoomFall, frame = Q, tics = 5},
		{action = nil, frame = R, tics = 5},
		{action = nil, frame = S, tics = 5},
		{action = nil, frame = T, tics = 5},
		{action = nil, frame = U, tics = -1},
	},
}

DefineDoomActor(name, object, states)
```

## Projectiles

### Basic Projectile

```lua
local plasmastates = {
    shot = {
        {sprite = SPR_PLSS, frame = A|FF_FULLBRIGHT, tics = 6},
        {sprite = SPR_PLSS, frame = B|FF_FULLBRIGHT, tics = 6, next = "shot"},
    },

    explode = {
        {sprite = SPR_PLSE, frame = A|FF_FULLBRIGHT, tics = 4},
        {sprite = SPR_PLSE, frame = B|FF_FULLBRIGHT, tics = 4},
        {sprite = SPR_PLSE, frame = C|FF_FULLBRIGHT, tics = 4},
        {sprite = SPR_PLSE, frame = D|FF_FULLBRIGHT, tics = 4},
        {sprite = SPR_PLSE, frame = E|FF_FULLBRIGHT, tics = 4},
    },
}

FreeDoomStates("Plasma", plasmastates)

mobjinfo[MT_DOOM_PLASMASHOT] = {
    spawnstate = S_DOOM_PLASMA_SHOT1,
    seesound   = sfx_plasma,
    deathsound = sfx_firxpl,
    deathstate = S_DOOM_PLASMA_EXPLODE1,

    speed      = 25*FRACUNIT,
    radius     = 13*FRACUNIT,
    height     = 8*FRACUNIT,
    damage     = 5,
    dispoffset = 5,

    flags = MF_NOGRAVITY|MF_MISSILE,
}
```

### Projectile with Trail Effect

```lua
---@param actor mobj_t The projectile actor
local function A_Tracer(actor)
	local puff = P_SpawnMobj(actor.x, actor.y, actor.z, MT_DOOM_REVENANT_TRACER)
end

---@type StateDefs
local plasmastates = {
    shot = {
        {sprite = SPR_PLSS, frame = A, tics = 6, action = A_Tracer},
        {sprite = SPR_PLSS, frame = B, tics = 6, action = A_Tracer, next = "shot"},
    },

    explode = {
        {sprite = SPR_PLSE, frame = A, tics = 4},
        {sprite = SPR_PLSE, frame = B, tics = 4},
        {sprite = SPR_PLSE, frame = C, tics = 4},
        {sprite = SPR_PLSE, frame = D, tics = 4},
        {sprite = SPR_PLSE, frame = E, tics = 4},
    },
}

FreeDoomStates("RevenantProj", plasmastates)

mobjinfo[MT_DOOM_REVENANT_PROJECTILE] = {
    spawnstate = S_DOOM_REVENANTPROJ_SHOT1,
    seesound   = sfx_plasma,
    deathsound = sfx_firxpl,
    deathstate = S_DOOM_REVENANTPROJ_EXPLODE1,
    speed      = 25*FRACUNIT,
    radius     = 13*FRACUNIT,
    height     = 8*FRACUNIT,
    damage     = 5,
    dispoffset = 5,

    flags = MF_NOGRAVITY|MF_MISSILE,
}
```

## Decorative Objects

### Static Decoration

```lua
local name = "TallTechnoColumn"

local object = {
	radius = 16,
	height = 128,
	doomednum = 48,
	sprite = SPR_ELEC,
	bulletheight = 16,
	flags = MF_SOLID,
}

local states = {
	{frame = A, tics = INT32_MAX},
}

DefineDoomDeco(name, object, states, onPickup)
```

### Animated Decoration

```lua
local name = "TallTechnoFloorLamp"

local object = {
	radius = 16,
	height = 80,
	doomednum = 85,
	sprite = SPR_TLMP,
	bulletheight = 16,
	flags = MF_SOLID,
}

local states = {
	{frame = A|FF_FULLBRIGHT, tics = 4},
	{frame = B|FF_FULLBRIGHT, tics = 4},
	{frame = C|FF_FULLBRIGHT, tics = 4},
	{frame = D|FF_FULLBRIGHT, tics = 4},
}

DefineDoomDeco(name, object, states)
```

## Death and Corpses

### Object with Death Behavior

```lua
local object = {
	health = 20,
	radius = 10,
	height = 42,
	mass = 100,
	speed = 8,
	painchance = 200,
	doomednum = 2035,
	deathsound = sfx_barexp,
	flags = MF_SHOOTABLE|MF_SOLID,
}

local states = {
	stand = {
		{sprite = SPR_BAR1, action = nil, frame = A, tics = 10},
		{sprite = SPR_BAR1, action = nil, frame = B, tics = 10, next = "stand"}
	},
	die = {
		{sprite = SPR_BEXP, action = nil, frame = A, tics = 5},
		{sprite = SPR_BEXP, action = A_DoomScream, frame = B, tics = 5},
		{sprite = SPR_BEXP, action = nil, frame = C, tics = 5},
		{sprite = SPR_BEXP, action = A_DoomExplode, frame = D, tics = 10},
		{sprite = SPR_BEXP, action = A_DoomFall, frame = E, tics = 10},
	},
}

DefineDoomActor(name, object, states)
```

## Using doom.mthingReplacements

To spawn objects usually taking up player spawn doomednums, use the `mthingReplacements` table:

```lua
doom.mthingReplacements[MT_OLDIMPTYPE] = MT_IMP
```

This ensures old WAD references map to your new definitions.

## Complete Example: Health Pack

```lua
local function GiveHealthCompat(funcs, player, heal, clampMax)
	-- Prefer skin-provided giveHealth if available
	if funcs.giveHealth then
		-- expectedMaxHealth is used for clamping inside giveHealth
		return funcs.giveHealth(player, heal, clampMax)
	end

	-- Fallback: manual get/set
	local health = funcs.getHealth(player)
	local newhealth = min(health + heal, clampMax)

	if newhealth <= health then
		return false
	end

	funcs.setHealth(player, newhealth)
	return true
end

SafeFreeSlot("SPR_MEDI")
local name = "Medikit"

local object = {
	radius = 20,
	height = 16,
	doomednum = 2012,
	deathsound = sfx_itemup,
	sprite = SPR_MEDI,
	doomflags = DF_ALWAYSPICKUP|DF_DM2RESPAWN
}

local states = {
		{frame = A, tics = INT32_MAX},
}

local function onPickup(item, mobj)
	if not mobj.player then return true end

	local player = mobj.player
	local funcs = P_GetMethodsForSkin(player)

	local health = funcs.getHealth(player)
	local maxhealth = funcs.getMaxHealth(player)

	if health >= maxhealth then return true end

	local gained = GiveHealthCompat(funcs, player, 25, maxhealth)

	if gained then
		if health < 25 then
			DOOM_DoMessage(player, "$GOTMEDINEED")
		else
			DOOM_DoMessage(player, "$GOTMEDIKIT")
		end
	end
end

DefineDoomItem(name, object, states, onPickup)
```

## See Also

- [Character Integration Guide](Character-Integration.md)
- [Weapon System Guide](Weapon-System.md)
- [Ammo System Guide](Ammo-System.md)
