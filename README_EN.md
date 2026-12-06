# 🎮 CS2 Practice Configuration

[![CS2](https://img.shields.io/badge/CS2-Counter%20Strike%202-orange)](https://www.counter-strike.net/)
[![Version](https://img.shields.io/badge/version-2.0.3-blue)](CHANGELOG.md)
[![Author](https://img.shields.io/badge/author-Bad0RANG3-9cf)](https://space.bilibili.com/482966540)

A ready-to-use **CS2 offline practice & utility training configuration pack**: one-command practice server setup, grenade trajectory & preview, spawn teleportation across 15 maps, 20-knife cycling, and bundled in-game Map Guides (Annotations) for 7 competitive maps.

🌐 **中文版**: [README.md](README.md) ・ 📜 **Changelog**: [CHANGELOG.md](CHANGELOG.md)

---

## 📦 Quick Start

### 1. Install

1. In Steam, right-click **Counter-Strike 2** → **Manage** → **Browse local files**
2. Open `game\csgo\`:
   - Copy **everything** from this repo's `game\csgo\cfg\` (including `spawn/`) into `game\csgo\cfg\`
   - *(Optional)* Copy `game\csgo\annotations\` into `game\csgo\` for the 7 bundled map guides

### 2. Use

1. Launch CS2 and start a lobby via **Play → Practice** (check **"Load Map Guides"** on the left if you want to use annotations)
2. Open the console (`~`) and run:
   ```cfg
   exec PT
   ```
3. Run the feature commands you need to bind their keys, or type `showmenu` anytime to view the menu
4. Type `default` when finished to restore competitive settings

> 💡 **Tip**: bind `exec PT` to any key for one-press loading, e.g. `bind F10 "exec PT"`.

---

## ✨ Features

| Feature | Description | Entry |
| --- | --- | --- |
| 🔫 Infinite ammo | Unlimited reserve ammo (`sv_infinite_ammo 2`; set `1` for no-reload) | Auto on `PT` load |
| 🧨 Unlimited grenades & trails | Carry up to 5 grenades, preview window & 8s trail | Auto on `PT` load |
| 🎯 Bullet impacts | Server hitbox impact display (`sv_showimpacts 1`) | Auto on `PT` load |
| ⏱ Infinite round & fast respawn | 60-min rounds, win conditions off, 1s respawn, auto-heal | Auto on `PT` load |
| 🪢 Rethrow / Clear nades | Rethrow last grenade / clear all active grenades | `AG` / `QC` |
| 🦅 Noclip | Toggle noclip to fly around the map | `CQ` |
| 👁 FOV zoom | Toggle zoomed FOV for precise lineup checks | `FOV` |
| 🔪 20-knife cycling | Cycle through 20 knife models with one key | `HD` or `dao` |
| 🤖 Bot control | Kick / add / place at crosshair / crouch / mimic | `BOT` |
| 🛡 Full armor | One-key armor refill | `BJ` |
| 🏁 Spawn teleports | CT/T spawn points for 15 maps | `spawn` |
| 🗺 Map guides | Bundled utility annotations for 7 maps | In-game UI "Load Map Guides" |
| 🔄 Competitive reset | Restore official competitive server settings | `default` |

---

## ⌨️ Key Bindings & Console Commands

> ⚠️ **Bind-on-demand design**: running `exec PT` never overwrites your existing keybinds. Keys are only bound after you run the corresponding command.

| Command | Bound Key(s) | Function |
| --- | --- | --- |
| `BJ` | `F1` | Refill armor |
| `HD` | `F2` | Cycle through 20 knife models (or run `dao` directly) |
| `BOT` | `F5` / `F6` / `F7` / `F8` / `F9` | Kick all / add random / place at crosshair / toggle crouch / toggle mimic |
| `FOV` | `V` | Toggle FOV zoom |
| `CQ` | `C` | Toggle noclip |
| `AG` | `,` | Rethrow last grenade |
| `QC` | `.` | Clear all grenades and effects |

**Utility commands:**

| Command | Description |
| --- | --- |
| `spawn` | Enable spawn teleport system and print the map list |
| `showmenu` | Print the feature menu in console |
| `unbindbindings` | Clear all keybinds created by this config |
| `default` | Restore official competitive settings and restart the match |

---

## 🏁 Spawn Teleport System

Three steps in console:

```text
spawn       # 1. Enable the spawn system
dust2       # 2. Load the map's spawn points
CT1 / T3    # 3. Teleport to a spawn (CT1~CT15 / T1~T15)
```

**15 built-in maps:**

| Map | Map | Map |
| --- | --- | --- |
| `dust2` | `anubis` | `italy` |
| `inferno` | `overpass` | `pool_day` |
| `mirage` | `train` | `shoots` |
| `ancient` | `cache` | `baggage` |
| `nuke` | `office` | `vertigo` |

> Available spawn counts are printed when a map is loaded; entering an out-of-range index prints a notice instead of an error.

---

## 🗺️ Map Guides (Annotations)

Bundled local annotation data for 7 maps: **Dust II, Inferno, Mirage, Nuke, Ancient, Anubis, Overpass** under `game/csgo/annotations/local/<map>/` (see [annotations/README.md](annotations/README.md)).

- **How to use**: start a lobby via **Play → Practice** with **"Load Map Guides"** enabled, then select the local guide from the in-game Map Guides menu (or subscribe via Steam Workshop).
- **Full access**: `PT.cfg` sets `sv_allow_annotations_access_level 2`, `sv_annotation_limits_max_rounds_per_half -1`, and `annotation_auto_load 1`.
- **Note**: newer CS2 builds no longer support loading local files via the `annotation_load` console command, so `guide` / `guides_menu.cfg` was removed in v2.0.3 in favor of the built-in UI menu.

---

## 🛠️ Customization

- **Change binds**: edit the `bind` lines in `game/csgo/cfg/PT.cfg` (avoid nesting double quotes inside `alias "..." "..."`; use helper `_xxx` aliases for multi-word commands).
- **Custom knives**: edit `game/csgo/cfg/knife.cfg` (includes the full 20-knife ID table at the top).
- **Practice cvars**: all server cvars live in `PT.cfg` with inline comments.
- **Add map spawns**: copy any file in `spawn/`, update coordinates using `getpos_exact`, and register it in `spawn/spawn.cfg`.
- **Add map guides**: place your file at `game/csgo/annotations/local/<map>/<map>.txt` and select it in the in-game Map Guides menu.

---

## ❓ FAQ

**Q: Some features don't work after loading?**
Make sure you are in an offline practice lobby or local server. Noclip, knife spawning, and teleporting require `sv_cheats 1` (enabled automatically by `PT.cfg`).

**Q: Pressing `F1`–`F9`, `V`, `C`, `,`, or `.` does nothing?**
Keys are bound on demand — run the corresponding command (`BOT`, `HD`, `CQ`, `QC`, etc.) first.

**Q: A bind conflicts with my own keys?**
Type `unbindbindings` to clear all binds from this config, then customize `PT.cfg`.

**Q: Map guides only show 30 nodes or don't appear?**
Competitive/Retakes modes enforce a hard 30-node / 5-round limit. Use **Play → Practice** with **"Load Map Guides"** checked and load the guide from the in-game UI menu.

---

## 📁 Project Structure

```text
CS2PraticeCFG/
├── README.md                     # Chinese documentation
├── README_EN.md                  # English documentation
├── CHANGELOG.md                  # Changelog
├── annotations/README.md         # Map guides notes & Workshop links
└── game/csgo/
    ├── cfg/                      # Copy to game\csgo\cfg\
    │   ├── PT.cfg                # Main entry (aliases + practice cvars)
    │   ├── knife.cfg             # Knife cycling module (auto-loaded)
    │   ├── Default.cfg           # Competitive reset (default command)
    │   ├── showmenu.cfg          # Feature menu display
    │   ├── QC.cfg                # Clear grenades (binds [.])
    │   └── spawn/                # Spawn teleport system
    │       ├── spawn.cfg         # Map aliases & name table
    │       ├── init_spawns.cfg   # Placeholder init (auto-loaded)
    │       └── <map>.cfg         # Spawn coordinates for 15 maps
    └── annotations/              # Copy to game\csgo\
        ├── rgb.txt               # Annotation color definitions
        └── local/<map>/          # Local annotation files for 7 maps (KV3)
```

---

## 🔗 Links

- 👤 [Bad0RANG3 on Bilibili](https://space.bilibili.com/482966540)
- 🐙 [GitHub](https://github.com/Bad0RANG3)
- ⚙️ [More settings (Settings.gg)](https://settings.gg/Bad0RANG3)

If you find this useful, give it a ⭐!
