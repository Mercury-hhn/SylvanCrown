<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img alt="SylvanCrown — HD-2D Action-Roguelike" src="assets/banner-light.svg" width="100%" />
</picture>

<p>
  <a href="README.md">简体中文</a> · <strong>English</strong>
</p>

<p>
  <a href="#technical-architecture--engineering-highlights"><img src="https://img.shields.io/badge/Unity_6-6000.6_%7C_URP_17.6-18181B?style=flat-square&logo=unity&logoColor=FFFFFF" alt="Unity 6 URP 17.6" /></a>
  <a href="#live-demos--gallery"><img src="https://img.shields.io/badge/Art_Style-HD--2D_Terrain_%2B_Pixel_Sprite-059669?style=flat-square" alt="HD-2D" /></a>
  <a href="#v1--v27-development-milestones"><img src="https://img.shields.io/badge/Prototype-v27_Playable_Build-2563EB?style=flat-square" alt="v27 Build" /></a>
  <a href="#core-gameplay--system-design"><img src="https://img.shields.io/badge/Design_Doc-GDD_V3.7_(23_Chapters)-18181B?style=flat-square" alt="GDD V3.7" /></a>
  <a href="NOTICE"><img src="https://img.shields.io/badge/License-All_Rights_Reserved-B45309?style=flat-square" alt="All Rights Reserved" /></a>
</p>

<p>
  <a href="#live-demos--gallery">Demos &amp; Gallery</a> ·
  <a href="#core-gameplay--system-design">Gameplay</a> ·
  <a href="#technical-architecture--engineering-highlights">Architecture</a> ·
  <a href="#v1--v27-development-milestones">Milestones</a> ·
  <a href="#demo-access--copyright">Copyright</a>
</p>

<img src="assets/00-hero-banner.webp" alt="SylvanCrown HUD-free HD-2D Spirit Pasture hero visual" width="100%" />
<sub><strong>HUD-free Hero Visual (1920×1080)</strong>: Spring Spirit Pasture showing 3D terraced low-poly terrain, hand-painted textures, cartographer tent, and volumetric pixel characters &amp; wild spirits.</sub>

</div>

> **Repository Scope**: This repository is a public **Architecture & Demo Showcase** for the original indie Action-Roguelike **SylvanCrown (精灵远征)**. Full Unity source code, raw art assets, and the 23-chapter design document (GDD V3.7) are maintained privately.

---

## Live Demos & Gallery

### Real-Time Gameplay Previews

| Combat Loop: Dodge, Combo, Stagger & Part-Break | Live Four-Season Switch & Roof Bayer Dither Cutout |
| :---: | :---: |
| <img src="assets/demo-combat-partbreak.webp" alt="Forest Boss combat and part-break animated preview" width="100%" /> | <img src="assets/demo-seasons-dither.webp" alt="Four-season dynamic climate and winter treehouse dither cutout preview" width="100%" /> |
| <sub>Evade → 3-hit combo / skills → Stagger Break window → Resonance Crown shatter with physics shards &amp; forge material drop.</sub> | <sub>Waterfall Corridor cycles Spring / Summer / Autumn / Winter lighting &amp; particles in real time, then demonstrates 4×4 Bayer Dither roof cutout at the snowy treehouse.</sub> |

### Key Environments & Boss Encounters

<p align="center">
  <img src="assets/02-four-seasons-waterfall.webp" alt="Waterfall Corridor four-season dynamic climate comparison" width="100%" />
  <br/>
  <sub><strong>Dynamic Four Seasons (Waterfall Corridor)</strong>: The same scene shifts seamlessly across Spring Clear Day, Summer Clear Day, Autumn Wind Dusk, and Winter Snow Day via global shader uniforms, weather particles, and water reflections.</sub>
</p>

| Forest Entrance · Spirit Pasture (Spring Day) | Valley Bridge · Treehouse Shrine (Winter Dither) |
| :---: | :---: |
| ![Spirit Pasture in Spring](assets/01-spirit-pasture-spring.webp) | ![Winter Shrine Bridge with Roof Dither](assets/03-winter-shrine-bridge.webp) |

<p align="center">
  <img src="assets/04-crystal-cave-capture.webp" alt="Crystal Cave exploration and wild spirit capture" width="98%" />
  <br/>
  <sub><strong>Crystal Cave &amp; Low-HP Spirit Capture</strong>: Subterranean ruins, stagger-break feedback, and real-time guidance to weaken wild spirits below 30% HP before capturing.</sub>
</p>

| Forest Boss (Canopy Behemoth): 3-Part Break | Cave Boss (Thunder Rock Guardian): Clean HUD &amp; Safe-Zone Notice |
| :---: | :---: |
| ![Forest Boss part-break](assets/05-forest-boss-partbreak.webp) | ![Cave Boss part-break with fixed achievement toast](assets/06-cave-boss-partbreak.webp) |
| <sub>Breaking the Resonance Crown adds +60% cooldown to Root Bind, stops vine spawns, and drops a forge material.</sub> | <sub>V2.0 fixes the achievement banner overlap: during Boss fights, Chronicle notifications automatically shift to the upper-right safe lane below the discovery pill with zero collision.</sub> |

---

## Core Gameplay & System Design

> Notes below distinguish **features running in the v27 build** from the **full GDD V3.7 (23-chapter) blueprint**.

### 1. Player-Centric Action Combat (`v27` Live)
- **Full Responsive Action Loop**: Dodge roll with i-frames, double jump, stamina-gated guard, three active skill slots, and a charged ultimate — keeping damage authorship and moment-to-moment skill firmly centered on the player.
- **Stagger & Game Feel**: Enemies and Bosses carry dedicated stagger gauges; heavy strikes and control effects trigger a Stagger Break vulnerability window reinforced by hitstop, squash-and-stretch, and camera trauma shake.

### 2. Multi-Boss Part-Break & Dynamic Fight Mutation (`v27` Live)

| Boss | Breakable Parts | Live Combat Mutation &amp; Exclusive Drops (from `BossPartBreakState`) |
| :--- | :--- | :--- |
| **Canopy Behemoth** (Forest `F08`) | Crown / Moss Armor / Thorn Pod | Breaking Crown adds +60% cooldown to Root Bind &amp; disables binding vines (drops Cracked Resonance Crown); Moss Armor lowers defense by 20% &amp; sweep damage by 18%; Thorn Pod reduces pod/cyclone damage by 20%. |
| **Thunder Rock Guardian** (Cave `C10`) | Thunder Core / Spire / Furnace | Breaking Thunder Core adds +45% windup &amp; -22% damage to Chain Lightning (drops High-Voltage Core); Spire cuts 5-bolt lightning damage by 22% &amp; removes Shock; Furnace strips 60% rock-form armor &amp; adds +12% incoming damage. |
| **Molten Flame Wyrm** (Volcano `V04`, `v27`) | Dual Dorsal Spines / Basalt Plate / Tail Vent | **Two-stage nested core exposure**: shattering outer carapace reveals a lockable blazing inner core; breaking inner cores boosts damage taken, extinguishes the heat aura, or shrinks tail shockwaves, dropping tiered forge materials. |

### 3. Spirit Companions, Capture & Elemental Synergy (`v27` Live + GDD V3.7)
- **Formation & Resource Rule**: **1 active follower + 2 standby** slots. Offensive spirit bonus skills run on **independent cooldowns with 0 MP cost** and never occupy player skill slots.
- **Strict Elemental Reaction Ownership**: Spirits apply ailments first; **the player's follow-up hit triggers the elemental reaction** (3-second window), crediting reaction damage uniquely to the hero without double counting.
- **Roster Scope**: GDD V3.7 locks **15 core spirits** (12 original + 3 new attack spirits: Ember Crow, Volt Bee, Siege Mole), while `v27` further introduces Ash Volcano fire/rock ecological spirits.

### 4. Roguelike Buildcraft & Accessibility (GDD V3.7 Blueprint)
- **Build Depth**: 3 base classes (Swordsman / Ranger / Mage), **60 skills** (48 class-exclusive + 12 universal), **120 skill morph branches**, 12 weapon move sets, gear affix reforging, and hero relics.
- **Challenge Rules**: One-Life and custom challenge runs are strictly unrecoverable on exit/termination (pause/alt-tab while alive remains resumable); standard runs support safe-point transactional recovery.
- **Exploration & QoL**: Toggleable minimap with unexplored pathing hints, free-orbit or middle-drag camera modes, built-in Photo Mode (`P`), Camp Town Lv1–3 expansion (NPC rescues, fishing, cooking, photo bounties), gamepad support, and large-font accessibility.

---

## Technical Architecture & Engineering Highlights

### Verified Codebase Snapshot (Clean `v27` Commit `5c91732`)

| Metric | Verified Value | Details |
| :--- | :--- | :--- |
| **Primary Engine & Pipeline** | Unity 6 (`6000.6.7f1`) · URP `17.6.0` | Windows Standalone x64 + `com.unity.ugui 2.6.0` |
| **Assembly Modularity** | **40** `.asmdef` assemblies | Strict domain separation across Combat, RewardBridge, Inventory, Save, Guidance &amp; HudStyle |
| **C# Script Footprint** | **881** `.cs` files | `752` Runtime · `61` Editor · `68` Tests |
| **Custom Shaders** | **19** `.shader` files | Volumetric pixel billboard, triplanar terrain, foliage bend/wind, water, light shafts &amp; telegraphs |
| **Automated Verification** | **641** PlayMode tests | Verified via Unity Test Runner (including multi-resolution HUD overlap regression tests) |
| **Adaptive Audio** | **7** core BGM layers (**10** total w/ Volcano) + **24** SFX | `ForestDynamicBgmController` crossfades Camp / Explore / Combat / Boss / Volcano stems |

### Modular Architecture Diagram

```mermaid
flowchart TB
    subgraph INPUT["Input & Hybrid HUD Layer"]
        INP["Keyboard/Mouse &amp; Gamepad<br/>(Free Orbit / Photo Mode P)"]
        HUD["ForestAdventureHud (IMGUI)<br/>+ ForestModernUguiHud (uGUI 2.6)"]
        CHR["ForestChronicle<br/>(Achievements / Codex / Safe-Lane Arbiter)"]
    end

    subgraph COMBAT["Core Combat & State Machines (CombatPrototype)"]
        SES["CombatSession<br/>(Fixed-Step Loop / Hitstop / Trauma)"]
        HERO["HeroActor<br/>(i-Frame Dodge / Guard Stamina / Input Buffer)"]
        PART["BossPartBreakState<br/>(Per-Part HP / 2-Stage Core / Move Mutation)"]
        CMP["CompanionSystem<br/>(1 Active + 2 Standby / 0 MP Indep. CD)"]
    end

    subgraph DATA["Data-Driven Specs & Persistence"]
        SPEC["ExpeditionSpecTables<br/>(D01-D06 Specs / Affixes / Morphs / Forge)"]
        INV["InventoryFoundation<br/>(Transactional Rewards / Dual-Track Forge)"]
        SAVE["SaveFoundation<br/>(Safe-Point Validation / Payout Dedup)"]
    end

    subgraph RENDER["URP 17.6 HD-2D Hybrid Pipeline"]
        PB["PixelBillboard.shader<br/>(Micro-Extruded 3D Shell / 8-Dir Relief Normals)"]
        VL["ForestVertexLit.shader<br/>(5x Triplanar Maps / 4x4 Bayer Dither)"]
        FL["ForestFoliageLit.shader<br/>(Spherical Normals / Wind / Dual-Actor Bend)"]
        CLM["ForestWorldClimate<br/>(_SeasonWeights / _WeatherParams / SSAO)"]
    end

    INP --> SES
    SES --> HERO
    SES --> PART
    SES --> CMP
    CMP -->|"Ailment Applied -> Event"| SES
    PART -->|"Part Shatter -> Mutate Moves &amp; Drop"| INV
    SPEC --> SES
    SPEC --> INV
    SES -->|"CombatPresentationEvent"| HUD
    SES -->|"CombatPresentationEvent"| CHR
    INV --> SAVE
    CHR --> SAVE
    CLM --> VL
    CLM --> FL
    CLM --> PB
    HERO --> PB
    HUD --> CHR
```

### 5 Engineering Challenges Solved

| Challenge | Real Engineering Solution | Key Technical Detail |
| :--- | :--- | :--- |
| **1. Giving 2D pixel sprites true 3D volume &amp; lighting** | `ForestGraybox/PixelBillboard.shader` | Extrudes a seamless micro-depth back shell (`_IsDepthShell`) inside the URP `AlphaTest` pass and reconstructs sculpted relief normals from 8-direction silhouette bevels + RGB luminance gradients; integrates Half-Lambert, cascade shadows, additional lights, occluded outlines, hit flash, and pixel-hash dissolve. |
| **2. Cutting obstructing roofs without alpha-sorting artifacts** | `ForestArtSlice/VertexLit.shader` | Evaluates camera-to-hero capsule distance for geometry above the player (`posWS.y > _HeroWorldPos.y + 1.35`) right inside the `Opaque` pass, discarding pixels via screen-space **4×4 Bayer Dither** to keep clean depth writes and shadow casting. |
| **3. Independent Boss part hitboxes &amp; live move mutation** | `BossPartBreakState.cs` | Tracks independent part HP, cracked (`<=50%`), broken, and two-stage exposed-core states (`MaxStages = 2`). Breaking a part simultaneously staggers the Boss, spawns physics shards, mutates targeted move cooldowns/damage, and grants tiered forge materials. |
| **4. Seamless four-season lighting &amp; interactive biome terrain** | `ForestWorldClimate` + `ForestFoliageLit` | Broadcasts global shader uniforms (`_SeasonWeights`, `_WeatherParams`, `_SeasonSkyTint`) to harmonize foliage, wind strength, weather particles, and water; drives dual-actor grass bending (`_HeroWorldPos` / `_CompanionWorldPos`) alongside frozen lakes, vine bridges, and storm lightning conductors. |
| **5. Decoupling a large prototype &amp; guaranteeing HUD safety** | 40 `.asmdef` + `SaveFoundation` + `ForestChronicle` | Isolates gameplay, reward settlement, persistence, and UI across 40 assemblies. Refactored achievement toast placement into pure function `ComputeNoticeRect` with PlayMode tests proving zero overlap from `1280×720` to `2560×1440`, plus automatic suppression in Photo Mode. |

---

## `v1 → v27` Development Milestones

> Every entry below maps directly to real Git commits between `2026-12-06` and `2026-12-11`.

| Milestone | Date | Summary |
| :--- | :---: | :--- |
| **`v1` – `v5`** | 2026-12-06 ~ 12-07 | Terrain lighting, dither fade, billboard shadows &amp; rain puddles; stylized water, foliage wind/SSS, ACES+Bloom; ruins, sunbeams &amp; four-season weather. |
| **`v6` – `v8`** | 2026-12-07 | Soft road shadows &amp; grass bend; URP SSAO + VolumeProfile, GPU RenderTexture minimap, instanced foliage streaming &amp; uGUI `2.6.0` adaptive HUD. |
| **`v9` – `v12`** | 2026-12-07 | Elemental synergies, skill morphs, camp upgrades, Heat/Endless Abyss, Boss resonance pillars, and volumetric 3D relief pixel characters with depth shells. |
| **`v13` – `v15`** | 2026-12-07 | Minimalist glass HUD &amp; overlap arbitration; 5 hand-painted triplanar material sets on a stylized 3D world paired with crisp HD-2D pixel characters. |
| **`v16` – `v20`** | 2026-12-07 ~ 12-08 | `35°` isometric framing; 8×+ organic world expansion (`F01–F08`, `C01–C10`); squash/slash arcs, camera trauma, lag HP bars, roof dither &amp; fast travel. |
| **`v21` – `v22`** | 2026-12-08 | Four-season buffs, smooth sun/weather transitions &amp; weather audio; sloped biome embankments replacing harsh vertical ramp walls. |
| **`v23`** | 2026-12-08 | 3D breakable Boss attachments prototype, dual-track part forge, D01–D06 specs, 36 morphs, and 12 universal tactical skills. |
| **`v24` – `v25`** | 2026-12-08 | Seasonal dynamic terrain &amp; spirit exploration puzzles; Camp Town Lv1–3 expansion, NPC rescues, fishing, cooking &amp; photo bounties. |
| **`v26`** | 2026-12-08 | 7-layer adaptive BGM &amp; 24 SFX library, gamepad &amp; large-font accessibility, cave enemy families &amp; 12 spirit signature linkages. |
| **`v27`** | 2026-12-11 | Ash Volcano biome (`V01–V04`), 9 fire/rock spirits, 3 extra volcano BGM stems (10 total), and two-stage nested Boss part-break core exposure. |

---

## Demo Access & Copyright

- **Engine Clarification**: The primary engine for all playable builds and captured footage is **Unity 6 (`6000.6.7f1`) + URP `17.6.0` (C#)**. An early standalone **Godot 4** experiment was used strictly for initial forest spatial exploration and is not part of the active build pipeline.
- **Playable Build Policy**: Because the current Windows build uses the Mono scripting backend, no public binary package is hosted here in order to protect proprietary source code and custom art assets. **For demo inquiries or technical discussions, please reach out via [@Mercury-hhn](https://github.com/Mercury-hhn).**
- **Copyright**: All original gameplay designs (GDD V3.7), system architectures, custom pixel/3D art, screenshots, and animated previews are **All Rights Reserved**. See [NOTICE](NOTICE) for full terms.

<div align="center">
  <sub>Maintained by <a href="https://github.com/Mercury-hhn">Mercury-hhn</a> · SylvanCrown Architecture &amp; Demo Showcase (V2.0)</sub>
</div>
