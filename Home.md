# 六相月灾 · HexaLunar Calamity — 开发 Wiki

Minecraft **1.20.1 / Forge 47.4.x** 的**月相灾变 + 现代射击**玩法模组。
月相改变夜晚的威胁强度，玩家用枪械、弩弓与投掷物应对尸潮。

> 本 Wiki 面向**开发者/建模者**，记录工程怎么搭、模型怎么做、常量怎么同步、坑在哪。
> 玩家向说明看仓库根目录的 [`readme.md`](https://github.com/SevenZeroMeowTeam/hexalunar/blob/main/readme.md) 第二节「玩法」。

---

## 一、技术栈一览

| 项 | 值 |
|---|---|
| 模组 ID | `hexalunar_calamity`（Q 弹版 `hexalunar_calamity_q`，显示名「六相月灾 · Q弹版」） |
| 当前版本 | `1.0.0-r122`（`mod/build.gradle` 的 `version` 行；Q 弹版 `1.0.0-q3`） |
| MC / Forge | Minecraft `1.20.1` · `net.minecraftforge:forge:1.20.1-47.4.0`（运行实例为 `1.20.1-Forge_47.4.23-2`） |
| Java | **JDK 17**（`java.toolchain.languageVersion = 17`，`options.encoding = UTF-8`） |
| 构建 | **Gradle Wrapper 8.14.5** · ForgeGradle `[6.0,6.2)` · ⚠️ **不支持 Gradle 9.x** |
| 模型 | **GeckoLib 4.8.4**（`software.bernie.geckolib:geckolib-forge-1.20.1:4.8.4`，真骨骼动画） |
| 建模 | Blockbench（`.bbmodel` 工程入库，`mod/模型/`）+ Blockbench MCP（`mod/tools/bbmcp.py` / `bbpush.py`） |
| 包名 | `cn.blockforge.generated.hexalunarcalamity`（Java 124 个文件） |
| 创造页签 | 六相月灾 |
| 许可 | 代码 **MIT** · 模型/贴图/音效/TaCZ 枪包 **CC BY 4.0** → [许可证与合规](10-许可证与合规) |

---

## 二、30 秒上手

```powershell
# 1) 编译（只做类型检查，不打包）
cd mod
.\gradlew.bat compileJava --console=plain

# 2) 打包
.\gradlew.bat build --console=plain
#    → mod\build\libs\hexalunar_calamity-1.0.0-r122.jar

# 3) 部署（把 jar 拷进实例 mods 目录，重启客户端）
```

`mod/.vscode` 无关；**VS Code 里 `net.minecraftforge.*` 全标红是正常的** —— 语言服务器没有本工程的 Forge 类路径，
判断真假一律以 `gradlew compileJava` 的输出为准。

- 装进 `mods/` 时**必须同时放 GeckoLib 4.8.4**，否则武器骨骼模型直接加载失败。
- 部署目标目录见 [快速开始 · 部署](01-快速开始) 一节（readme 里那条 `%APPDATA%` 路径在本机是**空壳**）。

---

## 三、文档地图

| 页面 | 你会在这里找到 |
|---|---|
| [01 快速开始：环境 · 构建 · 部署](01-快速开始) | JDK/Gradle 要求、`mc_check`/`mc_build`、实例与 mods 路径实测、常见构建报错 |
| [02 项目结构：包与类索引](02-项目结构) | 目录树、8 个 Java 包各管什么、注册表 ID 全表、资源目录 |
| [03 美术规范速查](03-美术规范速查) | 16u=1格 / −Z 前向 / 密度 / 色板 / 贴图 512² / 命名 / pivot / 体检 A~G（`美术规范.md` 的浓缩版） |
| [04 武器模型工作流](04-武器模型工作流) | 生成器 → 安装 → 遮罩 → 体检 → 出图核对 → Java 同步 → 部署 → Q 版 → 文档，逐步命令 |
| [05 Java 同步点清单](05-Java同步点清单) | `WeaponMount.*` 锚点表、各 `*GeoModel` 常数、手臂目标点、`GunPose` FOV、`Ballistics` 射程 |
| [06 工具脚本手册](06-工具脚本手册) | `mod/tools/` 296 文件与根 `tools/` 70 文件的分类索引 |
| [07 玩法系统：月相 · 感染者 · 尸毒](07-玩法系统) | MoonPhase/MoonManager/MoonBlessings/ZombieEvolution、变异亡者、投掷物 |
| [08 构建 · CI · 发布](08-构建-CI-与发布) | `build.yml`、qmode 双 ID、版本号行的 sed 硬约束、tag/Release、`push.py` 与 hosts |
| [09 踩坑清单（22 条）](09-踩坑清单) | 改模型/资源前必读：渲染语境、GeckoLib 时序、坐标系、编译与工具坑 |
| [10 许可证与合规](10-许可证与合规) | MIT / CC BY 4.0 边界、TaCZ 互操作性声明、署名格式 |
| [11 文档地图与维护约定](11-文档地图与维护约定) | 哪份文档才是权威、改了东西要同步哪些文件 |

---

## 四、仓库里另外三份文档（各自定位）

| 文件 | 体量 | 定位 |
|---|---|---|
| [`美术规范.md`](https://github.com/SevenZeroMeowTeam/hexalunar/blob/main/%E7%BE%8E%E6%9C%AF%E8%A7%84%E8%8C%83.md) | ~19 KB | **做模型的唯一技术标准**：单位/密度/色板/UV/命名/pivot/自检项/存量豁免/标准工作流 + TaCZ 枪包通道 |
| [`agent.md`](https://github.com/SevenZeroMeowTeam/hexalunar/blob/main/agent.md) | ~11 KB | 建模 Agent 的角色设定与工作方式（「怎么想」），与 `美术规范.md`（「怎么量」）配套 |
| [`readme.md`](https://github.com/SevenZeroMeowTeam/hexalunar/blob/main/readme.md) | ~190 KB / 2016 行 | 玩法 + 项目结构 + **22 条踩坑** + 工具表 + **参数速查（改什么去哪里）** + 更新日志 |
| `mod/README.md` | ~92 KB | 模组侧的详细更新记录与武器/弹道资料 |

⚠️ 这三份是**活的**：README 里也写着「若与 `美术规范.md` 冲突，以 `美术规范.md` + `agent.md` 第零节为准」。

---

## 五、当前状态（截至 r122）

- 武器：AKM / 战术十字弩 / AWP(.338) / Kar98k / 莫辛-纳甘 M91/30 / M1 加兰德 / 复合弓；红点与 4 倍镜（导轨配件）。
- 投掷物：碎片手雷、震爆弹（保险销状态机 + 引信）。
- 月相：血月（四波尸潮）、蓝月（幸运）、黄月（催作物）等；`/hexalunar moon …` 指令树；出现概率与连旱保护可调。
- 感染者：`archer_zombie` / `barrel_zombie` / `bomber_zombie` / `giant_zombie` / `rusher_skeleton` / `toxic_skeleton` + 尸毒/眩晕效果。
- 已知待办：Kar98k **还没进探险箱掉落/配方**（只能创造页签取用）；各枪多数**没有 `_glowmask.png`**（不需要自发光就忽略）；`CREDITS.md` 第四节有一张待核实清单。
