# SylvanCrown

**An original single-player HD-2D action roguelike.** Explore forests, caves and volcanic biomes, fight alongside spirits, and break boss parts to change the encounter.

[简体中文](README.md) · English

![Unity 6](https://img.shields.io/badge/Unity_6-URP_17.6-18181B?style=flat-square&logo=unity)
![Prototype](https://img.shields.io/badge/Prototype-v27-2563EB?style=flat-square)
![HD-2D](https://img.shields.io/badge/Art-HD--2D-059669?style=flat-square)
[![Copyright](https://img.shields.io/badge/Copyright-All_Rights_Reserved-B45309?style=flat-square)](NOTICE)

> **Public architecture and demo showcase.** This repository contains gameplay captures and technical documentation. The full Unity source, raw art, and downloadable playable build are not public.

[Gameplay demo](#gameplay-demo) · [Core mechanics](#core-mechanics) · [Engineering design](#engineering-design) · [Access and copyright](#access-and-copyright)

## Gameplay demo

[![Boss encounter: dodge, combo, stagger and part breaking](assets/demo-combat-partbreak.webp)](assets/demo-combat-partbreak.webp)

Evade attacks, chain skills, break the stagger gauge, and shatter the Resonance Crown to drop forge material and weaken related boss attacks. Click to open the original animation.

<details>
<summary>Live seasons, weather and roof cutout animation</summary>

![Seasonal lighting and Bayer Dither roof cutout](assets/demo-seasons-dither.webp)

</details>

<details>
<summary>Environments and boss encounter gallery</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <img src="assets/banner-light.svg" alt="SylvanCrown brand banner" />
</picture>

![Spirit Pasture hero visual](assets/00-hero-banner.webp)
![Spirit Pasture](assets/01-spirit-pasture-spring.webp)
![Four-season waterfall](assets/02-four-seasons-waterfall.webp)
![Winter bridge and treehouse](assets/03-winter-shrine-bridge.webp)
![Crystal cave spirit capture](assets/04-crystal-cave-capture.webp)
![Canopy Behemoth](assets/05-forest-boss-partbreak.webp)
![Thunder Rock Guardian](assets/06-cave-boss-partbreak.webp)

</details>

## Core mechanics

Features demonstrated in the v27 prototype:

- **Action combat:** dodge i-frames, stamina guard, combos, stagger gauges and vulnerability windows.
- **Boss part breaking:** separate HP, attack changes, and drops for boss parts; the volcanic boss adds two-stage core exposure.
- **Spirit synergy:** one active follower and two standby slots; spirits apply ailments before the player's follow-up triggers an elemental reaction.
- **Dynamic environments:** four-season weather, interactive terrain, pixel characters integrated with 3D environments.

The GDD V3.7 blueprint also describes three classes, 60 skills and 120 skill-morph branches. These are design targets, not claims that every planned feature is available in the public demo.

## Engineering design

```mermaid
flowchart LR
    A["Input and HUD"] --> B["Combat state machine"]
    B --> C["Part breaks / spirits"]
    B --> D["Combat presentation"]
    C --> E["Rewards and inventory"]
    E --> F["Save and settlement"]
    G["Season and weather"] --> H["URP hybrid rendering"]
    H --> D
```

- **Unity 6 and URP 17.6:** C#, uGUI, triplanar terrain, volumetric pixel billboards and screen-space Bayer Dither.
- **Modularity:** separate combat, rewards, inventory, persistence, guidance and HUD domains.
- **Development snapshot:** the private v27 commit `5c91732` records 40 assemblies, 881 C# files, 19 shaders and 641 PlayMode test cases. These figures cannot be reproduced from the public showcase alone.

## Access and copyright

This is a technical showcase; no public Windows binary or Unity project is available. Contact the developer via [@Mercury-hhn](https://github.com/Mercury-hhn) for discussion.

Original designs, architecture, art and demo captures are all rights reserved. See [NOTICE](NOTICE).

[Archived full README: detailed combat systems, rendering architecture, engineering challenges and v1–v27 milestones](https://github.com/Mercury-hhn/SylvanCrown/blob/3fa950b2185a2520b05ca451a06c9a4585dfea50/README_EN.md)
