![Aether-Anchor Hero Banner](docs/media/banner_hero.jpg)

# Aether-Anchor: Sky-Archipelago

**A complete 4-Act sky-fantasy JRPG built with Godot 4.7.2.**  
Chart 360 days across floating realms, command *The Dawn-Anchor* airship, delve into 28 custom PBR 3D dungeons, master 88 Jobs across 12 Trees, and shape the archipelago's fate through bonds and the Act IV Final Vote.

**[Download v1.0.1 for Windows x64](https://github.com/hony-1234/aether-anchor/releases/latest)** | **Platform:** Windows 10/11 (64-bit) | **Engine:** Godot 4.7.2 (Forward+) | **Release:** `2026-12-28`

---

## Screenshots

| Title Screen | Sky-Bastion Town Hub |
| :---: | :---: |
| ![Title Screen](docs/media/01_title_screen.jpg) | ![Town Hub](docs/media/02_town_hub.jpg) |
| **Dawn-Anchor Airship Deck** | **3D First-Person Dungeon** |
| ![Airship Deck](docs/media/03_airship_deck.jpg) | ![3D Dungeon](docs/media/04_dungeon_3d.jpg) |
| **First-Person Titan Battle** | **Job & Skill Tree** |
| ![Battle Combat](docs/media/05_battle_combat.jpg) | ![Jobs Tree](docs/media/06_jobs_tree.jpg) |
| **Expedition Satchel** | **Chronicle & Calendar** |
| ![Backpack Satchel](docs/media/07_backpack_satchel.jpg) | ![Calendar Chronicle](docs/media/08_calendar_chronicle.jpg) |

---

## Key Features

- **Campaign:** 4 Complete Acts, 360 in-game days (90 days/Act), 3 daily time phases (Morning / Afternoon / Night), 39 calendar festivals and special days, 46 illustrated CG cutscenes, 1,499 reachable dialogue nodes, New Game+, and multiple endings based on bonds and the Act IV Final Vote.
- **World:** 57 explorable locations (14 Act I, 16 Act II, 15 Act III, 8 Act IV, 4 *Dawn-Anchor* Airship interiors) with Morning/Afternoon/Night states, festival variants, and baked-in interactive characters.
- **Combat & Progression:** 88 Jobs across 12 Job Trees (T1-T4) with bespoke outfits and battle poses, 92 Skills, 30 Passives, 20 Unison/Combo techniques, 38 Runes + 12 Rune Resonances, 274 Equipment pieces, 8 Complete Armor Sets, 18 Enchantments, 24 Forge Recipes + 24 Forge Affixes, 36 Items, 14 Pets, 10 Summons, and 8 Interactive Mini-Games.
- **Dungeons:** 28 unique 3D first-person dungeon maps with custom PBR textures, hidden walls, breakable boss telegraph shields, and multi-phase Raid Titans.
- **Audio:** 312 tracks (38 streaming OGG BGM themes + 5 OGG Ambiences + 269 reactive stereo WAV SFX) routed through a 6-bus mix with a Master limiter.
- **Polish & Reliability:** Godot 4.7.2 Forward+ (1280x720), Keyboard + Mouse + Gamepad support, bundled Crimson Text (SIL OFL 1.1) typography, atomic `.bak`-recovered saves (`%APPDATA%\Godot\app_userdata\Aether-Anchor\`), and zero debug/test buttons in release builds.

---

## Controls

| Action | Keyboard / Mouse | Gamepad |
| :--- | :--- | :--- |
| **Confirm / Interact** | `Click`, `Enter`, `Space`, `E` | `A` / Bottom Face |
| **Cancel / Menu** | `Esc` | `B` / Right Face |
| **3D Dungeon Move / Turn** | `W`/`S`/`Up`/`Down` (Move), `A`/`D`/`Left`/`Right` (Turn) | D-Pad / Left Stick |
| **Backpack (Satchel)** | `I` or `B` | `LB` (Button 4) |
| **Party & Jobs** | `P` | `Y` (Button 3) |
| **Journal / Chronicle** | `J` | `X` (Button 2) |
| **World Map / Quick Travel** | `M` (Map), `T` (Travel) | `Select` / `Start` |
| **Toggle Fullscreen** | `F11` | : |
| **Battle Hotkeys** | `1`-`4` Cmd/Skills, `5` Unison, `T` Stance, `B` Relay, `R` Row, `Q` Repeat, `I` Inspect, `V` Speed | D-Pad + `A`/`B` |

---

## Installation (Windows x64)

1. Download **`AetherAnchor_v1.0.1_Windows_x64.zip`** from the [Latest Release](https://github.com/hony-1234/aether-anchor/releases/latest).
2. Extract the entire archive to any folder. Keep **`AetherAnchor.exe`** and **`AetherAnchor.pck`** together in the same folder.
3. Launch **`AetherAnchor.exe`**.
   - *Windows SmartScreen note:* Because this is an unsigned indie release, Windows may show a SmartScreen warning. Click **More info** -> **Run anyway**.

### Verify SHA-256 Checksum (PowerShell)
```powershell
Get-FileHash .\AetherAnchor_v1.0.1_Windows_x64.zip -Algorithm SHA256
```
Expected hash (`SHA256SUMS.txt` on the release page):
```text
ad27cc50d09d2d18328cf69d2a1e5ad24e62d5ee0d7cd83d4210a9767ee5cb3c
```

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **GPU:** Vulkan 1.2 compatible graphics card (Forward+ renderer)
- **RAM:** 4 GB minimum (8 GB recommended)
- **Storage:** ~750 MB free disk space
- **Display:** 1280x720 or higher
- **Saves:** `%APPDATA%\Godot\app_userdata\Aether-Anchor\` (automatic `.bak` recovery, compatible with `v1.0.0`)

---

## Credits & Licenses

- **Game:** Aether-Anchor: Sky-Archipelago v1.0.1
- **Engine:** [Godot Engine 4.7.2](https://godotengine.org/) (MIT License)
- **Typography:** Crimson Text (SIL Open Font License 1.1; see bundled `OFL.txt`)
- All third-party notices and full license texts are included inside the release archive (`CREDITS_LICENSES.txt`, `OFL.txt`).
