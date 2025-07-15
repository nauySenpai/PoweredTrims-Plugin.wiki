# 🛡️ PoweredTrims Wiki

Welcome to the complete PoweredTrims documentation! This wiki covers everything you need to know about installing, configuring, and using PoweredTrims.

---

## 📚 Table of Contents

### 🚀 **Getting Started**
- [Installation](#-installation)
- [Quick Setup](#-quick-setup)
- [First Steps](#-first-steps)

### 🎮 **Gameplay**
- [How It Works](#-how-it-works)
- [Trim Effects](#-trim-effects)
- [Set Bonuses](#-set-bonuses)
- [Trim Combinations](#-trim-combinations)

### ⚙️ **Configuration**
- [File Structure](#-file-structure)
- [Main Config](#-main-config)
- [Trim Configs](#-trim-configs)
- [Lore Templates](#-lore-templates)

### 🔧 **Administration**
- [Commands](#-commands)
- [Permissions](#-permissions)
- [Troubleshooting](#-troubleshooting)

### 📖 **Examples**
- [Example Configurations](#-example-configurations)
- [Custom Lore](#-custom-lore)
- [Set Bonus Setup](#-set-bonus-setup)

---

## 🚀 Installation

### 📋 **Requirements**
- **Minecraft Server**: 1.20+ (Paper/Spigot/Bukkit)
- **Java**: 17 or higher
- **Dependencies**: None required

### 📦 **Download & Install**
1. Download `PoweredTrims-1.0.0.jar` from releases
2. Place in your server's `plugins/` folder
3. Restart your server
4. **Done!** Plugin auto-generates all configs

### ✅ **Verification**
After restart, check for:
```
plugins/PoweredTrims/
├── config.yml
├── lore-format.yml
└── trims/ (198 files)
```

---

## ⚡ Quick Setup

### 🎯 **Zero Configuration**
PoweredTrims works **immediately** after installation:
- All 198 trim combinations pre-configured
- Balanced attributes and effects
- Professional lore templates
- Set bonuses ready to use

### 🔧 **Optional Customization**
Want to customize? Edit these files:
- `config.yml` - Main settings and messages
- `lore-format.yml` - Lore appearance
- `trims/<pattern>/<material>.yml` - Individual trim configs

---

## 🎮 How It Works

### 🔹 **Individual Trim Effects**
Every armor piece with a trim provides:
- **Custom Attributes** - Armor, attack speed, movement speed, etc.
- **Potion Effects** - Speed, Resistance, Water Breathing, etc.
- **Beautiful Lore** - Shows stats and effects clearly

### 🎯 **Set Bonus System**
Wear **4 pieces** of armor with the **same trim pattern** to unlock:
- **Enhanced Effects** - Stronger versions of individual bonuses
- **Unique Abilities** - Pattern-specific legendary powers
- **Material Flexibility** - Mix materials within same pattern

### 📊 **Example**
```
Sentry Pattern Set Bonus:
- Individual: +2 Armor per piece
- Set Bonus: +4 Armor, Resistance II, Regeneration I
```

---

## 🎨 Trim Effects

### ⚡ **Bolt Pattern** (Lightning/Speed)
**Individual Effects:**
- Movement Speed +20%
- Attack Speed +15%
- Speed I effect

**Set Bonus:**
- Movement Speed +40%
- Attack Speed +30%
- Speed II + Haste I

### 🏰 **Sentry Pattern** (Guardian/Defense)
**Individual Effects:**
- +3 Armor per piece
- Resistance I
- +2 Armor Toughness

**Set Bonus:**
- +6 Armor bonus
- Resistance II
- Regeneration I

### 🌊 **Coast Pattern** (Water/Ocean)
**Individual Effects:**
- Water Breathing
- Dolphins Grace
- +1 Luck

**Set Bonus:**
- Conduit Power
- Enhanced Dolphins Grace
- Night Vision underwater

### 👻 **Vex Pattern** (Phantom/Flying)
**Individual Effects:**
- Slow Falling
- Jump Boost I
- +10% Movement Speed

**Set Bonus:**
- Jump Boost II
- Slow Falling (permanent)
- Levitation on demand

### 🌿 **Wild Pattern** (Nature/Beast)
**Individual Effects:**
- +2 Attack Damage
- Strength I
- Jump Boost I

**Set Bonus:**
- Strength II
- +4 Attack Damage
- Health Boost II

### 👁️ **Eye Pattern** (Vision/Utility)
**Individual Effects:**
- Night Vision
- +3 Luck
- +1 Armor

**Set Bonus:**
- Permanent Night Vision
- +6 Luck
- Glowing enemies

### 🔮 **Spire Pattern** (Magic/Arcane)
**Individual Effects:**
- +4 Luck
- Regeneration I
- +1 Armor

**Set Bonus:**
- +8 Luck
- Regeneration II
- Absorption hearts

### 🤫 **Silence Pattern** (Stealth/Shadow)
**Individual Effects:**
- +15% Movement Speed
- Invisibility (brief)
- +1 Armor

**Set Bonus:**
- +30% Movement Speed
- Extended Invisibility
- No fall damage

*...and 10 more unique patterns!*

---

## 🏆 Set Bonuses

### 🎯 **How Set Bonuses Work**
1. **Requirement**: Wear 4 armor pieces with **same trim pattern**
2. **Material Mixing**: Can mix materials (e.g., Sentry Gold + Sentry Diamond)
3. **Activation**: Automatic when requirement met
4. **Stacking**: Set bonus + individual effects both active

### 📊 **Set Bonus Examples**

#### ⚡ **Lightning Storm** (Bolt Set)
```yaml
Requirements: 4x Bolt pattern pieces
Effects:
  - Speed III
  - Haste II
  - Jump Boost I
Attributes:
  - Movement Speed: +50%
  - Attack Speed: +40%
```

#### 🏰 **Guardian's Fortress** (Sentry Set)
```yaml
Requirements: 4x Sentry pattern pieces
Effects:
  - Resistance III
  - Regeneration II
  - Absorption I
Attributes:
  - Armor: +8
  - Armor Toughness: +4
```

#### 🌊 **Ocean's Mastery** (Coast Set)
```yaml
Requirements: 4x Coast pattern pieces
Effects:
  - Water Breathing (permanent)
  - Conduit Power
  - Dolphins Grace II
Attributes:
  - Luck: +6
  - Movement Speed: +25% (in water)
```

### 🔄 **Material Progression**
Set bonuses scale with material quality:
- **Copper**: Basic set bonus
- **Iron**: +25% effectiveness
- **Gold**: +50% effectiveness  
- **Diamond**: +75% effectiveness
- **Netherite**: +100% effectiveness (maximum power)

---

## 📁 File Structure

```
plugins/PoweredTrims/
├── config.yml              # Main settings & messages
├── lore-format.yml         # Lore templates
└── trims/                  # Individual trim configs
    ├── bolt/
    │   ├── copper.yml      # Bolt + Copper
    │   ├── iron.yml        # Bolt + Iron
    │   ├── gold.yml        # Bolt + Gold
    │   ├── diamond.yml     # Bolt + Diamond
    │   ├── netherite.yml   # Bolt + Netherite
    │   ├── amethyst_shard.yml
    │   ├── emerald.yml
    │   ├── lapis_lazuli.yml
    │   ├── nether_quartz.yml
    │   ├── redstone.yml
    │   └── resin_brick.yml
    ├── sentry/
    │   ├── copper.yml
    │   ├── iron.yml
    │   └── ... (11 materials)
    ├── coast/
    │   └── ... (11 materials)
    └── ... (18 patterns total)
```

### 📊 **Complete Coverage**
- **18 Trim Patterns**: bolt, coast, dune, eye, flow, host, raiser, rib, sentry, shaper, silence, snout, spire, tide, vex, ward, wayfinder, wild
- **11 Trim Materials**: amethyst_shard, copper, diamond, emerald, gold, iron, lapis_lazuli, nether_quartz, netherite, redstone, resin_brick
- **198 Combinations**: Every pattern × material configured
- **198 Set Bonuses**: Every combination has its own set bonus

---

## ⚙️ Main Config

### 📄 **config.yml**
```yaml
# PoweredTrims Main Configuration

# Plugin Settings
settings:
  # Enable/disable lore display on items
  lore:
    enabled: true
    use-lore-format-file: true
  
  # Debug mode for troubleshooting
  debug: false

# Messages
messages:
  prefix: "&6[PoweredTrims] "
  reload-success: "&aConfiguration reloaded successfully!"
  no-permission: "&cYou don't have permission to use this command!"
  
  # Command messages
  stats:
    header: "&6=== PoweredTrims Statistics ==="
    loaded-trims: "&7Loaded Trims: &a{count}"
    loaded-templates: "&7Lore Templates: &a{count}"
    
  debug:
    header: "&6=== PoweredTrims Debug Info ==="
    player-trims: "&7Active Trims: &a{trims}"
    set-bonus: "&7Set Bonus: &a{status}"
```

### 🔧 **Configuration Options**

#### **Lore Settings**
- `lore.enabled` - Enable/disable lore on items
- `use-lore-format-file` - Use templates from lore-format.yml

#### **Debug Settings**
- `debug` - Enable debug logging for troubleshooting

#### **Messages**
- Customize all plugin messages
- Support for color codes (&a, &c, etc.)
- Placeholder support ({count}, {trims}, etc.)

---

## 🎨 Trim Configs

### 📄 **Individual Trim Configuration**
Each trim combination has its own config file: `trims/<pattern>/<material>.yml`

#### **Example: sentry/gold.yml**
```yaml
# Sentry + Gold Trim Configuration
enabled: true

# Custom attributes added to armor piece
attributes:
  GENERIC_ARMOR: 3.2
  GENERIC_ARMOR_TOUGHNESS: 1.2
  GENERIC_LUCK: 2.0

# Permanent potion effects
effects:
  - type: RESISTANCE
    amplifier: 0
  - type: ABSORPTION
    amplifier: 0

# Set bonus configuration
set_bonus:
  enabled: true
  name: "&6&lGuardian's Fortress"
  description: "&7Full protection mastery"
  requirements:
    pieces_needed: 4
    same_pattern: true
    same_material: false
  effects:
    - type: RESISTANCE
      amplifier: 1
    - type: REGENERATION
      amplifier: 0
  attributes:
    GENERIC_ARMOR: 2.0
    GENERIC_ARMOR_TOUGHNESS: 1.0

# Lore settings
lore:
  enabled: true
  template: "default"
```

### 🔧 **Configuration Options**

#### **Basic Settings**
- `enabled` - Enable/disable this trim combination
- `lore.enabled` - Show lore for this trim
- `lore.template` - Lore template to use

#### **Attributes**
Available attributes:
- `GENERIC_ARMOR` - Armor points
- `GENERIC_ARMOR_TOUGHNESS` - Armor toughness
- `GENERIC_ATTACK_DAMAGE` - Attack damage
- `GENERIC_ATTACK_SPEED` - Attack speed
- `GENERIC_MOVEMENT_SPEED` - Movement speed
- `GENERIC_MAX_HEALTH` - Max health
- `GENERIC_LUCK` - Luck
- `GENERIC_JUMP_STRENGTH` - Jump height
- `GENERIC_KNOCKBACK_RESISTANCE` - Knockback resistance

#### **Effects**
Available potion effects:
- `SPEED` - Movement speed boost
- `STRENGTH` - Attack damage boost
- `RESISTANCE` - Damage reduction
- `REGENERATION` - Health regeneration
- `WATER_BREATHING` - Breathe underwater
- `NIGHT_VISION` - See in darkness
- `INVISIBILITY` - Become invisible
- `JUMP_BOOST` - Jump higher
- `HASTE` - Mine/attack faster
- `ABSORPTION` - Extra hearts
- `LUCK` - Better loot
- `SLOW_FALLING` - Fall slowly
- `CONDUIT_POWER` - Underwater abilities
- `DOLPHINS_GRACE` - Swim faster

#### **Set Bonus**
- `enabled` - Enable set bonus for this trim
- `name` - Display name of set bonus
- `description` - Set bonus description
- `requirements.pieces_needed` - Number of pieces needed (usually 4)
- `requirements.same_pattern` - Must be same pattern (true)
- `requirements.same_material` - Must be same material (false for flexibility)
- `effects` - Additional effects when set bonus active
- `attributes` - Additional attributes when set bonus active

---
