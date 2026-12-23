<div align="center">

# SylvanCrown

**Stylized Isometric Action-Roguelike Design Architecture (GDD V3.7) & 3D Visual Prototyping Lab**

[![Godot 4](https://img.shields.io/badge/Godot-4.7-18181B?style=flat-square&logo=godotengine&logoColor=478CBF)](https://godotengine.org/)
[![Unity](https://img.shields.io/badge/Unity-Windows_Standalone-18181B?style=flat-square&logo=unity&logoColor=FFFFFF)](https://unity.com/)
[![GDD](https://img.shields.io/badge/GDD-V3.7_(23_Chapters)-059669?style=flat-square)](#)
[![Showcase](https://img.shields.io/badge/Type-Design_&_Visual_Showcase-2563EB?style=flat-square)](#)

</div>

> **Showcase Notice**：本仓库为原创动作肉鸽项目 **SylvanCrown** 的设计体系与 3D 视觉原型展示仓库，完整工程资产与 23 章设计总纲保持私有维护。

---

## Visual Direction: Concept to 3D Engine Slice

探索 **AI 辅助美术方向定调 → 风格化 3D 台地地形与斜俯视镜头落地** 的独立开发管线。下方展示了从森林水车概念原画到 **Godot 4.7** 实时 3D 渲染场景的视觉对照验证：

| Concept Art Direction (Painterly Forest Mill) | Real-Time 3D Isometric Scene (Godot 4.7 Render) |
| :---: | :---: |
| ![Concept Art](assets/forest-mill-concept.png) | ![Godot 4 3D Render](assets/forest-overlook-3d.png) |

---

## Core Design Pillars (GDD V3.7)

SylvanCrown 是一款面向 Windows PC 平台的 **单人斜俯视动作肉鸽 + 原创精灵协同构筑** 游戏（单局 15–25 分钟，8–12 房间 + Boss 终局考验）：

```mermaid
flowchart LR
    BUILD["3-Axis Hero Build<br/>3 Classes · 60 Skills / 120 Mutations · Affix Sets"] --> COMBAT["Real-Time Isometric Combat<br/>Free-Rotate Camera + Skill Combos"]
    SPIRIT["15 Original Spirits<br/>Support Buffs + 0-MP Independent Active Skills"] -->|"Apply Elemental Status"| COMBAT
    COMBAT -->|"Hero Triggers Elemental Reaction"| BOSS["Boss & Toughness Break<br/>High-Impact Build Payoff"]
    BOSS --> META["Meta Progression & Challenge Modes<br/>One-Life / Custom Challenge Rules"]
```

### Key System Highlights

| System | Design Architecture |
| --- | --- |
| **Protagonist-First Combat** | 确立清晰的伤害归属铁律：主角承担核心输出与构筑成长（职业、技能、装备、遗物四维叠加），彻底避免召唤物抢镜与手感稀释 |
| **Spirit Synergy & 0-MP Skills** | 15 只原创精灵（12 基础 + 3 攻击型：范围清怪 / 异常施加 / 破韧），攻击型精灵拥有独立冷却且不消耗主角 MP 的主动附加战技；精灵施加异常，由主角命中触发元素反应 |
| **Deep Skill & Affix Matrix** | 3 大基础职业（剑士 / 游侠 / 法师）× 60 技能（48 专属 + 12 通用）× 120 技能变异 + 12 类武器招式 + 词条锻造与套装 BD |
| **Visual & Camera Spec** | 3D 台地地形 + 清晰剪影角色贴片，支持自由旋转斜俯视镜头与中键模式切换，重点强化战斗可读性与主视觉聚焦 |
| **Dual-Engine Prototyping** | 使用 **Godot 4.7** 进行快速 3D 森林环境/光照/空间纵深验证，结合 **Unity Windows Standalone** 推进战斗灰盒、背包、存档与手感原型迭代 |

---

## Prototyping Track

- **GDD V3.7（23 Chapters）**：已完成核心循环、伤害归属契约、精灵名册、数值词条池、实用系统（训练场 / 崩溃恢复 / 无障碍改键）与验收清单统一修订。
- **Visual & Combat Workspaces**：已完成森林台地空间纵深实验、水车地标渲染对比，以及战斗灰盒、探索、引导、背包与存档基础模块切片。

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/Mercury-hhn">Mercury</a> · Game Design & 3D Prototyping Showcase</sub>
</div>
