# NG-EVO Changelog

All notable changes to NG-EVO will be documented here.

## [1.4.5] — 2026-12-13

**Save Safety:** Save Safe

### Added
- **Combat Music Fix:** Fixes issues with combat music playback.
- **1st Person Vertical Aim Fix:** Fixes vertical aiming issues in first-person.
- **1st Person Equip Pitch Fix:** Corrects camera pitch issues when equipping weapons in first-person.
- **Equip Camera Behavior Fixes:** Fixes camera behavior during equipment animations.
- **Native Unequipping Staves Fix:** Fixes staff unequipping behavior.
- **(LEAF) Native Looping Equip Animations Fix:** Fixes looping equip animations.
- **Enderal Crystallised - SevEnderal 1203 1.1 2026:** Adds new crystal visuals.

### Changed
- Switched from Nemesis to Pandora for animation behavior.
- Updated Publican's Perch.
- Added lighting to various crystals.
- Updated Crash Fix Compendium.

### Road Improvements
- **Completely reworked Enderal's roads**, removing the bumpy and uneven road chunks throughout the game. A substantial overhaul that makes roads smoother, more practical, and visually appealing.

### Bug Fixes
- Fixed floating objects in Akropolis.
- Fixed the Akropolis sky.

## [1.4.0] — 2026-12-06

**Save Safety:** Save Safe

### Added
- **Skyrim Priority:** Optimizes process priority to improve game performance.
- **Phasmalist Necklace Fix:** Makes the Phasmalist Necklace droppable by removing its quest-item status.
- **Dynamic Footprints:** Adds dynamic footprints, alongside its PBR and Enderal compatibility patches.
- **Faster Objects:** Improves object-related performance.
- **Faster Shadows:** Improves shadow rendering performance.

### Changed
- **Kurmai's Armor:** Replaced with Dwemer Explorer armor.
- **Pyrean Armor:** Updated the armor model.
- **Interior Lighting:** Significantly improved interior lighting, with lanterns, candles, and torches now casting light over a much larger radius.

### Bug Fixes
- **A New Beginning — Black Screen:** Finally fixed the persistent black-screen issue during the quest.
- **The Shortcut (NQ_G_04) — Mal Dal'Loran:** Fixed Mal Dal'Loran failing to move to the player during the quest.

  ### Other Improvements
- Various additional tweaks, optimizations, and fixes under the hood.

## [1.3.5] — 2026-11-29

**Save Safety:** Save Safe

### Removed

- **[Intro Video High Quality Remake](https://www.nexusmods.com/enderalspecialedition/mods/1184):** Replaces the original low-quality intro video with a high-quality remake.

### Added

- Added a custom optional interior-brightening ESP under the Lighting tab for users who find interiors too dark.

### Bug Fixes

- Fixed the black video bug.
- Applied various minor fixes.

## [1.3.4] — 2026-11-22

**Save Safety:** Save Safe

### Added
- **Pickled PBR AIO:** Overhauls Ark and several other areas with new PBR and Complex Parallax assets.
- **Bonebound:** Adds visual variations to the Fleshless Lost Ones, introducing different skeleton types.
- **[Intro Video High Quality Remake](https://www.nexusmods.com/enderalspecialedition/mods/1184):** Replaces the original low-quality intro video with a high-quality remake.

### Changed
- **BodySlide:** Updated outfit meshes to better match the intended body shape.

## [1.3.3] — 2026-11-17

**Save Safety:** Save Safe

### Added
- **The Fourth Wall - Eye Contact:** Adds eye tracking, allowing the player and NPCs to make direct eye contact with the camera.
- **Modified Optimal Gaze NG:** Adjusts NPC gaze angles for more natural-looking eye movements, with optional player support.
- **Crash Fix Compendium:** Adds a collection of targeted engine-level fixes to address various game crashes.
- **Enderal - One Moon Only:** Removes Secunda, the second moon, from Enderal's night sky.
- **AURORA S.E.:** Replaces vanilla aurora textures with improved visuals for the northern lights.
- **B.O.O.B.I.E.S (aka Immersive Icons) - BOOKS:** Adds distinct inventory icons for books, including spell books, skill books, maps, and other special books.

### Removed
- **[Enderal SE - Paper Map Fix (xLodGen)](https://www.nexusmods.com/enderalspecialedition/mods/216):** Removed because it caused issues with the world map after generating terrain LODs with xLODGen.

## [1.3] — 2026-10-30

**Save Safety:** Not Save Safe

### Added

- Added Rally Mushroom, replacing Fancy Glowy Mushroom for more consistent lighting and textures.
- Added Save & Load Accelerator for SKSE Cosaves (S.L.A.C.K.) to improve save and load handling.
- Re-added Cached Recursive Directory Walk SE for improved file-system operations.

### Visual Improvements

- Reworked the Relight configuration to add lighting to Blackreach's giant mushrooms.
- Improved interior lighting by slightly increasing brightness.
- Improved landscape texture blending for more natural and seamless transitions between landscape textures.
- Updated Vanaheimr Landscape.
- Replaced Better Dynamic Snow with a more modern setup using Simplicity of Snow, Sulfur, Ash and Moss solutions.
- Updated Vanaheimr to take advantage of the new snow and landscape setup.
- Changed Daddy Ugly's outfit.

### Performance Improvements

- Improved distant terrain and object visuals for a more cohesive world. Regenerated LODs to further improve distant terrain and object visuals.
- Integrated S.L.A.C.K. to improve save and load handling for SKSE cosaves.

### Gameplay Balance Tweaks

- Made gameplay balance adjustments to improve overall balance.

### Removed

- Removed Fancy Glowy Mushroom in favor of Rally Mushroom for more consistent lighting and textures.
- Removed Apocalypse because it was introducing numerous spell books into levelled lists.
- Removed CBBE Feet And Hands Textures SSE to correct neck seams.
- Removed Better Dynamic Snow in favor of the Simplicity of Snow, Sulfur, Ash and Moss setup.

### Bug Fixes

- Fixed multiple issues that were causing errors during LOD generation.

---

## [1.2.2] — 2026-10-19

**Save Safety:** Save Safe

### Added

- Restored the custom Improved Alternate Conversation Camera preset that was accidentally removed in the previous update.

---

## [1.2.1] — 2026-10-18

**Save Safety:** Save Safe

### Hotfix

- Fixed the armor assignment for Signet Leader Jorek Bartarr and Natara Dal'Veram. Both NPCs now wear their intended armor.

---

## [1.2] — 2026-10-18

**Save Safety:** Probably Save Safe

### Added

- Added Reticle Arcs.
- Added Breathe Arcs.
- Added Highlight Quest Marker.
- Added Vel UI RaceMenu DIP Patch.
- Reintroduced Medieval Candlehorns and Sconces.
- Added an updated Havok Solver Crash Fix.

### Changed

- Updated the Relight configuration.
- Reworked Holy Order armor distribution for better consistency, replacing Holy Order Armor and Silver Armor with Peacekeeper Armor.
- Changed the armor worn by guards in Ark and Riverville.
- Changed Calia's battle armor.
- Changed the Apothecarius robes.

### Removed

- Removed Upper-Class Furniture Upgrade by Sothasimp.
- Removed Common Table Replacer and Vanilla Table Replacer for better visual consistency.

### Bug Fixes

- Fixed the issue causing the player to fall from the Ark Myrad Tower.
- Fixed the issue where Sirius would get stuck sitting down during the A New Life quest.

---

## [1.0.4] — 2026-10-10

**Save Safety:** Not Save Safe

### Added

- Added Portal Strict Lights Patcher Framework (SKSE).
- Added Shadow Scene Node Crash Fix.
- Added Publican's Perch - BOS Bar and Counter Replacer, including an Enderal compatibility patch created for NG-EVO and published on Nexus Mods for public use.
- Added PBR textures for Publican's Perch - BOS Bar and Counter Replacer.
- Added Samples of Stools - A Barstool Replacer, including an Enderal compatibility patch created for NG-EVO and published on Nexus Mods for public use.
- Added Havok Solver Crash Fix.
- Added Variadic Collision Dynamics.

### Updated

- Updated Show Player in Inventory.
- Updated Vel'dun UI Enderal.
- Updated Address Library.
- Updated LeanMesh Series - Faultier's PBR Skyrim AIO - Optimized Meshes.
- Replaced Enderal NPCs Overhaul with Modern NPC Overhaul.

### Changed

- Changed Jespar's clothing to better suit his character.
- Removed Calia's high heels during combat.
- Removed Lishari's high heels.
- Removed Cached Recursive Directory Walk.

---

## [1.0.3] — 2026-10-04

**Save Safety:** Save Safe

### Fixed

- Fixed a missing texture for the Nehrimese Guard armor.
- Fixed an issue where Tealor Arantheal was not wearing his intended armor.
- Fixed missing pants on Calia Sakaresh.

---

## [1.0.2] — 2026-10-03

**Save Safety:** Save Safe

### Changed

- Reduced breast and butt size on NPCs for a more balanced appearance.
- Slightly increased interior brightness across the game.
- Added new PBR upper class furniture from Sothasimp's latest furniture mod.

### Removed

- Removed Medieval Candlehorns and Sconces due to an issue causing unusual flame flickering.

### Fixed

- Added Candle Lag Fix to address candle lighting performance and responsiveness issues.

---

## [1.0.1] — 2026-09-29

### Fixed

- Fixed an issue where certain textures were missing or incorrectly displayed.
- Corrected the affected texture configuration and assets.

---

## [1.0.0] — Initial Release

**Release Status:** Public Release

### Added

- Initial public release of **NG-EVO — Next Generation Enderal Visual Overhaul**
- Complete visual overhaul for Enderal: Forgotten Stories Special Edition
- PBR-focused texture and material improvements
- Community Shaders-based visual enhancements
- Improved lighting and weather
- Enhanced landscapes, mountains, vegetation, and environmental details
- Improved distant terrain and object rendering
- Custom compatibility patches and fixes
- Generated LODs and visual optimization
- Parallax and complex-material support where appropriate
- Enderal-specific visual fixes and adjustments
- Curated visual consistency across the modlist

### Testing

- Completed beta testing with real-world installations and gameplay sessions.

### Distribution

- Initial public distribution through Wabbajack.

### Post-Release Fixes

- Fixed an issue where the game could fail to launch because the required Game Output folder was missing.
- Updated the Wabbajack configuration to ensure Game Output is included correctly during installation.
