# 更新日志

本文件遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 规范，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## 未发布

### 2026-12-06 兼容性复核与文档重整

#### 新增

- `3.DOCS/002-R-0.111.1与0.114.0兼容性评估.md`：0.111.1 与 0.114.0 的静态比对、双版本编译、清单门槛与实机测试清单。
- `3.DOCS/003-E-0.114.0伤害结算差异证据.md`：程序集哈希、目标方法比对、`GetDamageResults` / `ApplyDamageResults` / `AttackCommand` / `ModManager` 代码证据。
- `1.ADR/004-游戏版本支持范围收窄.md`：只支持 0.111.1 与 0.114.0，单一 DLL，用最低版本编译。
- `2.PLANS/002-M-0.111.1与0.114.0兼容适配.md`：兼容适配工作项与测试清单。
- `4.SDD/002-版本兼容层设计.md`：支持矩阵、允许与禁止的 API、运行时守卫、构建流程、失败模式。
- `5.ChangeLog/002-1.0-2026-12-06.md`：本次维护记录。

#### 变更

- 支持声明从 `default 107、public beta 111` 改为正式版 0.111.1、公开测试版 0.114.0；README、源码内 README、创意工坊文案同步更新。
- 创意工坊文案与配图从根目录 `description/`、`pics/` 迁移到 `10.OUTPUT/04-发布素材/`。
- `README.md` 目录树、文档索引、构建说明与已知问题更新；`10.OUTPUT/output.md`、`TOOLS/TOOLS.md`、`TMP/TMP.md` 同步更新。
- ADR 文件名与正文编号对齐：`002-构建与安装.md`、`003-mod图标与pck打包.md`；历史 ADR 正文不改，只加状态说明。

#### 修复

- 修正 ADR 索引中「文件编号与正文 `ADR-00x` 错位」的说明与链接。
- 修正根 README 中仍指向 `description/`、`pics/` 的路径。

#### 说明

- 本次未修改任何 `.cs` / `.csproj` / `project.godot` / `export_presets.cfg` / `build.ps1` / mod 清单内容；发布包仍为 1.0 的 2026-08-15 产物。
- 0.111.1 与 0.114.0 的核心实机测试已完成；编译验证结果为 0 警告、0 错误。测试记录见 `3.DOCS/004-T-0.111.1与0.114.0实机测试.md`。
- 2026-12-06 复核补充：0.114.0 新增宠物瓦皮（Wuppy），走 `preBlockRedirect`；报告、证据、计划、SDD 与 README 已加入瓦皮测试项；瓦皮核心场景已实机验证。
- 提交编号：`f3a3209`（文档重整）、`6982a36`（瓦皮测试项补充）。

### 2026-11-01 仓库整理

#### 变更

- 仓库整理为 AGENTS 规定的十目录结构：`adr/` → `1.ADR/`，`plans/` → `2.PLANS/`，`docs/` → `3.DOCS/`，`src/` → `9.SRC/`。
- 新增 `4.SDD/`（总体设计）、`5.ChangeLog/`（分版本日志）、`10.OUTPUT/`、`PRIVACY/`、`TMP/`、`TOOLS/` 目录与索引。
- 补全根 `README.md`（Standard-Readme 结构）、`CHANGELOG.md`、根 `.gitignore`。

#### 说明

- 本次整理只移动与重命名文件、补写文档，未改动任何 `.cs` / `.csproj` / `project.godot` / `export_presets.cfg` / `build.ps1` / mod 清单内容，构建产物与行为不变。
- 提交编号：`5c33389`（chore(repo): 整理为 AGENTS 十目录结构并补全文档）。

## [1.0] - 2026-08-15

### 新增

- 首个版本。新增独立 mod `OstyDamageDetectionMod`，修正「奥斯提（Osty）吸收伤害被判定为玩家掉血」的问题。
- 补丁 `SuckPower.AfterAttack`：攻击被奥斯提完全吸收时，化石追踪者（Fossil Stalker）不再吸取加力；奥斯提被击穿、玩家真实掉血时照常加力。
- 补丁 `ImbalancedPower.AfterDamageGiven`：攻击被奥斯提完全吸收时，盛碗虫·岩石变体（Bowlbug Rock）触发失衡并在下回合晕眩；被击穿时继续进攻。
- mod 列表图标 `res://OstyDamageDetectionMod/mod_image.png`，清单相应改为 `has_pck: true` 并随构建生成 pck。

### 兼容性

- 支持 default 107、public beta 111（目标方法在 107 / 110 / 111 中一致）。
- 无 mod 依赖；纯逻辑修改，不改怪物、卡牌与数值，对存档无影响，关闭 mod 即恢复原状。

### 已知问题

- 实机验证尚未完成：启动日志补丁计数、mod 列表图标、场景 A / B、无奥斯提回归均待验证。
