# Character Integration Guide

This guide explains how to integrate a custom character with the DOOM engine for SRB2.

## Quick Overview

To add a character that works with the DOOM engine, you need to:
1. Define character support methods that handle DOOM-specific mechanics
2. Register these methods with the engine
3. Optionally customize sounds, music, and other behavior

## Basic Setup

In your character definition Lua file, create a `doomcharsupport_t` table and assign it to `doom.charSupport[skinname]`:

```lua
doom.charSupport["YourCharName"] = {
    -- Your character definition here
}
```

## Core Methods

### Health System

#### `getHealth(player: player_t): integer|nil`
Returns the player's current health as an integer, or `nil` if unavailable.

```lua
methods.getHealth = function(player)
    return player.health or 100
end
```

#### `setHealth(player: player_t, health: integer): boolean`
Sets the player's health. Returns `true` if successful, `false` otherwise.

```lua
methods.setHealth = function(player, health)
    player.health = health
    return true
end
```

#### `getMaxHealth(player: player_t): integer|nil`
Returns the player's maximum health, or `nil` if unavailable. DeHacked will only respond to `mobj_t.doom.maxhealth`.

```lua
methods.getMaxHealth = function(player)
    return 200
end
```

### Armor System

#### `getArmor(player: player_t): integer|nil`
Returns the player's current armor value.

```lua
methods.getArmor = function(player)
    return player.doom.armor or 0
end
```

#### `setArmor(player: player_t, armor: integer, efficiency: number|fixed_t|nil): boolean`
Sets the player's armor with optional efficiency factor (in fixed_t units, 0-FRACUNIT).

```lua
methods.setArmor = function(player, armor, efficiency)
    player.doom.armor = armor
    player.doom.armorefficiency = efficiency or FRACUNIT
    return true
end
```

#### `getMaxArmor(player: player_t): integer|nil`
Returns the player's maximum armor capacity. DeHacked will only respond to `mobj_t.doom.maxarmor`.

```lua
methods.getMaxArmor = function(player)
    return 200
end
```

### Ammo System

#### `getCurAmmo(player: player_t): integer|false|nil`
Returns the player's current ammo for their equipped weapon.
- Returns an integer: the ammo count
- Returns `false`: the weapon doesn't use ammo
- Returns `nil`: ammo system unavailable

```lua
methods.getCurAmmo = function(player)
    if not player.doom.curwep then return nil end
    
    local wepdef = doom.weapons[player.doom.curwep]
    if not wepdef or not wepdef.ammotype then
        return false  -- No ammo needed
    end
    
    return player.doom.ammo[wepdef.ammotype] or 0
end
```

#### `getCurAmmoType(player: player_t): string|nil`
Returns the ammo type string for the player's current weapon (e.g., `"clip"`, `"shells"`), or `nil` if unavailable.

#### `getAmmoFor(player: player_t, aType: string): integer|false`
Returns the player's ammo for a specific ammo type. Returning `false` will make the default HUD use the gray number graphics.

```lua
methods.getAmmoFor = function(player, aType)
    return player.doom.ammo[aType] or 0
end
```

#### `setAmmoFor(player: player_t, aType: string, amount: integer): boolean`
Sets the player's ammo for a specific type. Returns `true` if successful.

#### `getMaxFor(player: player_t, aType: string): integer|nil`
Returns the maximum ammo capacity for a given ammo type. Returning `false` will make the default HUD use the gray number graphics.

```lua
methods.getMaxFor = function(player, aType)
    local ammodef = doom.ammos[aType]
    return ammodef and ammodef.max or nil
end
```

### Weapon System

#### `giveWeapon(player: player_t, weapon: string, doomflags: integer|nil): boolean`
Gives the specified weapon to the player. Returns `true` if the gift was successful (typically if player didn't already have it or wasn't at max ammo). The engine does not automatically call the appropriate `giveAmmo` for weapons.

Valid weapon names include: `"pistol"`, `"chaingun"`, `"shotgun"`, `"supershotgun"`, `"rocketlauncher"`, `"plasmarifle"`, `"bfg9000"`, `"chainsaw"`, `"brassknuckles"`.

```lua
methods.giveWeapon = function(player, weapon, doomflags)
	if doomflags == nil then doomflags = 0 end
	if not player or not player.doom or not weapon then
		return false
	end

	local hadWeapon = player.doom.weapons[weapon] or false
	local weaponAdded = false
	local ammoGiven = false

	-- Give weapon if not already owned
	if not hadWeapon then
		player.doom.weapons[weapon] = true
		weaponAdded = true
	end

	-- Attempt to give starting ammo
	local methods = P_GetMethodsForSkin(player)
	if methods and methods.giveAmmoFor then
		local ammoResult = methods.giveAmmoFor(player, weapon, doomflags)
		if ammoResult then
			ammoGiven = true
		end
	end

	if weaponAdded then
		DOOM_SwitchWeapon(player, weapon)
	end

	-- Return true if *either* new weapon OR ammo was given
	return weaponAdded or ammoGiven
end
```

#### `hasWeapon(player: player_t, weapon: string): boolean`
Returns `true` if the player has the specified weapon.

#### `giveAmmoFor(player: player_t, source: validsource, dflags: integer|nil): boolean`
Gives ammo to the player based on a source string. Valid sources:
- `"clip"`, `"clipbox"` - Bullet ammo (small and large)
- `"shells"`, `"shellbox"` - Shotgun ammo
- `"rocket"`, `"rocketbox"` - Rocket ammo
- `"cell"`, `"cellpack"` - Energy cells
- Weapon names: `"pistol"`, `"chaingun"`, `"shotgun"`, `"supershotgun"`, `"rocketlauncher"`, `"plasmarifle"`, `"bfg9000"`

Returns `true` if ammo was added. Weapons are not automatically called for by the engine and must be done by `giveWeapon`.

```lua
methods.giveAmmoFor = function(player, source, dflags)
	if dflags == nil then dflags = 0 end
	if not player or not player.doom then return false end

	-- source -> {ammoType, multiplier, isSinglePickup}
	local sources = {
		-- Ammo pickups
		clip      = {"bullets", 1, true},
		clipbox   = {"bullets", 5},
		shells    = {"shells", 1, true},
		shellbox  = {"shells", 5},
		rocket    = {"rockets", 1, true},
		rocketbox = {"rockets", 5},
		cell      = {"cells", 1, true},
		cellpack  = {"cells", 5},

		-- Weapons
		pistol         = {"bullets", 2},
		chaingun       = {"bullets", 2},
		shotgun        = {"shells", 2},
		supershotgun   = {"shells", 2},
		rocketlauncher = {"rockets", 2},
		plasmarifle    = {"cells", 2},
		bfg9000        = {"cells", 2},
	}

	local entry = sources[source]
	if not entry then return false end

	local aType      = entry[1]
	local multiplier = entry[2] or 1
	local isSingle   = entry[3]

	local ammoDef = doom.ammos[aType]
	if not ammoDef or ammoDef.pickupamount == nil then return false end

	-- Base amount comes from ammo definition
	local addAmount = ammoDef.pickupamount * multiplier

	-- Skill modifiers (ITYTD / NM)
	if doom.gameskill == 1 or doom.gameskill == 5 then
		addAmount = $ * 2
	end

	-- Dropped weapons give half ammo
	if (dflags & DF_DROPPED) then
		addAmount = $ / 2
	end

	-- Deathmatch single-pickup bonus
	if gametype == GT_DOOMDM and isSingle then
		addAmount = $ * 5
	end

	local curAmmo = player.doom.ammo[aType] or 0
	local maxAmmo = P_GetMethodsForSkin(player).getMaxFor(player, aType)
	if maxAmmo == nil then return false end

	player.doom.ammo[aType] = min(curAmmo + addAmount, maxAmmo)

	-- Auto-switch logic
	local weapon = DOOM_GetWeaponDef(player)
	if weapon.wimpyweapon then
		if curAmmo then
			return curAmmo ~= player.doom.ammo[aType]
		end
		DOOM_DoAutoSwitch(player, true, aType)
	end

	return curAmmo ~= player.doom.ammo[aType]
end
```

#### `doBackpack(player: player_t): nil`
Called when player picks up a backpack.

```lua
methods.doBackpack = function(player)
    player.doom.twoxammo = true
    -- Refill all ammo to max
    for aType, _ in pairs(doom.ammos) do
        player.doom.ammo[aType] = doom.getMaxFor(player, aType)
    end
end
```

### Damage and Health Gifts

#### `damage(player: mobj_t, damage: integer, attacker: player_t|mobj_t|nil, proj: mobj_t|nil, damageType: integer|nil, minhealth: integer|nil): boolean|nil`
Applies damage to the player using DOOM-style armor efficiency. Returns `true` if damage was applied, `nil` if unavailable.

**Note:** The `player` parameter is actually `mobj_t`, not `player_t`, due to a historical bug.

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

#### `giveHealth(player: player_t, healAmount: integer, expectedMaxHealth: integer|nil): boolean|nil`
Gives health to the player. Returns `true` if health was increased, `false`/`nil` if no change or unavailable. `expectedMaxHealth` takes from the `getMaxHealth` method.

```lua
methods.giveHealth = function(player, healAmount, expectedMaxHealth)
    local maxhealth = expectedMaxHealth or doom.charSupport[player.skin].getMaxHealth(player)
    local currentHealth = doom.charSupport[player.skin].getHealth(player)
    
    if currentHealth >= maxhealth then return false end
    
    doom.charSupport[player.skin].setHealth(player, min(currentHealth + healAmount, maxhealth))
    return true
end
```

#### `giveArmor(player: player_t, armorAmount: integer, efficiency: number|fixed_t|nil, expectedMaxArmor: integer|nil): boolean|nil`
Gives armor to the player with optional efficiency. Returns `true` if armor was increased. `expectedMaxArmor` takes from the `getMaxArmor` method.

#### `doPowerUp(player: player_t, powerType: poweruptype): boolean`
Gives a power-up to the player. Valid types:
- `"berserk"` - Berserk pack (usually no duration)
- `"invisibility"` - Blursphere (60 seconds)
- `"invulnerability"` - Invulnerability (30 seconds)
- `"ironfeet"` - Radiation suit (60 seconds)

Returns `true` if successful.

```lua
methods.doPowerUp = function(player, powerType)
    if powerType == "berserk" then
        player.doom.powers[pw_strength] = 1
    elseif powerType == "invisibility" then
        player.doom.powers[pw_invisibility] = 60 * TICRATE
    elseif powerType == "invulnerability" then
        player.doom.powers[pw_invulnerability] = 30 * TICRATE
    elseif powerType == "ironfeet" then
        player.doom.powers[pw_ironfeet] = 60 * TICRATE
    end
    return true
end
```

#### `hasPowerup(player: player_t, powerType: poweruptype): boolean`
Returns `true` if the player currently has the specified power-up active.

### Advanced Options

#### `shouldDealDamage(player: player_t, inflictor: mobj_t|nil, source: mobj_t|nil, damage: integer, damageType: integer|nil, minhealth: integer|nil): boolean|nil` (Optional)
Hook called before applying damage to allow your character to veto damage handling.
- Return truthy (true or non-zero) or nil to allow damage
- Return falsy (false or zero) to prevent damage

This is useful for implementing invincibility frames or special damage logic.

#### `doForcedWeaponSwitch(player: player_t, weapon: string): nil` (Optional)
Called when the game forcibly switches the player's weapon (e.g., from a Berserk Pack).

#### `shouldDoCheat(player: player_t, validcheat: string, arg: string|number|nil): boolean|nil` (Optional)
Called before a cheat command runs. Return truthy to cancel the cheat, falsy to allow it.

Valid cheats: `"idkfa"`, `"idfa"`, `"idclip"`, `"idclev"`, `"idmus"`

#### `onCheat(player: player_t, validcheat: string, arg: string|number|nil): nil` (Optional)
Hook called after a cheat command executes. Useful for logging or side-effects.

#### `onIntermission(player: player_t): nil` (Optional)
Called when the intermission screen starts.

#### `onNowEntering(player: player_t): nil` (Optional)
Called when the Intermission Screen enters the "Now Entering" state.

#### `onSoulsphere(player: player_t): nil` (Optional)
Called when the player picks up a Soulsphere.

#### `onKill(player: player_t, victim: mobj_t): nil` (Optional)
Called when the player is credited with killing an enemy.

### Weapon/HUD Flags

#### `noWeapons: boolean`
If `true`, disables the default weapon system for this character. `nil` = default behavior (uses DOOM system).

```lua
methods.noWeapons = false  -- Use DOOM weapons
```

#### `noHUD: boolean`
If `true`, disables the default HUD for this character. `nil` = default behavior (uses DOOM HUD).

```lua
methods.noHUD = false  -- Use DOOM HUD
```

### Custom Sounds and Music

#### `soundTable: validsoundentries`
Table of sound effects that can be replaced. Valid entries:
- `noway` - Sound when interacting with non-interactible line
- `oof` - Sound when landing from a big fall
- `pldeth` - Sound when player dies (normal)
- `pdiehi` - Sound when player dies (excessive damage)
- `slop` - Sound when player is gibbed
- `itemup` - Sound when collecting an item
- `wpnup` - Sound when collecting a weapon
- `getpow` - Sound when collecting a power-up

```lua
methods.soundTable = {
    itemup = sfx_pickup,
    wpnup = sfx_wpnup,
    getpow = sfx_getpow,
}
```

#### `intermusic: string`
The music lump played during intermission while playing as this character. Overrides both DOOM II and DOOM 1 intermission songs.

```lua
methods.intermusic = "INTER"
```

## Complete Example

```lua
doom.charSupport["Sonic"] = {
    noWeapons = false,
    noHUD = false,
    intermusic = "D_INTER",
    
    soundTable = {
        itemup = sfx_itemup,
        wpnup = sfx_wpnup,
    },
    
    methods = {
        getHealth = function(player)
            return player.mo.health or 100
        end,
        
        setHealth = function(player, health)
            player.mo.health = health
            return true
        end,
        
        getMaxHealth = function(player)
            return 200
        end,
        
        getArmor = function(player)
            return player.doom.armor or 0
        end,
        
        setArmor = function(player, armor, efficiency)
            player.doom.armor = armor
            player.doom.armorefficiency = efficiency or FRACUNIT
            return true
        end,
        
        hasWeapon = function(player, weapon)
            return player.doom.weapons[weapon] or false
        end,
        
        giveWeapon = function(player, weapon, doomflags)
            if not player.doom.weapons[weapon] then
                player.doom.weapons[weapon] = true
                return true
            end
            return false
        end,
        
        giveHealth = function(player, healAmount, expectedMaxHealth)
            local support = doom.charSupport[player.mo.skin].methods
            local maxhealth = expectedMaxHealth or support.getMaxHealth(player)
            local currentHealth = support.getHealth(player)
            
            if currentHealth >= maxhealth then return false end
            
            support.setHealth(player, min(currentHealth + healAmount, maxhealth))
            return true
        end,
    }
}
```

## See Also

- [Weapon System Guide](Weapon-System.md)
- [Ammo System Guide](Ammo-System.md)
- [Custom Damage Types](Damage-Types.md)
