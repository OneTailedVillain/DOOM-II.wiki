# Ammo System Guide

This guide explains how to create and manage ammo types in the DOOM engine for SRB2.

## Quick Overview

Ammo in this engine is defined using `ammodef_t` tables. You can:
1. Register new ammo types
2. Configure maximum ammo capacity
3. Handle backpack bonuses
4. Manage pickup amounts

## Registering Ammo

Use `doom.addAmmo()` to register a new ammo type:

```lua
doom.addAmmo("bullets", {
    -- Ammo definition here
})
```

## Ammo Definition Structure

### `ammodef_t` Fields

#### `max: integer` (Required)
The maximum amount of this ammo the player can carry under normal circumstances.

```lua
max = 200,  -- Maximum 200 bullets
```

#### `backpackmax: integer` (Optional)
The maximum amount of this ammo the player can carry when they have the 2x ammo powerup (from backpacks).

If not specified, defaults to 2x the normal maximum:

```lua
backpackmax = 400,  -- Optional; defaults to max * 2
```

#### `icon: string` (Unused)
Reserved for future use. Typically would store the name of the ammo pickup icon.

```lua
icon = "CLIPIC",
```

#### `backpackicon: string` (Unused)
Reserved for future use. Typically would store the name of the ammo box/backpack icon.

```lua
backpackicon = "BOXIC",
```

#### Pickup Fields (Required for Ammo Pickups)

These fields define how ammo pickups map to this ammo type. They replace all hardcoded pickup logic.

##### `pickupamount: integer` (Required)
Base unit for ammo calculations. All pickup multipliers are applied to this value.

```lua
pickupamount = 10
```

`smallpickupName: string` (Optional)
Name of the small ammo pickup object.
Defaults to the ammo name if omitted.

```lua
smallpickupName = "clip"
```

`smallpickupAmount: integer (Optional)`

Multiplier applied to pickupamount for small pickups.
Defaults to 1.

`bigpickupName: string` (Optional)

Name of the large ammo pickup object.

Defaults to `<ammoname>box`.

```
bigpickupName = "clipbox"
```

## Standard Ammo Types

The engine comes with four built-in ammo types:

### Bullets/Clips

```lua
doom.addAmmo("bullets", {
	icon = "SBOAMMO1",
	pickupamount = 10,
	max = 200,
	smallpickupName = "clip",
	bigpickupName = "clipbox"
})
```

Used by: Pistol, Chaingun

**Pickup amounts:**
- Clip pickup: 10 bullets
- Box of bullets: 50 bullets

### Shotgun Shells

```lua
doom.addAmmo("shells", {
	icon = "SBOAMMO2",
	pickupamount = 4,
	max = 50,
	smallpickupName = "shells",
	bigpickupName = "shellbox"
})
```

Used by: Shotgun, Super Shotgun

**Pickup amounts:**
- Shell pickup: 4 shells
- Box of shells: 20 shells

### Rockets

```lua
doom.addAmmo("rockets", {
	icon = "SBOAMMO4",
	pickupamount = 1,
	max = 50,
	smallpickupName = "rocket",
	bigpickupName = "rocketbox"
})
```

Used by: Rocket Launcher

**Pickup amounts:**
- Rocket pickup: 1 rocket
- Box of rockets: 5 rockets

### Energy Cells

```lua
doom.addAmmo("cells", {
	icon = "SBOAMMO5",
	pickupamount = 20,
	max = 300,
	smallpickupName = "cells",
	bigpickupName = "cellpack"
})
```

Used by: Plasma Rifle, BFG 9000

**Pickup amounts:**
- Cell pickup: 20 cells
- Cell pack: 100 cells
- BFG costs 40 cells per shot

## Creating Custom Ammo

### Example: Custom Ammo for a Mod Weapon

```lua
doom.addAmmo("customammo", {
	max = 100,
	backpackmax = 200,
	icon = "CUSTOMIC",

	pickupamount = 5,
	smallpickupName = "customclip",
	bigpickupName = "custombox",
})
```

Then reference it in your weapon definition:

```lua
doom.addWeapon({
    sprite = SPR_CUSTOM,
    weaponslot = 7,
    order = 0,
    
    damage = {8, 12, 5},
    pellets = 1,
    raycaster = true,
    
    shotcost = 1,
    ammotype = "customammo",  -- Reference to custom ammo type
    
    -- ... rest of weapon definition
})
```

## Ammo Behavior and Modifiers

### Default Skill Modifiers

When the engine gives ammo automatically, it applies these modifiers in order:

1. **Difficulty modifier:**
   - "I'm too young to die" or "Nightmare!" multiplies ammo by 2

2. **Game mode modifier:**
   - Deathmatch turns small pickups into large ammo variants

3. **Dropped weapon modifier:**
   - If weapon was dropped (DF_DROPPED flag), divides ammo by 2

### Backpack System

When a player picks up a backpack:
1. Max ammo capacity doubles (uses `backpackmax`)
2. The `pw_backpack` flag/counter is set
3. The player receives ammo for every registered ammo type, using each ammo’s `smallpickupName` and `smallpickupAmount` (or their defaults).

Characters may override this behavior via adding a `doBackpack(player)` method.

```lua
-- Example backpack pickup
doom.doBackpack(player)  -- Handled by the engine
```

## Using Ammo in Weapons

### Getting Ammo

```lua
-- Get current ammo for a specific type
local ammo = player.doom.ammo["fuel"]  -- nil if not yet set

-- Get max for an ammo type
local max = doom.getMaxFor(player, "fuel")

-- Get current ammo for equipped weapon
local curAmmo = doom.getCurAmmo(player)  -- Returns integer or false (no ammo needed)
```

### Setting Ammo

```lua
-- Set specific ammo type
doom.setAmmoFor(player, "fuel", 100)

-- Give ammo from a pickup source
doom.giveAmmoFor(player, "clipbox", nil)  -- Gives large ammo box amount for bullets
```

`"clipbox"` is resolved through `doom.ammonameToPickupDef`, you should never pass ammo type names directly unless implementing custom logic.

### Ammo Table Structure

In a player's `doom` table, ammo is stored as:

```lua
player.doom.ammo = {
	bullets = 150,
	shells = 20,
	rockets = 30,
	cells = 250,
	customammo = 234,
}
```

### Ammo Pickup Resolution

Ammo pickups are resolved through an internal lookup table:

```lua
doom.ammonameToPickupDef[pickupName] = {
    ammoname,
    multiplier,
    isSinglePickup
}
```

This table is populated automatically by doom.addAmmo() and should not be modified manually.

## Ammo Pickup Events

When a player picks up ammo, several things can happen:

1. If ammo is less than max: ammo is increased by pickup amount
2. If ammo is at max: pickup is wasted (unless in Deathmatch mode)
3. If pickup source is a dropped weapon: ammo is halved

## Advanced: Custom Ammo Pickup Behavior

To customize how ammo pickups behave for your character, override the `giveAmmoFor` method:

```lua
doom.charSupport["other"].methods.giveAmmoFor = function(player, source, dflags)
	if dflags == nil then dflags = 0 end
	if not player or not player.doom then return false end

	local pickupDef = doom.ammonameToPickupDef[source]
	if not pickupDef then return false end

	local aType      = pickupDef[1]
	local multiplier = pickupDef[2] or 1
	local isSingle   = pickupDef[3]

	local ammoDef = doom.ammos[aType]
	if not ammoDef then return false end

	local addAmount = ammoDef.pickupamount * multiplier

	-- modifiers...
end
```

⚠️ Custom giveAmmoFor implementations should always resolve pickups via doom.ammonameToPickupDef to remain compatible with backpacks and custom ammo types.

## Ammo and Weapons in Different Game Modes

### Single Player
- Normal skill modifiers apply
- Backpack doubles max ammo
- Dropped weapons give half ammo

### Cooperative
- Same as single player
- Players share pickup respawns

### Deathmatch 1.0
- Small pickups convert to large pickups
- Weapons don't despawn
- Ammo pickups don't respawn

### Deathmatch 2.0
- Weapons respawn at spawn points
- Dropped weapon ammo is not halved
- Ammo respawns normally

## See Also

- [Weapon System Guide](Weapon-System.md)
- [Character Integration Guide](Character-Integration.md)
- [Damage Types Guide](Damage-Types.md)