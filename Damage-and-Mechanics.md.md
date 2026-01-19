# Game Mechanics and Damage Guide

This guide explains how to work with damage, infighting, item drops, and other such things.

## Quick Overview

This engine includes systems for:
1. Damage calculation with armor
2. Monster infighting rules
3. Item drops on death
4. Boss death specials
5. Difficulty and game mode modifiers

## Damage System

### Applying Damage

Damage is applied through `DOOM_DamageMobj`:

```lua
    DOOM_DamageMobj(
        player.mo,              -- Player mobj
        20,                     -- Damage amount
        attacker,               -- Attacking mobj
        projectile,             -- Projectile (optional)
        doom.damagetypes.fall,  -- Damage type
        10                      -- Minimum health (optional)
    )
```

### Armor Efficiency

When applying damage, armor reduces the damage based on efficiency:

```lua
local efficiency = player.mo.doom.armorefficiency or 0
local damageToHealth = FixedMul(damage, efficiency)
local damageToArmor  = damage - damageToHealth

player.mo.doom.health = player.mo.doom.health - damageToHealth
player.mo.doom.armor  = player.mo.doom.armor  - damageToArmor

if player.mo.doom.armor < 0 then
	player.mo.doom.health = player.mo.doom.health + player.mo.doom.armor
	player.mo.doom.armor = 0
end
```

(Example taken from the base methods)

### Damage Types

The engine defines several damage types:

```lua
doom.damagetypes = {
    fall = 1,                  -- Fall damage
    crush = 2,                 -- Crushing damage
    explodesplash = 3,         -- Explosion splash damage
    telefrag = 4,              -- Telefrag damage
    slime = 5,                 -- Slime/acid damage
    fire = 6,                  -- Fire damage
    exit = 7,                  -- "Attempt to leave the level" damage
    instakill = 0x80000000,    -- Special: direct health zeroing
}
```

### Special Damage: Instakill

Damage types OR'd with `doom.damagetypes.instakill` bypass armor and directly set health to zero:

```lua
-- This damage bypasses armor
local damage = doom.damagetypes.telefrag | doom.damagetypes.instakill
```

### Custom Damage Logic

Override the `shouldDealDamage` method to customize damage behavior:

```lua
doom.charSupport["yourcharacter"].methods.shouldDealDamage = function(
    player,         -- player_t
    inflictor,      -- mobj_t or nil
    source,         -- mobj_t or nil
    damage,         -- integer
    damageType,     -- integer or nil
    minhealth       -- integer or nil
)
    -- Return true to allow damage, false to deny
    
    -- Example: Prevent damage during invincibility frames
    if player.powers[pw_invulnerability] > 0 then
        return false  -- Block damage
    end
    
    -- Example: Only allow certain damage types
    if damageType == doom.damagetypes.fire then
        return false  -- This character is immune to fire
    end
    
    return true  -- Allow damage
end
```

## Monster Infighting

### Infighting Configuration

Control which monsters attack each other:

```lua
doom.immunity = {
    -- Exclude certain source types from infighting checks
    excludedSourceTypes = {},
    
    -- Specific A->B immunity pairs
    pairImmunities = {
        [MT_CYBERDEMON] = {
            [MT_SPIDER] = true,     -- Cyberdemons don't attack Spiderdemons
        },
    },
    
    -- Whether to ignore same-type attacks
    ignoreSameType = false,
    
    -- Types that should not be retaliated against
    noRetaliateAgainst = {},
    
    -- Types immune to explosion damage
    noExplosionDamage = {},
}
```

### Setting Infighting Rules

```lua
-- Enable/disable same-type attacks
doom.setIgnoreSameType(true)   -- Imps won't fight each other
doom.setIgnoreSameType(false)  -- Imps will fight

-- Add a one-way immunity
doom.addPairImmunity(MT_DOOM_CYBERDEMON, MT_DOOM_SPIDERMASTERMIND)

-- Remove an immunity
doom.removePairImmunity(MT_DOOM_CYBERDEMON, MT_DOOM_SPIDERMASTERMIND)

-- Exclude a source type from infighting checks
doom.addExcludedSourceType(MT_PROJECTILE)

-- Add a type that should not be retaliated against
doom.setNoRetaliateAgainst(MT_DOOM_BARREL, true)

-- Add a type immune to explosion damage
doom.addNoExplosionDamageType(MT_ROBOTICBOSS)
```

## Item Drops

### Drop Table

Control which items monsters drop when killed:

```lua
doom.dropTable = {
    [MT_DOOM_ZOMBIEMAN] = MT_CLIP,           -- Zombieman drops clip
    [MT_DOOM_SHOTGUNNER] = MT_SHELLS,        -- Shotgunner drops shells
    [MT_DOOM_CHAINGUNNER] = MT_CHAINGUN,     -- Chaingunner drops chaingun
    [MT_DOOM_IMP] = nil,                     -- Imp drops nothing
}
```

### Setting Drops

```lua
-- Set a drop for a monster type
doom.dropTable[MT_DOOM_BARONOFHELL] = MT_MEGASPHERE

-- Remove a drop
doom.dropTable[MT_DOOM_DEMON] = nil
```

### Dropped Item Flags

When an item is dropped, it gets the `DF_DROPPED` flag:

```lua
-- In a touch handler
if self.doom and (self.doom.flags & DF_DROPPED) then
    -- This item was dropped, apply special behavior
    -- (e.g., items with dropped flag give half ammo)
end
```

## Boss Death Specials

### Boss Death Configuration

Trigger special events when boss monsters die:

```lua
doom.bossDeathSpecials = {
    [MT_DOOM_CYBERDEMON] = {
        map = 1,        -- Trigger on map 1
        tag = 1,        -- Line tag to activate
        special = 35,   -- Line special number (35 = S1 Floor Lower to Lowest Floot)
        type = 0,       -- Optional: specific type parameter
    },
    [MT_DOOM_BARONOFHELL] = {
        map = 2,
        tag = 2,
        special = 23,   -- Exit map
    },
}
```

### Common Boss Specials

| Special | Effect |
|---------|--------|
| 23 | Exit map/level end |
| 35 | Light reset |
| 98 | Exit to secret level |
| 51 | Ceiling lower to floor |
| 25 | Ceiling crush and raise |

## Secret Exits

### Secret Exit Configuration

Set which maps serve as secret exits:

```lua
doom.secretExits = {
    [1] = 9,    -- Map 1 secret exit goes to Map 9
    [2] = 10,   -- Map 2 secret exit goes to Map 10
}
```

### Tracking Secret Exits

```lua
-- Check if player used secret exit
if doom.didSecretExit then
    print("Secret exit used!")
end

-- Reset the flag after handling
doom.didSecretExit = false
```

## Par Times

### Par Time Tables

Define expected completion times for maps:

```lua
-- DOOM 1 par times: [episode][map]
doom.doom1Pars = {
    [1] = {
        [1] = 30,   -- E1M1: 30 seconds
        [2] = 75,   -- E1M2: 75 seconds
    },
}

-- DOOM 2 par times: [map_number]
doom.doom2Pars = {
    [1] = 30,
    [2] = 90,
    [3] = 120,
}
```

### Using Par Times

```lua
-- Get par time for current map
local mapNum = gamemap
local parTime = doom.doom2Pars[mapNum]

if parTime then
    print("Par time: " .. parTime .. " seconds")
end
```

## Game Difficulty

### Skill Levels

```lua
doom.gameskill = 3  -- Current skill (1-5)
-- 1: I'm too young to die (25% monster health)
-- 2: Hey, not too rough (50% monster health)
-- 3: Hurt me plenty (100% monster health)
-- 4: Ultra-Violence (100% monster health)
-- 5: Nightmare! (fast monsters, pain elemental doubles demons)
```

### Skill Modifiers

When giving ammo on difficulties "I'm too young to die" (Skill 1) and "Nightmare!" (Skill 5), the engine multiplies by 2:

```lua
local ammoAmount = baseAmount
if doom.gameskill == 1 or doom.gameskill == 5 then
    ammoAmount = $ * 2
end
```

## Game Mode

### Game Mode Types

```lua
doom.gamemode = "shareware"    -- Shareware DOOM
-- or
doom.gamemode = "registered"   -- Registered DOOM
-- or
doom.gamemode = "commercial"   -- DOOM II
```

## Respawning

### Monster Respawn Configuration

```lua
doom.respawnmonsters = false   -- Global respawn flag

-- Respawn queue
doom.torespawn = {
    {
        time = 0,              -- Time added to table
        type = MT_IMP,         -- Object type to spawn
        x = 128 * FRACUNIT,    -- X position
        y = 256 * FRACUNIT,    -- Y position
        z = 0,                 -- Z position
    },
}
```

### Queueing Respawn

```lua
-- Add a monster to respawn queue
table.insert(doom.torespawn, {
    time = 30 * TICRATE,    -- This entity was added at leveltime == 30 seconds
    type = MT_CYBERDEMON,
    x = spawnX,
    y = spawnY,
    z = spawnZ,
})
```

## Deathmatch Specific

### Item Respawn and Weapons

In Deathmatch 2.0, weapons will always respawn where they were originally placed.

### Deathmatch Flag Behavior

| Flag | DM 1.0 | DM 2.0 |
|------|--------|--------|
| `DF_DMRESPAWN` | Respawns | No effect |
| `DF_DM2RESPAWN` | Respawns  | Respawns |

## Complete Example: Custom Damage Method

```lua
methods.damage = function(player, damage, attacker, proj, damageType, minhealth)
	local player, mobj = resolvePlayerAndMobj(player)
	if not player or not mobj then return false end
	if (player.playerstate or PST_LIVE) == PST_DEAD then return false end

	if player.mo.doom then
		local efficiency = player.mo.doom.armorefficiency or 0
		local damageToHealth = FixedMul(damage, efficiency)
		local damageToArmor  = damage - damageToHealth

		player.mo.doom.health = player.mo.doom.health - damageToHealth
		player.mo.doom.armor  = player.mo.doom.armor  - damageToArmor

		if player.mo.doom.armor < 0 then
			player.mo.doom.health = player.mo.doom.health + player.mo.doom.armor
			player.mo.doom.armor = 0
		end

		if minhealth and player.mo.doom.health < minhealth then
			player.mo.doom.health = minhealth
		end

		if player.mo.doom.health < 1 and player.playerstate == PST_LIVE then
			P_KillMobj(mobj, proj, attacker, damageType)
		else
			P_PlayRinglossSound(mobj)
		end
		return true
	end

	return false
end
```

## See Also

- [Character Integration Guide](Character-Integration.md)
- [Object Definitions Guide](Object-Definitions.md)
- [Player State Guide](Player-State.md)