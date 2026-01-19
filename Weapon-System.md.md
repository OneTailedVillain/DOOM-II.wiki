# Weapon System Guide

This guide explains how to create and customize weapons in the DOOM engine for SRB2.

## Quick Overview

Weapons in this engine are defined using `weapondef_t` tables. You can:
1. Register new custom weapons
2. Configure weapon damage, spread, and ammo usage
3. Define weapon animation states
4. Customize weapon behavior with actions

## Registering a Weapon

Use `doom.addWeapon()` to register a new weapon:

```lua
doom.addWeapon("customweapon", {
    -- Weapon definition here
})
```

## Weapon Definition Structure

### `weapondef_t` Fields

#### `sprite: spritenum_t` (Required)
The sprite number this weapon uses for the HUD display.

```lua
sprite = SPR_PIST,  -- Pistol sprite
```

#### `weaponslot: integer` (Required)
The inventory slot this weapon occupies. Slots typically range from 0-9.

```lua
weaponslot = 1,  -- Slot 1 (Pistol slot)
```

#### `order: integer` (Required)
The priority/order within the weapon slot (higher = lower priority). Used when multiple weapons share a slot.

```lua
order = 0,  -- First weapon in this slot
```

### Damage Configuration

#### `damage: table` (Required)
Damage values as `{min, max, steps}`:
- `min`: Minimum damage per hit
- `max`: Maximum damage per hit
- `steps`: Number of damage calculation steps (affects damage variation)

```lua
damage = {10, 20, 8},  -- Min 10, max 20, 8 steps of variation
```

#### `pellets: integer`
Number of projectiles fired per shot. Default is 1.

```lua
pellets = 1,   -- Single projectile per shot
-- or
pellets = 8,   -- Shotgun spread (8 pellets)
```

#### `shootmobj: mobjtype_t`
The type of object this weapon fires. Defaults to a hitscan raycast.

```lua
shootmobj = MT_ROCKET,  -- Fires rocket projectiles
-- or
shootmobj = MT_CHAINGUNSHOT,  -- Chaingun bullets
```

#### `raycaster: boolean`
Whether this weapon uses raycasting (hitscan). Default is `false` (uses projectiles).

```lua
raycaster = true,  -- Hitscan weapon (like shotgun or chaingun)
```

### Ammo Configuration

#### `shotcost: integer`
The ammo cost per shot.

```lua
shotcost = 1,  -- 1 ammo per shot
```

#### `ammotype: string`
The type of ammo this weapon uses. Valid types include:
- `"clip"` - Bullet ammo
- `"shells"` - Shotgun shells
- `"rocket"` - Rockets
- `"cell"` - Energy cells

```lua
ammotype = "clip",  -- Uses bullet ammo
```

### Spread Configuration

#### `spread: doomspread_t`
Weapon accuracy/spread in horizontal and vertical directions.

```lua
spread = {
    horiz = ANGLE_1 * 5.5,  -- Horizontal spread
    vert = ANGLE_1 * 3.5,   -- Vertical spread
},
```

For hitscan weapons (raycaster), spread is angular. For projectile weapons, it affects launch angle.

#### `noinitfirespread: boolean`
If `true`, only apply spread on weapon refire (not on initial shot). Useful for weapons that fire accurately on first shot but spread on rapid fire.

```lua
noinitfirespread = false,  -- Normal spread behavior
```

### Animation States

#### `states: doomweaponstates_t` (Required)
Defines the weapon's animation states:
- `idle`: Ready state (no action)
- `attack`: Firing state
- `lower`: Lowering weapon
- `raise`: Raising weapon
- `flash`: Gunflash/muzzle flash

Each state is a table of `doomstate_t` entries:

```lua
states = {
    idle = {
        {frame = 0, tics = 1, action = nil, var1 = 0, var2 = 0},
        {frame = 1, tics = 4, action = nil, var1 = 0, var2 = 0},
    },
    attack = {
        {frame = 0, tics = 4, action = A_WeaponReady, var1 = 0, var2 = 0},
        {frame = 1, tics = 6, action = A_Fire, var1 = 0, var2 = 0},
        {frame = 2, tics = 4, action = A_WeaponReady, var1 = 0, var2 = 0},
    },
    lower = {
        {frame = 0, tics = 6, action = nil, var1 = 0, var2 = 0},
    },
    raise = {
        {frame = 0, tics = 6, action = nil, var1 = 0, var2 = 0},
    },
    flash = {
        {frame = 0, tics = 5, action = nil, var1 = 0, var2 = 0},
    },
}
```

### State Structure (`doomstate_t`)

#### `frame: integer`
The frame number within the weapon sprite to display.

#### `tics: integer`
How many tics this frame displays before moving to the next state frame.

#### `action: function`
Action function to execute while in this frame. Common actions:
- `A_WeaponReady` - Weapon ready (can fire/switch)
- `A_Lower` - Lower the weapon
- `A_Raise` - Raise the weapon
- `A_Fire` - Fire the weapon
- `A_ReFire` - Continue firing if button held
- `A_DoomFire` - Special DOOM fire action

#### `var1: any` and `var2: any`
Variables passed to the action function. Usage depends on the action.

## Predefined Weapon Actions

### Basic Actions

- `A_WeaponReady()` - Weapon is ready to fire
- `A_Lower()` - Lower the weapon
- `A_Raise()` - Raise the weapon

### Firing Actions

- `A_Fire(weapon)` - Fire the weapon
- `A_ReFire(weapon)` - Continue firing (used for automatic weapons)
- `A_DoomFire(weapon)` - Special DOOM firing logic

## Complete Weapon Example: Pistol

```lua
doom.addWeapon({
    sprite = SPR_PIST,
    weaponslot = 1,
    order = 1,
    
    damage = {10, 15, 4},
    pellets = 1,
    shootmobj = nil,  -- Hitscan
    raycaster = true,
    
    shotcost = 1,
    ammotype = "clip",
    
    spread = {
        horiz = ANGLE_1 * 5.5,
        vert = ANGLE_1 * 3.5,
    },
    
    noinitfirespread = false,
    
    states = {
        idle = {
            {frame = 0, tics = 1, action = A_WeaponReady, var1 = 0, var2 = 0},
            {frame = 1, tics = 1, action = A_WeaponReady, var1 = 0, var2 = 0},
        },
        
        attack = {
            {frame = 0, tics = 4, action = A_Fire, var1 = 0, var2 = 0},
            {frame = 1, tics = 6, action = A_ReFire, var1 = 0, var2 = 0},
        },
        
        lower = {
            {frame = 0, tics = 6, action = A_Lower, var1 = 0, var2 = 0},
        },
        
        raise = {
            {frame = 0, tics = 6, action = A_Raise, var1 = 0, var2 = 0},
        },
        
        flash = {
            {frame = 0, tics = 5, action = nil, var1 = 0, var2 = 0},
        },
    },
})
```

## Complete Weapon Example: Shotgun

```lua
doom.addWeapon({
    sprite = SPR_SHOT,
    weaponslot = 3,
    order = 0,
    
    damage = {5, 15, 3},      -- Each pellet does 5-15 damage
    pellets = 8,              -- 8 pellets per shot
    shootmobj = nil,
    raycaster = true,         -- Hitscan raycast
    
    shotcost = 1,
    ammotype = "shells",
    
    spread = {
        horiz = ANGLE_1 * 11,   -- Wide horizontal spread
        vert = ANGLE_1 * 7,     -- Wide vertical spread
    },
    
    noinitfirespread = false,
    
    states = {
        idle = {
            {frame = 0, tics = 1, action = A_WeaponReady, var1 = 0, var2 = 0},
        },
        
        attack = {
            {frame = 0, tics = 3, action = A_Fire, var1 = 0, var2 = 0},
            {frame = 1, tics = 8, action = A_WeaponReady, var1 = 0, var2 = 0},
            {frame = 2, tics = 12, action = A_ReFire, var1 = 0, var2 = 0},
        },
        
        lower = {
            {frame = 0, tics = 6, action = A_Lower, var1 = 0, var2 = 0},
        },
        
        raise = {
            {frame = 0, tics = 6, action = A_Raise, var1 = 0, var2 = 0},
        },
        
        flash = {
            {frame = 0, tics = 4, action = nil, var1 = 0, var2 = 0},
        },
    },
})
```

## Complete Weapon Example: Rocket Launcher

```lua
doom.addWeapon({
    sprite = SPR_RKTL,
    weaponslot = 5,
    order = 0,
    
    damage = {20, 30, 1},      -- Rockets do high damage
    pellets = 1,               -- Single rocket per shot
    shootmobj = MT_ROCKET,     -- Fires rocket object
    raycaster = false,         -- Projectile, not hitscan
    
    shotcost = 1,
    ammotype = "rocket",
    
    spread = {
        horiz = 0,    -- Rockets go straight
        vert = 0,
    },
    
    noinitfirespread = false,
    
    states = {
        idle = {
            {frame = 0, tics = 1, action = A_WeaponReady, var1 = 0, var2 = 0},
        },
        
        attack = {
            {frame = 0, tics = 8, action = A_Fire, var1 = 0, var2 = 0},
            {frame = 1, tics = 12, action = A_ReFire, var1 = 0, var2 = 0},
        },
        
        lower = {
            {frame = 0, tics = 8, action = A_Lower, var1 = 0, var2 = 0},
        },
        
        raise = {
            {frame = 0, tics = 8, action = A_Raise, var1 = 0, var2 = 0},
        },
        
        flash = {
            {frame = 0, tics = 7, action = nil, var1 = 0, var2 = 0},
        },
    },
})
```

## Common Issues

### Weapon Won't Fire
- Check that `ammotype` is set correctly
- Verify the ammo type is registered in `doom.ammos`
- Ensure `shotcost` is appropriate for the ammo type

### Weapon Animation Looks Wrong
- Verify `frame` numbers match available sprites
- Check `tics` values aren't too fast or too slow
- Ensure all required states (idle, attack, lower, raise, flash) are defined

### Spread Is Off
- For hitscan: spread is in angle units (ANGLE_1 * n)
- For projectiles: spread affects launch angle
- Use larger values for more spread

## See Also

- [Ammo System Guide](Ammo-System.md)
- [Character Integration Guide](Character-Integration.md)
- [Action Functions Reference](Action-Functions.md)