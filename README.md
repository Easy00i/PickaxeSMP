# ⚡ PickaxeSMP

> **Pickaxe Only SMP** — A custom Minecraft Paper plugin featuring a legendary pickaxe with 5 upgradeable levels + a craftable God Pickaxe, each with unique powerful abilities.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Paper 1.21.1](https://img.shields.io/badge/Paper-1.21.1-blue)](https://papermc.io)
[![Java 21](https://img.shields.io/badge/Java-21-orange)](https://adoptium.net)

---

## 📦 Features

### 🪓 Pickaxe Levels 1–5

| Level | Hearts | Mining   | Abilities                        |
|-------|--------|----------|----------------------------------|
| 1     | 10     | Normal   | —                                |
| 2     | 13     | 5×5      | —                                |
| 3     | 15     | 10×10    | **Shift+R Click** → Throw Pickaxe  |
| 4     | 15     | 10×10    | **Shift+R** → Throw · **Shift+F** → Sky Drop |
| 5     | 20     | 10×10    | **Shift+R** → Throw · **Shift+F** → Earthquake Blast |

Level 5 also grants permanent **Strength III · Resistance III · Fire Resistance III** while held.

---

### ⚡ God Pickaxe (Craftable)

| Stat | Value |
|------|-------|
| Hearts | 50 |
| Mining | 50×50 |
| Melee Damage | 10 hearts |
| Every Hit | Lightning strike (4 hearts extra) |
| Passive | ALL God potion effects (Strength 10, Resistance 10, etc.) |

**Abilities:**
- **Shift+Left Click** → Pickaxe Rain (15 block radius, 14 piaxes fall, each 3 hearts)
- **Shift+F** → Ring of Doom (aim-based ring 13 blocks up, 25 piaxes fall over 10s, target can't heal)
- **Shift+Right Click** → Lightning Storm (left → right sweep, 20 strikes, 20 hearts total, 4s duration)

**Recipe (Crafting Table):**
```
Netherite Ingot | Dragon Egg    | Netherite Ingot
Diamond Block   | Level 5 Pickaxe | Diamond Block
Diamond Block   | Mace          | Diamond Block
```

---

## ⬆️ Leveling Up

- Every player receives a **Level 1 Pickaxe** on first join.
- Kill players **while holding your pickaxe** to earn kills.
- Default kills needed (configurable):

| Level | Kills Needed |
|-------|-------------|
| → 2   | 5           |
| → 3   | 15          |
| → 4   | 30          |
| → 5   | 50          |

---

## 🛠️ Commands

| Command | Description | Permission |
|---------|-------------|------------|
| `/pickaxe give <player> <1-5\|god>` | Give a pickaxe to a player | `pickaxesmp.admin` (op) |

Tab completion is supported for all arguments.

---

## ⚙️ Configuration (`config.yml`)

```yaml
kills-per-level:
  2: 5
  3: 15
  4: 30
  5: 50

natural-death-drop: false   # false = pickaxe does NOT drop on natural death

cmd:                         # Custom Model Data per level (resource pack)
  level-1: 5001
  level-2: 5002
  ...
  god: 5006

cooldowns:                   # seconds
  level3-throw: 5
  level4-drop: 30
  level5-blast: 60
  god-rain: 20
  god-ring: 30
  god-storm: 30

damage:                      # all values in HP (2 = 1 heart)
  level-1: 6.0
  ...
  god-lightning: 8.0

god-recipe:
  enabled: true
  shape:
    - "NEN"
    - "DPD"
    - "DMD"
```

---

## 📥 Installation

1. Download the latest `.jar` from [Releases](../../releases).
2. Drop into your server's `/plugins/` folder.
3. Restart the server.
4. Edit `plugins/PickaxeSMP/config.yml` to your liking.
5. Reload with `/reload confirm` or restart again.

---

## 🔨 Building from Source

```bash
git clone https://github.com/EasyOOi/PickaxeOnlySMP.git
cd PickaxeOnlySMP
mvn clean package
```

The compiled jar will be in `target/PickaxeSMP-1.0.0.jar`.

**Requirements:** Java 21, Maven 3.8+

---

## 📋 Requirements

- Paper 1.21.1 (API version 1.21)
- Java 21+
- No other dependencies

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).  
© 2025 NotEasyOk
