# Changelog

All notable features and milestones for **Aether-Anchor: Sky-Archipelago**.

## [1.0.0] - 2026-12-28 (Gold Launch)

The complete 4-Act saga launches as a standalone portable Windows x64 release.

### Campaign, Story & Calendar
- 4 complete Acts spanning 360 in-game days (90 days per Act).
- 3 daily time phases (Morning, Afternoon, Night) driving availability, ambience, and scene lighting.
- 39 calendar festivals and special days across the archipelago.
- 46 illustrated CG cutscenes woven into story arcs, bond milestones, and climaxes.
- 1,499 reachable dialogue nodes culminating in the Act IV Final Vote.
- Multiple endings driven by party bonds and player choices, plus New Game+ carryover support.

### World & Exploration
- 57 explorable locations:
  - 14 Act I locations
  - 16 Act II locations
  - 15 Act III locations
  - 8 Act IV locations
  - 4 Dawn Anchor Airship interiors
- Morning, Afternoon, and Night lighting states, festival variants, and baked-in interactive characters.
- Permanent map landmark pins, Quick Travel, and story-gated airship travel.

### Combat, Jobs & Progression
- 88 Jobs across 12 Job Trees (T1-T4) with bespoke outfits and battle poses.
- 92 Skills, 30 Passives, and 20 Unison/Combo techniques.
- 38 Runes and 12 Rune Resonances.
- 274 Equipment pieces, 8 complete Armor Sets, and 18 Enchantments.
- 24 Forge Recipes and 24 Forge Affixes, plus a dedicated top-level Sell tab in shops.
- 36 Items, 14 Pets, 10 Summons, and 8 interactive Mini-Games.
- Enemy weakness tracking, turn-count buff/debuff chips, 2-click confirm flee on normal encounters (locked on boss fights), and a toggleable scrollable Battle Log drawer (`[L]`).

### 3D First-Person Dungeons
- 28 unique 3D first-person dungeon maps with custom PBR textures.
- Hidden walls, treasure chests, interactive doors, and landmark-marked minimaps.
- Breakable boss telegraph shields and multi-phase Raid Titans, including the towering Kronos-IX shrine encounter.

### Audio & Soundtrack
- 312 total audio tracks:
  - 38 streaming OGG BGM themes
  - 5 streaming OGG ambience loops
  - 269 reactive stereo WAV sound effects
- 6-bus audio mix (Master with limiter, BGM, Ambience, SFX, UI, Voice) with independent Master, BGM, and SFX controls plus live BGM test playback.

### Technical & Quality of Life
- Built on Godot Engine 4.7.2 Forward+ at 1280x720 base resolution (`keep` aspect ratio scaling).
- Full Keyboard, Mouse, and standard Gamepad InputMap support.
- Bundled static **Crimson Text** serif typeface (SIL Open Font License 1.1).
- Atomic save writes with automatic `.bak` backup recovery stored in `%APPDATA%\Godot\app_userdata\Aether-Anchor\`.
- Merged settings persistence (audio, display, difficulty, accessibility toggles including reduced flash and reduced screen shake).
- Clean release packaging: zero debug or test buttons in release builds, and scrolling Credits accessible from the Title Menu and Ending.
