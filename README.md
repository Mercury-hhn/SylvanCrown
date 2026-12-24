# SylvanCrown · 精灵远征

**原创 HD-2D 单机动作肉鸽游戏。** 在四季变化的森林、洞穴与火山中探索，与精灵协同，并通过击破 Boss 部位改变战局。

简体中文 · [English](README_EN.md)

![Unity 6](https://img.shields.io/badge/Unity_6-URP_17.6-18181B?style=flat-square&logo=unity)
![Prototype](https://img.shields.io/badge/Prototype-v27-2563EB?style=flat-square)
![HD-2D](https://img.shields.io/badge/Art-HD--2D-059669?style=flat-square)
[![Copyright](https://img.shields.io/badge/Copyright-All_Rights_Reserved-B45309?style=flat-square)](NOTICE)

> **公开演示与架构展示仓库。** 这里提供实际游戏录像、截图及技术解读；完整 Unity 源码、美术源文件和试玩包暂未公开。

[实机演示](#实机演示) · [核心玩法](#核心玩法) · [工程设计](#工程设计) · [体验与版权](#体验与版权)

## 实机演示

[![Boss 战实机：闪避、连招、破韧与部位破坏](assets/demo-combat-partbreak.webp)](assets/demo-combat-partbreak.webp)

**战斗循环**：走位闪避 → 连招与技能 → 破韧失衡 → 共鸣晶冠击破，掉落锻造素材并削弱 Boss 对应招式。点击可查看原始动图。

<details>
<summary>四季光照、天气与屋顶遮挡演示（动态）</summary>

![四季变化与屋顶 Dither 穿透](assets/demo-seasons-dither.webp)

</details>

<details>
<summary>探索场景与 Boss 战截图</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <img src="assets/banner-light.svg" alt="SylvanCrown 品牌横幅" />
</picture>

![林缘牧场主视觉](assets/00-hero-banner.webp)
![精灵牧场](assets/01-spirit-pasture-spring.webp)
![瀑布回廊四季](assets/02-four-seasons-waterfall.webp)
![冬雪木桥与树屋](assets/03-winter-shrine-bridge.webp)
![水晶洞穴捕捉精灵](assets/04-crystal-cave-capture.webp)
![森冠巨兽](assets/05-forest-boss-partbreak.webp)
![雷岩守卫](assets/06-cave-boss-partbreak.webp)

</details>

## 核心玩法

当前 v27 原型展示：

- **动作战斗**：闪避无敌帧、格挡耐力、连招、独立韧性条与破韧输出窗口。
- **Boss 部位破坏**：森林、洞穴与火山 Boss 的部位拥有单独血量，击破改变特定招式并产出专属材料；火山 Boss 支持两阶段露核。
- **精灵协同**：1 只随行、2 只待命，精灵施加状态、主角后续命中触发元素反应。
- **动态环境**：四季天气、可交互地形、像素角色和 3D 场景的混合表现。

设计文档 GDD V3.7 还规划了三职业、60 个技能、120 种技能变异等；这些为规划体量，不等同于所有内容已在公开演示中可玩。

## 工程设计

```mermaid
flowchart LR
    A["输入与 HUD"] --> B["战斗状态机"]
    B --> C["部位破坏 / 精灵"]
    B --> D["战斗表现"]
    C --> E["奖励与背包"]
    E --> F["存档 / 结算"]
    G["四季与天气"] --> H["URP 混合渲染"]
    H --> D
```

- **Unity 6 + URP 17.6**：C#、uGUI、三平面地形、立体像素 Billboard 与屏幕空间 Bayer Dither。
- **模块化**：战斗、奖励、背包、存档、指引和 HUD 分域，减少系统间耦合。
- **验证记录**：私有 v27 提交 `5c91732` 的工程快照记载 40 个程序集、881 个 C# 文件、19 个 Shader 与 641 条 PlayMode 用例。这些是开发记录，无法仅凭公开展示仓复现。

## 体验与版权

当前仓库仅用于技术展示和交流，暂不提供 Windows 二进制试玩包或 Unity 工程源码。可通过 [@Mercury-hhn](https://github.com/Mercury-hhn) 联系开发者。

原始玩法设计、技术架构、美术及演示素材保留所有权利，详见 [NOTICE](NOTICE)。

[原版完整 README：Boss 细节、渲染架构、工程难点与 v1–v27 里程碑](https://github.com/Mercury-hhn/SylvanCrown/blob/3fa950b2185a2520b05ca451a06c9a4585dfea50/README.md)
