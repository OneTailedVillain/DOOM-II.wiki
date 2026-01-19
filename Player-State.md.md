# Player State Guide

This guide explains how to access and modify player state in the DOOM engine for SRB2.

## Quick Overview

Each player has access to comprehensive state information through the `player.doom` table. This includes health, armor, weapons, ammo, and various status indicators.

## Player Health and Armor

### Health Management

The `doomplayer_t` table tracks the player's current health through the `health` field on the player's mobj:

```lua
-- Get health (via character support method)
local health = doom.charSupport[player.mo.skin].methods.getHealth(player)

-- Set health (via character support method)
doom.charSupport[player.mo.skin].methods.setHealth(player, 100)

-- Get max health
local maxhealth = doom.charSupport[player.mo.skin].methods.getMaxHealth(player)
```

Health values:
- 0 or less: Dead
- 1-50: Low health (red damage flash)
- 51-100: Normal health
- 101+: Over-health (from Soulspheres, etc.)

### Armor Management

Armor is stored in the `doom` table:

```lua
player.doom.armor = 50                  -- Current armor points
player.doom.armorefficiency = FRACUNIT  -- Armor effectiveness (fixed_t, 0-FRACUNIT)

-- Via character support methods
doom.charSupport[player.mo.skin].methods.getArmor(player)
doom.charSupport[player.mo.skin].methods.setArmor(player, 100, FRACUNIT)
```

### Armor Classes

Different armor types have different effectiveness:

```lua
-- Green armor (33% efficiency)
player.doom.armorefficiency = FRACUNIT / 3

-- Blue armor (50% efficiency)
player.doom.armorefficiency = FRACUNIT / 2

-- IDKFA armor (33% efficiency, 200 max)
player.doom.armorefficiency = FRACUNIT / 3
```

When damage is applied, armor reduces the damage:
```
reduced_damage = damage * (FRACUNIT - efficiency) / FRACUNIT
actual_damage = damage - reduced_damage
```

## Weapon System

### Current Weapon

The current weapon information is stored across several fields:

```lua
player.doom.curwep = "pistol"       -- Current weapon name/ID
player.doom.curwepcat = 1           -- Weapon category/slot (0-9)
player.doom.curwepslot = 0          -- Order within the slot
player.doom.wepstate = "idle"       -- Current state: "idle", "attack", "lower", "raise"
player.doom.wepframe = 0            -- Current frame in animation
player.doom.weptics = 1             -- Tics remaining in current frame
player.doom.switchingweps = false   -- Is weapon currently switching?
player.doom.switchtimer = 0         -- Weapon switch animation timer
```

### Weapon Ownership

```lua
-- Check if player has a weapon
local hasWeapon = player.doom.weapons["pistol"] or false

-- Get all owned weapons
for wepname, hasit in pairs(player.doom.weapons) do
    if hasit then
        print("Player has:", wepname)
    end
end

-- Give a weapon
player.doom.weapons["chaingun"] = true
```

### Weapon Request System

```lua
-- Player wishes to switch to this weapon
player.doom.wishwep = "rocketlauncher"

-- On next weapon tic, the engine will attempt the switch
```

### Weapon Buttons and Input

```lua
player.doom.lastwepbutton = 0       -- Last weapon key pressed
player.doom.lastbuttons = 0         -- Last input buttons bitmask
player.doom.lastwepbutton = 0       -- Last fire button state
```

## Ammo System

### Ammo Storage

Ammo is stored in a table indexed by ammo type:

```lua
player.doom.ammo = {
    bullets = 150,
    shells = 20,
    rockets = 30,
    cells = 250,
}

-- Access specific ammo
local bullets = player.doom.ammo["bullets"]

-- Add ammo
player.doom.ammo["bullets"] = $ + 10

-- Set to max
local maxbullets = doom.getMaxFor(player, "bullets")
player.doom.ammo["bullets"] = maxbullets
```

### Backpack Status

```lua
player.doom.backpack = false        -- Currently has 2x ammo capacity
-- When true, max ammo is doubled (uses backpackmax from ammo definitions)
```

## Keys and Keycards

### Key Bitmasks

```lua
player.doom.keys = 0  -- Bitmask of collected keys

-- Individual key constants
doom.KEY_RED = 0x01          -- Red keycard
doom.KEY_BLUE = 0x02         -- Blue keycard
doom.KEY_YELLOW = 0x04       -- Yellow keycard
doom.KEY_SKULLRED = 0x08     -- Red skull key
doom.KEY_SKULLBLUE = 0x10    -- Blue skull key
doom.KEY_SKULLYELLOW = 0x20  -- Yellow skull key
```

### Key Operations

```lua
-- Check if player has a key
if player.doom.keys & doom.KEY_RED then
    print("Player has red key!")
end

-- Give a key
player.doom.keys = $ | doom.KEY_BLUE

-- Remove a key
player.doom.keys = $ & ~doom.KEY_YELLOW

-- Check for any key in a color
local hasRedKeys = (player.doom.keys & doom.KEY_RED) or (player.doom.keys & doom.KEY_SKULLRED)
```

## Power-ups

Power-ups are stored in the `powers` table:

```lua
player.doom.powers = {
    [pw_strength] = 0,        -- Berserk timer (counts up if active)
    [pw_ironfeet] = 0,        -- Radiation suit timer (counts down)
    [pw_invisibility] = 0,    -- Blursphere timer (counts down)
}

-- Check if player has a powerup (via skin methods)
if P_GetMethodsForSkin(player).hasPowerup(player, "berserk") then
    print("Player is berserking!")
end

-- Activate powerup
player.doom.powers[pw_invulnerability] = 30 * TICRATE  -- 30 seconds

-- Deactivate powerup
player.doom.powers[pw_ironfeet] = 0
```

### Power-up Types

| Power-up | Field | Behavior | Duration |
|----------|-------|----------|----------|
| Berserk | `pw_strength` | Counts up, player gets fist boost | No limit |
| Invisibility | `pw_invisibility` | Counts down | 60 seconds |
| Invulnerability | `pw_invulnerability` | Counts down | 30 seconds |
| Radiation Suit | `pw_ironfeet` | Counts down | 60 seconds |

## Status and Visual Effects

### Damage Flash

```lua
player.doom.damagecount = 0         -- Damage indicator (0-100+)
-- Higher values = more red screen flash
-- Decreases each tic when not taking damage

-- Trigger damage flash
player.doom.damagecount = $ + damage_amount
```

### Bonus Counter

```lua
player.doom.bonuscount = 0          -- Pickup indicator
-- Increases when picking up items
-- Decreases each tic
-- Used for pickup animation effects
```

### Attacker Tracking

```lua
player.doom.attacker = nil          -- Last mobj that damaged the player
-- Automatically cleared when damagecount reaches 0
-- Used for gibbing/death message logic
```

## Intermission State

### Intermission Fields

```lua
player.doom.killcount = 0           -- Kills in current map
player.doom.intstate = 0            -- Intermission state machine
player.doom.intpause = 0            -- Pause timer
player.doom.bcnt = 0                -- Blink counter
player.doom.cnt_time = 0            -- Time counter for display
player.doom.cnt_par = 0             -- Par time counter for display
player.doom.wintime = 0             -- Win time calculation
player.doom.frags = 0               -- Frag count (multiplayer)
```

### Saved State

```lua
player.doom.laststate = {
    ammo = {...},               -- Saved ammo counts
    weapons = {...},            -- Saved weapons
    curwep = "pistol",         -- Saved current weapon
    health = 100,              -- Saved health
    armor = 50,                -- Saved armor
    pos = {x=0, y=0, z=0},     -- Saved position
    momentum = {x=0, y=0, z=0},-- Saved momentum
    map = 1,                   -- Saved map number
}
```

## HUD and Messages

### Player Messages

```lua
player.doom.message = "Hello!"      -- Current HUD message
player.doom.messageclock = 100      -- Message display timer (in tics)

-- Setting a message
player.doom.message = "You picked up the rocket launcher!"
player.doom.messageclock = TICRATE * 3  -- Display for 3 seconds
```

### Death Camera

```lua
player.doom.killcam = nil           -- Killcam mobj (if any)
player.doom.deadtimer = 0           -- Death animation timer
```

## Interaction State

### Trigger Control

```lua
player.doom.notrigger = false       -- Disables walkover triggers
-- Set to true to prevent activation of line specials
```

### Death and Corpse

```lua
player.mo.corpse = nil              -- Corpse mobj (if any)
```

## Complete Example: Custom Health Regen

```lua
addHook("PlayerThink", function(player)
    if not player.doom then return end
    
    -- Get character support methods
    local support = doom.charSupport[player.mo.skin]
    if not support or not support.methods then return end
    
    -- Regenerate health slowly
    local health = support.methods.getHealth(player)
    local maxhealth = support.methods.getMaxHealth(player)
    
    if health < maxhealth and not player.powers[pw_flashing] then
        support.methods.setHealth(player, min(health + 1, maxhealth))
    end
    
    -- Manage damage flash
    if player.doom.damagecount > 0 then
        player.doom.damagecount = $ - 1
    end
    
    -- Clear attacker if damage flash is gone
    if player.doom.damagecount == 0 then
        player.doom.attacker = nil
    end
end)
```

## See Also

- [Character Integration Guide](Character-Integration.md)
- [Weapon System Guide](Weapon-System.md)
- [Ammo System Guide](Ammo-System.md)