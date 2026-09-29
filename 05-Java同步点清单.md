# 05 Java 同步点清单

> 改模型 = 改几何 **+** 同步 Java 常量。这张表就是「改了模型要顺手改哪里」的逐项对照。
> 出处：根 `readme.md` 第六节「常用参数速查」+ [`美术规范.md` 第一 / 第六节](https://github.com/SevenZeroMeowTeam/hexalunar/blob/main/%E7%BE%8E%E6%9C%AF%E8%A7%84%E8%8C%83.md)。

**总原则**：位置/锚点常数**只有一个权威** —— `weapon/WeaponMount.java`。生成器里的注释只是对表锚点，
历史上漂移过（`awp_v2.py` 的 `EJECT_WORLD` 停在 0.78 而 Java 已是 0.92，2026-09-21 统一）。两处一起改。

---

## 一、锚点表（`weapon/WeaponMount.java`）

| 常数族 | 内容 |
|---|---|
| `AKM_*` | `AKM_MUZZLE` `{0, 1.75, −11.60}` · `AKM_EJECT` `{1.05, 2.62, −2.30}` · 镜光轴 `SCOPE_Y = 4.28` · `SIGHT_Y = 3.44`（照门顶/准星顶/**导轨齿顶**）· `AKM_DOT_Y` / `AKM_SCOPE_Y` / `akmAimDy` |
| `AWP_*` | `AWP_HIP_PITCH = -14°` / `awpHipPitch()`（给枪口与抛壳取点用，**必须与 `AwpGeoModel.HIP_PITCH` 一致**）· `awp*` 枪口/抛壳点 |
| `KAR98K_*` | 枪口 `{0, 2.25, −13.60}` · 抛壳口 · 镜筒光轴 **4.40** · 举枪平移 −8.96 & +3.92 & −3.00 |
| `M1_*` | 枪口 `{0, 2.30, −13.60}` · 抛壳口 · **瞄准线 3.10** · 举枪平移 −8.96 & +5.22 & +2.30 |
| 莫辛 | 枪口 `{0, 1.75, −17.35}` · 抛壳 `{0.90, 2.10, −1.95}` · 镜光轴 `3.34` |

⚠️ `SIGHT_Y`（AKM）**必须**与生成器 `akm_v3.py` 里的 `SIGHT_Y` / `RAIL_LIFT` 及 `build_dot_sight` / `build_scope_4x` 的注释值一致。

**弹道与持枪的关联**：子弹从模型点出发、朝准星收敛点飞（收敛上限 = 归零距离：**举枪 16 / 腰射 24 格**，验算 `tools/_akm_ballistic.py`）；
枪口焰与抛壳粒子的世界坐标同样取自 `WeaponMount`。

---

## 二、逐枪数值 + 模型常数

### AKM
| 位置 | 内容 |
|---|---|
| `weapon/AkmRifleItem.java` | `MAG_SIZE`（弹匣容量）/ `RELOAD_TICKS`（换弹时长）/ `FIRE_INTERVAL`（射速）/ 散布 → 全在 `fire()` 里 |
| `client/AkmGeoModel.java` | `KICK_BACK = 1.35 px` + `kick` 计算 · `sightNow`（隐藏骨骼 + 举枪位移）· `zeroCamera`（清零 = 不点头）· `computeMovePose`（**纯函数**：枪与手共用的骨骼姿态数学） |
| `client/AkmGeoRenderer.java` | `isHand()`：按 `ItemDisplayContext` 记 `handPass`（第一/三 = true，GUI/GROUND/FIXED = false） |
| `client/ClientEvents.java` | `scoping` / `drawRedDot` / `drawScopeOverlay` · `applyAkmCamera`（camera 骨骼 → 视角的管道） |

### AWP（`.338`，栓动）
| 位置 | 内容 |
|---|---|
| `weapon/AwpRifleItem.java` | `MAG_SIZE 5` · `RELOAD_TICKS 44` · `BOLT_TICKS 22` · `BOLT_DELAY 6` · `CYCLE_TICKS 28` · `BULLET_SPEED 6.2` · `SCOPE_ZOOM 8` · `fireWindow`（+ NBT `HlcFireAt`，给扳机动画用） |
| `weapon/Ballistics.java` | `AWP_RANGE` / `AWP_IN_RANGE_GRAVITY` |
| `entity/BulletEntity.java` | `SNIPER_DAMAGE 24`（**用初速 > 5.5 识别狙击弹**） |
| `client/AwpGeoModel.java` | `HIP_PITCH = −14°`（举枪时 ×(1−aim) 归零、**第三人称不加**）· `boltLiftAt`/`boltBackAt`（**骨骼与右手共用**）· `BOLT_LIFT 62°` · `BOLT_BACK 1.9` · 抛壳轨迹 `CASE_T0/T1` `CASE_VX/Y/G` + 三轴翻滚 · `triggerPullAt` · 左手目标 `ARM_SUPPORT`（**不要放到 z < −4.2**，那儿是露出的枪管 + 折叠两脚架） |
| `client/AwpGeoRenderer.java` | `firstPerson`（判据要含第三人称：手持姿态在第三人称也要看） |
| pivot 硬编码 | `move (0, −1.07, 1.30)` · `bolt (0.61, 1.50, 0.38)` · `magazine (0, 0, 0.90)` · `trigger (0, −0.15, 0.16)` |

### Kar98k
| 位置 | 内容 |
|---|---|
| `weapon/Kar98kItem.java` | `MAG_SIZE 5` · `BOLT_TICKS 20` · `BOLT_DELAY 6` · `BULLET_SPEED 5.7` ⇒ 伤害 **50**（爆头 ×1.85） · `SCOPE_ZOOM 4.0` · 逐发压弹 `BOLT_OPEN_TICKS 15` / `LOAD_TICKS 12` / `BOLT_CLOSE_TICKS 16` / `BULLET_LOST_CHANCE 0.30` |
| `client/Kar98kGeoModel.java` | `BOLT_LIFT 64°`（**下弯柄，θ>71° 会捅进镜筒**）· `BOLT_BACK 2.6` · 抛壳轨迹 · 压弹 `LOAD_DROP 1.70` / `FEED_T0 0.55` · 手臂落点 `ARM_GRIP` / `ARM_SUPPORT` / `ARM_LOAD` + `ARM_PRESS` |
| `client/WeaponHandGrip.java` | `KAR98K_FIRE_PITCH 5.5` |

### M1 加兰德
| 位置 | 内容 |
|---|---|
| `weapon/M1GarandItem.java` | `MAG_SIZE **8**` · `FIRE_INTERVAL 10`（连射）· `BOLT_TICKS 8`（自动枪机循环）· `BULLET_SPEED 5.15` ⇒ 伤害 **22**（爆头 ×1.5）· 换弹 `CLIP_PUSH_TICKS 22` + `CLIP_CLOSE_TICKS 10` |
| `client/M1GarandGeoModel.java` | `BOLT_BACK 2.4` · `CLIP_DROP 2.25` · 抛壳轨迹 · 手臂落点 `ARM_GRIP` / `ARM_SUPPORT` / `ARM_CLIP` + `ARM_PRESS` |
| `weapon/Ballistics.java` | `M1_RANGE 72` |
| `client/WeaponHandGrip.java` | `M1_FIRE_PITCH 3.5` |
| 持枪参数 | `weapon/GunPose.java` 的 `MODEL_FOV_AIM_M1 = 45`（TaCZ AK47） |

### 战术十字弩
| 位置 | 内容 |
|---|---|
| `weapon/CrossbowWeaponItem.java` | `SCOPE_ZOOM`（`4.0F` = 4 倍；开镜 FOV 由 `ClientEvents` 用 `1/SCOPE_ZOOM` 算）· `RELOAD_TICKS`（上弦时长）· `tryStartReload()`（**只有 R 键与右键两个入口**）· `serverFire()`（击发后**只复位不复装**）· `cocked()`（图标/弩箭显隐靠它） |
| `client/CrossbowGeoModel.java` | `FLEX_DEG` / `FLEX_BACK` / `FLEX_PX` / `FLEX_PZ`——**内收量**与**弦拉动量**是两个自变量（上膛后 `flexAmt=1, draw=0` ⇒ 弓臂保持内敛） |
| `tools/crossbow_vox.py` | `LIMB_SX` / `LIMB_SY`（弓臂长短粗细）· 画弦处的 `th` · 弦心与尾羽的 box · `SKIP_MESHES`（**弦与线缆必须跳过**，否则「又厚又分叉」）。改完它会打印新的 `TIP_X` / `FLEX_PX` / `FLEX_PZ`，要手动装 `crossbow_geo.*` |
| 离线验算 | `tools/_cb_flex.py`（常数必须与上面一致） |

### 投掷物
| 位置 | 内容 |
|---|---|
| `item/GrenadeItem.java` | `PIN_TICKS 20`（拔销）· `FUSE_TICKS 100`（引信）· **`AUTO_BACK_TICKS 30`（刚拔完就松手 ⇒ 自动插回销）** · `THROW_LIFT_DEG`（上抬角）· `THROW_INACCURACY` |
| `item/FragGrenadeItem.java` / `FlashbangItem.java` | 各弹种**初速**在构造参数里（1.30 / 1.38） |
| `client/GrenadePose.java` | `move` 骨骼姿态 / 左右手模型点 / 手雷专用肩点（+ `client/WeaponArms.renderGrenade`） |
| `entity/GrenadeEntity.java` | 引信、伤害、效果半径 |

---

## 三、跨武器的公共同步点

| 改什么 | 去哪 |
|---|---|
| 手持动作幅度 / 速度 | `client/WeaponAnim.java`（冲量大小与衰减）+ `client/WeaponPose.java`（折算成 display 增量的数值） |
| 后坐幅度 / 镜头反馈强度 | 各 `client/*GeoModel.java` 的 `KICK_BACK` + `kick` 计算（AKM 1.35 px / 弩 0.95 px）；`camera` 骨骼**只在 `firing()` 时**叠加，换弹期间镜头必须为零 |
| 谁的手持变换被接管 | `client/WeaponHandGrip.java`（`applyForgeHandTransform` 的返回与基准平移）+ 各 `client/*ItemClientExtensions.java` |
| 骨骼该不该被推（渲染语境） | `client/AkmGeoRenderer.java#isHand` + 各 `*GeoModel.handPass`：GUI 图标 / 掉落物 / 展示框**一律不推** |
| 双手持枪的手臂摆位 | `client/WeaponArms.java`（肩点 `SHOULDER_R/L` / 臂长 / 握把锚点）+ 各 `*GeoModel` 手部目标点；离线核对 `tools/_armstory.py` |
| 第一人称手臂大小/位置 | `client/WeaponArms.java` 的 `SHOULDER_R/L`（**必须放在画面外**，否则一片色块挡住枪）、`THICK`、`ROLL_R/L` |
| 手持动作是否生效 | `client/AnimatedWeaponModel.java` + `ModClient.onModifyBakingResult`；日志会打「手持动作动画已启用：包装了 N 个武器模型」 |
| 射程与超距下坠 | `weapon/Ballistics.java`（`AKM_RANGE` / `BOLT_RANGE` / `BOW_RANGE` / `M1_RANGE` 与各 `*_IN_RANGE_GRAVITY`） |
| 手持姿态 / 物品栏图标大小 | 各 `models/item/*.json` 的 `display`，或跑 `tools/scale_weapons.py` |
| 月相效果配色 | `moon/MoonPhase.java` 枚举（月亮/光晕/天顶/地平线/雾色/全屏叠色/尘埃）；改配色跑 `tools/_moonsky_mock.py` |
| 新增月相 / 改指令 | 枚举加一项（7 个颜色参数 + `superMoon`）+ `lang` 补 `moon.<id>` / `moon.title.<id>`；指令树 `moon/MoonCommands.java` |

---

## 四、GeckoLib 的四个「必须记住」的机制

1. **`setCustomAnimations` 在控制器之后跑** ⇒ 程序化推骨骼一定赢；反之某段动画的骨骼若全被覆盖 = 白播。
2. **`handleAnimations` 会把没动画的骨骼拉回初始快照** ⇒ 在 `setCustomAnimations` 里「读-改-写」，不要跨帧累加。
3. **`setCustomAnimations` 对 GUI 图标 / 掉落物 / 展示框一样会跑** ⇒ 必须按 `ItemDisplayContext` 门控（`handPass`）。
4. **GeoItem 的 animatable 是物品单例**（不是这个 ItemStack）⇒ 物品 NBT 要在 `GeoItemRenderer#renderByItem` 里存到静态字段，再给 `setCustomAnimations` 读。

细节与事故复盘见 [09 踩坑清单](09-踩坑清单) 第 9~12、17~18、21 条。

---

← [04 武器模型工作流](04-武器模型工作流) ｜ 下一篇：[06 工具脚本手册](06-工具脚本手册) →
