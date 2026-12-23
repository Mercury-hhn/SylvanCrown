<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img alt="SylvanCrown · 精灵远征" src="assets/banner-light.svg" width="100%" />
</picture>

<p>
  <strong>简体中文</strong> · <a href="README_EN.md">English</a>
</p>

<p>
  <a href="#技术架构与工程亮点"><img src="https://img.shields.io/badge/Unity_6-6000.6_%7C_URP_17.6-18181B?style=flat-square&logo=unity&logoColor=FFFFFF" alt="Unity 6 URP 17.6" /></a>
  <a href="#实机演示与画廊"><img src="https://img.shields.io/badge/Art_Style-HD--2D_Terrain_%2B_Pixel_Sprite-059669?style=flat-square" alt="HD-2D" /></a>
  <a href="#v1--v27-关键迭代里程碑"><img src="https://img.shields.io/badge/Prototype-v27_Playable_Build-2563EB?style=flat-square" alt="v27 Build" /></a>
  <a href="#核心玩法与系统设计"><img src="https://img.shields.io/badge/Design_Doc-GDD_V3.7_(23_Chapters)-18181B?style=flat-square" alt="GDD V3.7" /></a>
  <a href="NOTICE"><img src="https://img.shields.io/badge/License-All_Rights_Reserved-B45309?style=flat-square" alt="All Rights Reserved" /></a>
</p>

<p>
  <a href="#实机演示与画廊">实机演示</a> ·
  <a href="#核心玩法与系统设计">核心玩法</a> ·
  <a href="#技术架构与工程亮点">技术架构</a> ·
  <a href="#v1--v27-关键迭代里程碑">迭代里程碑</a> ·
  <a href="#体验说明与版权声明">版权声明</a>
</p>

<img src="assets/00-hero-banner.webp" alt="SylvanCrown HD-2D 林缘精灵牧场无 HUD 实机主视觉" width="100%" />
<sub><strong>无 HUD 实机主视觉（1920×1080）</strong>：春季晴昼下的林缘牧场，3D 低多边形台地地形、手绘贴图、制图师帐篷与立体像素角色/野生精灵同框。</sub>

</div>

> **仓库定位**：本仓库为原创单机动作肉鸽游戏 **SylvanCrown（精灵远征）** 的公开 **Architecture & Demo Showcase**。完整 Unity 工程源码、美术源文件与 23 章设计文档（GDD V3.7）均在私有仓库维护，本仓仅公开架构解读与实机演示素材。

---

## 实机演示与画廊

### 动态实机演示（Real-Time Capture）

| 核心战斗循环：闪避连招 · 破韧失衡 · 部位破坏 | 动态四季气候轮转 + 冬雪树屋 Bayer Dither 穿透 |
| :---: | :---: |
| <img src="assets/demo-combat-partbreak.webp" alt="森冠巨兽核心战斗与部位破坏动态演示" width="100%" /> | <img src="assets/demo-seasons-dither.webp" alt="四季动态气候切换与冬雪树屋屋顶 Dither 穿透" width="100%" /> |
| <sub>走位闪避 → 三段普攻/技能连携 → 触发「破韧震击·目标失衡」→ 击破共鸣晶冠并爆出碎片与专属掉落。</sub> | <sub>瀑布回廊实时切换「春·夏·秋·冬」全局光照与飘雪落叶，随后在溪谷木桥演示屋顶 4×4 Bayer 抖动穿透。</sub> |

### 关键场景与 Boss 战实机截图

<p align="center">
  <img src="assets/02-four-seasons-waterfall.webp" alt="瀑布回廊四季动态气候实机四宫格" width="100%" />
  <br/>
  <sub><strong>四季动态气候对照（瀑布回廊）</strong>：同一场景实时驱动「春·晴·昼 / 夏·晴·昼 / 秋·风·黄昏 / 冬·雪·昼」四套光照色调、落叶/飘雪粒子与水面反射。</sub>
</p>

| 林缘入口 · 精灵牧场（春·晴·昼） | 溪谷木桥 · 树屋神龛（冬·雪与屋顶穿透） |
| :---: | :---: |
| ![林缘入口与精灵牧场](assets/01-spirit-pasture-spring.webp) | ![冬雪溪谷木桥与树屋](assets/03-winter-shrine-bridge.webp) |

<p align="center">
  <img src="assets/04-crystal-cave-capture.webp" alt="水晶梯田洞穴探索与野生精灵捕捉" width="98%" />
  <br/>
  <sub><strong>地下水晶洞穴与控血捕捉</strong>：遗迹机关探索、破韧失衡反馈与「轻击压血至 30% 停手捕捉野生精灵」实时引导。</sub>
</p>

| 森林 Boss「森冠巨兽」：三部位破坏与战局改写 | 洞穴 Boss「雷岩守卫」：部位破坏与右上角成就安全区避让 |
| :---: | :---: |
| ![森冠巨兽部位破坏实机](assets/05-forest-boss-partbreak.webp) | ![雷岩守卫部位破坏实机](assets/06-cave-boss-partbreak.webp) |
| <sub>击破「晶冠」后地根缠缚冷却 +60% 且不再生成束缚藤蔓，并实时掉落锻造素材。</sub> | <sub>V2.0 已修复顶部成就弹窗重叠缺陷：Boss 战期间成就通知自动移至右上角安全区（`新发现` 下方），零遮挡血条与部位栏。</sub> |

---

## 核心玩法与系统设计

> 以下内容严格区分 **v27 实机已验证系统** 与 **GDD V3.7（23 章总纲）设计规划体量**。

### 1. 主角核心动作战斗（v27 实机）
- **键鼠动作与资源循环**：闪避（无敌帧）、二段跳、格挡（独立耐力条）、三主动技能槽与充能终结技，所有战斗节奏与伤害核心均聚焦于主角操作。
- **韧性破防与受击反馈**：敌人与 Boss 拥有独立韧性条，重击与特定控制技能削减韧性，打空后触发「破韧震击·目标失衡」硬直窗口，并配合顿帧、击退缩放与镜头创伤震动强化打击感。

### 2. 多 Boss 部位破坏与动态削弱掉落（v27 实机）

| Boss | 可破坏部位 | 破坏后的实时战局改写与专属掉落（源自源码 `BossPartBreakState`） |
| :--- | :--- | :--- |
| **森冠巨兽**（森林 `F08`） | 晶冠 / 苔甲 / 荚核 | 破「晶冠」：地根缠缚冷却 +60% 且不再生成束缚藤蔓，掉落【裂纹共鸣晶冠】；破「苔甲」：防御 -20%、横扫 -18%；破「荚核」：裂荚与旋风 -20%。 |
| **雷岩守卫**（洞穴 `C10`） | 雷核 / 尖塔 / 炉心 | 破「雷核」：雷链脉冲前摇 +45%、伤害 -22%，掉落【高压蓄雷晶核】；破「尖塔」：五处落雷 -22% 且不再施加感电；破「炉心」：岩形态防甲 -60%、全形态承伤 +12%。 |
| **熔核炎龙**（火山 `V04`，v27 新增） | 双层背棘 / 玄岩胸甲 / 尾炉 | **二阶段嵌套露核**：外甲击碎后暴露可锁定内核心（脊核 / 炎核）；击破后大幅提高承伤、熄灭热浪光环或降低甩尾范围，掉落双阶专属锻造素材。 |

### 3. 原创精灵协同、控血捕捉与元素反应（v27 实机 + GDD V3.7）
- **编队与资源契约**：保留 **1 只随行 + 2 只待命** 配置；攻击型精灵的附加战技拥有 **独立冷却且 0 MP 消耗**（不占主角 3 个技能槽）。
- **元素反应归属铁律**：严格遵循「精灵施加异常状态 → 主角后续命中触发元素反应（3 秒窗口）」，反应伤害归属主角且不重复记账。
- **名册规划**：GDD V3.7 锁定首版 **15 只**（原 12 只含 3 初始 / 6 普通 / 3 稀有 + 新增 3 只攻击型：炎羽鸦、雷棱蜂、破城鼹），v27 工程已进一步拓展灰烬火山生态火/岩系精灵。

### 4. 肉鸽构筑与挑战规则（GDD V3.7 规划总纲）
- **构筑体量**：3 大基础职业（剑士 / 游侠 / 法师）、**60 个技能**（48 专属 + 12 通用）与 **120 种技能变异分支**、12 类武器招式、装备词条洗词锻造与主角遗物体系。
- **高难规则**：一命与自定义挑战退出或进程终止后本局不可恢复（仅暂停/失焦且进程存活可继续）；普通/经典模式支持安全点事务恢复。
- **探索与无障碍**：可开合小地图与未探索方向指引、自由旋转/中键镜头切换、内置拍照模式（`P`）、营地城镇 Lv1–3 扩建与钓鱼/烹饪/拍照悬赏、手柄适配与大字无障碍模式。

---

## 技术架构与工程亮点

### 工程规模快照（核对自纯净 `v27` 提交 `5c91732`）

| 指标 | 实测数值 | 说明 |
| :--- | :--- | :--- |
| **主引擎与管线** | Unity 6 (`6000.6.7f1`) · URP `17.6.0` | Windows Standalone x64 + `com.unity.ugui 2.6.0` |
| **程序集模块化** | **40** 个 `.asmdef` | Combat / RewardBridge / Inventory / Save / Guidance / HudStyle 等域隔离 |
| **C# 脚本规模** | **881** 个 `.cs` | Runtime `752` · Editor `61` · Tests `68` |
| **自定义 Shader** | **19** 个 `.shader` | 立体像素板、三平面地形、植被弯草/风场、水体、光柱、预警贴花等 |
| **自动化测试** | **641** 条 PlayMode 用例 | Unity Test Runner 集成验证（含 HUD 布局防重叠回归） |
| **动态音频系统** | **7** 基础层（v27 拓展至 **10** 层）BGM + **24** SFX | `ForestDynamicBgmController` 按营地/探索/战斗/Boss/火山实时混音 |

### 模块解耦架构图

```mermaid
flowchart TB
    subgraph INPUT["输入与呈现层 (Input & Hybrid HUD)"]
        INP["键鼠 / 手柄适配<br/>(自由旋转 / 拍照模式 P)"]
        HUD["ForestAdventureHud (IMGUI)<br/>+ ForestModernUguiHud (uGUI 2.6)"]
        CHR["ForestChronicle<br/>(成就 / 图鉴 / 安全区仲裁)"]
    end

    subgraph COMBAT["核心战斗与状态机 (CombatPrototype)"]
        SES["CombatSession<br/>(固定步长主循环 / 顿帧 / 镜头创伤)"]
        HERO["HeroActor<br/>(无敌帧闪避 / 格挡耐力 / 连招缓冲)"]
        PART["BossPartBreakState<br/>(多部位独立血量 / 二阶段露核 / 冷却改写)"]
        CMP["CompanionSystem<br/>(1 随行 + 2 待命 / 0 MP 独立冷却)"]
    end

    subgraph DATA["数据驱动与持久化 (Specs & Persistence)"]
        SPEC["ExpeditionSpecTables<br/>(D01-D06 规格 / 词条 / 技能变异 / 锻造)"]
        INV["InventoryFoundation<br/>(事务奖励 / 双轨部位锻造)"]
        SAVE["SaveFoundation<br/>(安全点校验 / 结算去重)"]
    end

    subgraph RENDER["URP 17.6 HD-2D 混合渲染管线"]
        PB["PixelBillboard.shader<br/>(微挤出 3D 深度壳 / 8向浮雕法线)"]
        VL["ForestVertexLit.shader<br/>(5组 Triplanar 贴图 / 4x4 Bayer Dither)"]
        FL["ForestFoliageLit.shader<br/>(球面法线 / 风场 / 双坐标弯草)"]
        CLM["ForestWorldClimate<br/>(_SeasonWeights / _WeatherParams / SSAO)"]
    end

    INP --> SES
    SES --> HERO
    SES --> PART
    SES --> CMP
    CMP -->|"施加元素异常 → 触发事件"| SES
    PART -->|"部位击破 → 削弱招式 & 掉落"| INV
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

### 5 个真实攻克的工程难点

| 工程难点 | 本机工程实现方案 | 关键技术细节 |
| :--- | :--- | :--- |
| **1. 像素角色在 3D 场景中的受光与立体厚度** | `ForestGraybox/PixelBillboard.shader` | 在 URP `AlphaTest` 通道内生成微挤出 3D 深度背壳（`_IsDepthShell`），基于 8 方向剪影倒角与 RGB 亮度梯度实时重建浮雕法线，接入 Half-Lambert、级联阴影与多光源着色，并支持遮挡剪影描边、受击闪白与像素哈希溶解。 |
| **2. 建筑屋顶遮挡主角且无半透明排序穿帮** | `ForestArtSlice/VertexLit.shader` | 对高于主角头顶（`posWS.y > _HeroWorldPos.y + 1.35`）的几何体，在 `Opaque` 队列直接计算相机到主角的视线胶囊投影距离，并以屏幕空间 **4×4 Bayer Dither** 阈值裁剪，既保留深度写入与阴影，又避免透明排序闪烁。 |
| **3. Boss 多部位独立破坏与招式动态改写** | `BossPartBreakState.cs` | 每个 Boss 维护独立部位血量、裂缝（`≤50%`）、破坏与二阶段嵌套露核状态机（`MaxStages = 2`）；击破瞬间同步触发 Boss 破韧失衡、飞溅物理碎片、实时改写对应杀招冷却/伤害并派发专属锻造材料。 |
| **4. 四季动态气候与生态地形无缝切换** | `ForestWorldClimate` + `ForestFoliageLit` | 全局 Shader Uniform（`_SeasonWeights` / `_WeatherParams` / `_SeasonSkyTint`）驱动光色、风场强度、飘雪落叶与水体响应，叠加主角/精灵双坐标交互弯草（`_HeroWorldPos` / `_CompanionWorldPos`），并联动冰湖冻结、藤桥与风暴导电机制。 |
| **5. 大型原型解耦、事务存档与 HUD 防重叠** | 40 `.asmdef` + `SaveFoundation` + `ForestChronicle` | 使用 40 个程序集切分战斗/背包/存档/表现边界；存档结算采用阶段校验防重复发奖；针对 Boss 战重叠缺陷抽取纯函数 `ComputeNoticeRect` 并纳入 PlayMode 回归测试，在 `1280×720` 至 `2560×1440` 四组分辨率下验证零交集，且拍照模式下自动隐藏通知。 |

---

## `v1 → v27` 关键迭代里程碑

> 以下节点全部核对自真实 Git 提交历史（`2026-12-06` → `2026-12-11`）。

| 版本节点 | 提交日期 | 核心里程碑内容 |
| :--- | :---: | :--- |
| **`v1` – `v5`** | 2026-12-06 ~ 12-07 | 地形光照、Dither 淡出、Billboard 阴影与雨洼；风格化水体、植被风场/SSS、ACES+Bloom；遗迹建筑、圣光柱与四季动态天气。 |
| **`v6` – `v8`** | 2026-12-07 | 软阴影与弯草优化；URP SSAO 与 VolumeProfile、GPU RenderTexture 小地图与 Instanced 植被流式加载；接入 uGUI `2.6.0` 自适应飘字与日志。 |
| **`v9` – `v12`** | 2026-12-07 | 元素连携与技能变异、营地升级/热度系统/无尽深渊与 Boss 共鸣水晶柱；升级 3D 浮雕法线与微挤出深度背壳体积像素角色。 |
| **`v13` – `v15`** | 2026-12-07 | 极简半透明 HUD 重构与重叠仲裁；手绘 5 组三平面（Triplanar）贴图与风格化 3D 世界，保留原味 HD-2D 像素角色与精灵。 |
| **`v16` – `v20`** | 2026-12-07 ~ 12-08 | 镜头俯角压低至 `35°`；`F01–F08` 与 `C01–C10` 扩建 8×+ 大世界；攻击挤压/刀光/镜头创伤/HUD 滞后血条；屋顶 Dither 穿透与大地图传送。 |
| **`v21` – `v22`** | 2026-12-08 | 四季增益与平滑昼夜天气音效（雷电/风纹/雨滴波纹）；将硬垂直坡壁替换为连续斜坡地形与符文石环。 |
| **`v23`** | 2026-12-08 | 实装 3D 可破坏 Boss 部位附件原型、双轨部位锻造、D01–D06 规格、36 技能变异与 12 通用战术技。 |
| **`v24` – `v25`** | 2026-12-08 | 季节动态地形（冰湖/藤桥/上升气流/风暴导电）与精灵探索能力；营地城镇 Lv1–3 扩建、NPC 救援、钓鱼、烹饪与拍照悬赏。 |
| **`v26`** | 2026-12-08 | 7 层动态 BGM + 24 项 SFX 音频库、手柄适配与大字无障碍模式、洞穴敌人家族与 12 精灵专属连携。 |
| **`v27`** | 2026-12-11 | 新增灰烬火山群系（`V01–V04`）、9 只火/岩系生态精灵、3 层火山动态 BGM（总计 10 层）以及 Boss 二阶段嵌套露核部位破坏。 |

---

## 体验说明与版权声明

- **引擎主次说明**：本项目主引擎与全部可玩构建均为 **Unity 6 (`6000.6.7f1`) + URP `17.6.0` (C#)**。早期阶段曾使用 **Godot 4** 进行独立的森林场景空间与视角原型探索，仅作前期预研，不参与当前主构建。
- **试玩体验包说明**：当前 Windows 构建采用 Mono 脚本后端，为保护私有源码、自制美术资产与未公开设计稿，本公开仓库暂不提供二进制试玩包下载。**仅提供实机演示与技术展示，如需交流或申请体验包，欢迎通过 GitHub 主页联系 [@Mercury-hhn](https://github.com/Mercury-hhn)。**
- **版权声明**：本项目原创玩法设计（GDD V3.7）、系统架构、自制像素/3D 美术与所有实机截图/动图保留所有权利（**All Rights Reserved**）。详见 [NOTICE](NOTICE)。

<div align="center">
  <sub>Maintained by <a href="https://github.com/Mercury-hhn">Mercury-hhn</a> · SylvanCrown Architecture &amp; Demo Showcase (V2.0)</sub>
</div>
