# DOOM Engine Wiki

Welcome to the DOOM Engine documentation for Sonic Robo Blast 2. This wiki contains comprehensive guides for creating PWADs, custom characters, weapons, and modifications.

## Quick Start

**New to this engine?** Start here:

1. [Character Integration Guide](Character-Integration.md) - Add your character to the DOOM weapon system
2. [Weapon System Guide](Weapon-System.md) - Create and customize weapons
3. [Ammo System Guide](Ammo-System.md) - Define ammo types and pickups

## Core Guides

### Integration & Customization

- **[Character Integration Guide](Character-Integration.md)** - Complete reference for integrating characters with the DOOM engine
  - Health and armor systems
  - Weapon and ammo management
  - Power-ups and status effects
  - Custom cheats and callbacks

### Systems Reference

- **[Weapon System Guide](Weapon-System.md)** - Define and customize DOOM weapons
  - Weapon registration and configuration
  - Damage, spread, and ammo costs
  - Animation states and actions
  - Examples for all weapon types

- **[Ammo System Guide](Ammo-System.md)** - Manage ammunition and pickups
  - Ammo type registration
  - Pickup amounts and modifiers
  - Backpack system
  - Skill-based ammo adjustments

- **[Player State Guide](Player-State.md)** - Access and modify player state
  - Health and armor management
  - Current weapon and inventory
  - Ammo storage and tracking
  - Power-ups and status indicators
  - Keys and keycards
  - Intermission and save state

- **[Object Definitions Guide](Object-Definitions.md)** - Create custom items, monsters, and effects
  - Item and pickup definitions
  - Monster spawning and behavior
  - Projectile creation
  - Decorative objects
  - Death behavior and drops

- **[Damage and Mechanics Guide](Damage-and-Mechanics.md)** - Work with DOOM game mechanics
  - Damage calculation and armor
  - Monster infighting rules
  - Item drops on death
  - Boss death specials
  - Difficulty and game mode effects

## Common Tasks

### "How do I...?"

- **...integrate a character with the DOOM engine?**
  - See: [Character Integration Guide](Character-Integration.md)

- **...create a custom weapon?**
  - See: [Weapon System Guide](Weapon-System.md)

- **...add a new ammo type?**
  - See: [Ammo System Guide](Ammo-System.md)

- **...modify player health/armor?**
  - See: [Player State Guide](Player-State.md)

- **...create custom items or enemies?**
  - See: [Object Definitions Guide](Object-Definitions.md)

- **...implement custom damage behavior?**
  - See: [Damage and Mechanics Guide](Damage-and-Mechanics.md)

## API Reference

### Key Tables and Functions

#### `doom` Global Table
The main namespace for all DOOM engine functionality:

```lua
-- Add weapons and ammo
doom.addWeapon(weaponname, weapondef_t)
doom.addAmmo(ammotype, ammodef_t)

-- Character support
doom.charSupport[skinname] = {methods = {...}}

-- Weapons and ammo
doom.weapons[weaponname] = weapondef_t
doom.ammos[ammotype] = ammodef_t

-- Game state
doom.gameskill          -- Current skill level
doom.gamemode           -- Game mode type
doom.respawnmonsters    -- Global respawn flag
doom.infighting         -- Infighting enabled
```

#### `player.doom` Table
Player-specific DOOM fields:

```lua
-- Health and armor
player.mo.health        -- Current health
player.doom.armor       -- Current armor
player.doom.armorefficiency

-- Weapons and ammo
player.doom.weapons     -- Owned weapons table
player.doom.curwep      -- Current weapon
player.doom.ammo        -- Ammo counts by type

-- Status
player.doom.powers      -- Active power-ups
player.doom.keys        -- Collected keys (bitmask)
player.doom.killcount   -- Kills in current map
```

#### `mobj.doom` Table
Object-specific DOOM fields:

```lua
mobj.doom.health        -- Object health
mobj.doom.armor         -- Object armor
mobj.doom.flags         -- DOOM flags (DF_*)
```

## Building a PWAD

### Step 1: Plan Your Content
- Decide what you want to add (weapons, items, characters, enemies)
- Check compatibility with the engine

### Step 2: Define Objects
- Create object definitions in [Object Definitions](Object-Definitions.md)
- Set up sprites, health, and behaviors

### Step 3: Create Weapons (if needed)
- Define weapons using [Weapon System Guide](Weapon-System.md)
- Configure ammo and damage

### Step 4: Integrate Characters (if applicable)
- Follow [Character Integration Guide](Character-Integration.md)
- Implement required methods

### Step 5: Test
- Load your PWAD after the engine file
- Test all interactions

## Important Notes

### Loading Order
Always load the **engine file first**, then your content:
1. Load `SL_DOOMII-v*.pk3` (the engine)
2. Load your mod/PWAD

### Type Annotations
Throughout the wiki, you'll see Lua type annotations like:

```lua
---@param damage integer
---@return boolean
function applyDamage(damage) end
```

These are documentation hints. They describe parameter types and return values but don't affect runtime behavior.

### Engine Compatibility
This engine is built for SRB2 and includes support for:
- Classic DOOM WADs
- DOOM II WADs
- Chex Quest
- Various SRB2 versions

## Troubleshooting

### Common Issues

**Weapon won't fire?**
- Check ammo type is registered
- Verify `shotcost` is correct
- Ensure weapon has all required states

**Character health system not working?**
- Implement all required `methods` in character support
- Verify method signatures match expected types

**Items not dropping from monsters?**
- Check `doom.dropTable` configuration
- Verify item type is defined

**Monster not taking damage?**
- Check `DF_COUNTKILL` flag is set
- Verify damage method is implemented

For more help, see the individual guides above.

## Contributing

Found an issue or have suggestions? Consider contributing to improve the documentation or engine!

## See Also

- [Main README](../README.md) - Project overview and build instructions
- [Build Guide](../build.py) - Build system documentation
