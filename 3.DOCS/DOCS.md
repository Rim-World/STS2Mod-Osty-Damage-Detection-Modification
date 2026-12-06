# DOCS 索引

本目录沉淀可复用的知识与报告。命名规则：`<编号>-<类型>-<中文标题>.md`，编号从 001 递增、三位；类型 T = 任务知识，R = 用户要求的报告，E = 关键证据陈列。

| 编号 | 文档 | 类型 | 说明 |
|---|---|---|---|
| 001 | [奥斯提受击判定机制调研](001-T-奥斯提受击判定机制调研.md) | T | `DieForYouPower` 吸收链路、`SuckPower` / `ImbalancedPower` 的误判根因、107/110/111 三版本比对、`WasFullyBlocked` 影响面评估、三条候选修复路线（结论推荐路线 C）。2026-12-06 增加 0.111.1/0.114.0 复核入口 |
| 002 | [0.111.1 与 0.114.0 兼容性评估报告](002-R-0.111.1与0.114.0兼容性评估.md) | R | 目标方法、`DamageResult`、伤害结算重构、瓦皮 `preBlockRedirect` 路径、双版本编译、清单门槛、实机测试清单与风险 |
| 003 | [0.114.0 伤害结算差异证据](003-E-0.114.0伤害结算差异证据.md) | E | 程序集哈希、目标方法比对、`GetDamageResults` / `ApplyDamageResults` / `AttackCommand.Execute` / `ModManager` 代码证据、瓦皮 `preBlockRedirect` 证据、编译记录 |
| 004 | [0.111.1 与 0.114.0 实机测试](004-T-0.111.1与0.114.0实机测试.md) | T | 核心场景实机结果、实际敌人回合、瓦皮/奥斯提、格挡优先、荆棘致死时序、测试记录与工件清理说明、未覆盖项 |

## 相关上下文

- 解包源码参考：`STS2-Reference/2.STS2-111Reference/`（0.111.1 程序集 + 0.111.0 反编译文本）、`STS2-Reference/5.STS2-114Reference/`（0.114.0 程序集与反编译文本）。这些参考库不在本仓库内。
- 历史调研阶段比对过 107、110、111 三个版本的反编译产物，均为本地临时工作目录中的副本，未纳入本仓库；三版本目标代码逐字一致的结论记录在 `001-T-奥斯提受击判定机制调研.md` 内。该结论是历史记录，现行支持范围见 ADR-004。
- 本项目源码：`9.SRC/OstyDamageDetectionMod/`（`ModEntry` + 2 个补丁 + `PowerModelExtensions`）；构建脚本 `9.SRC/OstyDamageDetectionMod/build.ps1`（`dotnet build` + Godot `--import` / `--export-pack` + 拷贝产物，图标源 `9.SRC/OstyDamageDetectionMod/OstyDamageDetectionMod/mod_image.png`）。
- 游戏侧已安装产物：`C:\Game\Steam\steamapps\common\Slay the Spire 2\mods\OstyDamageDetectionMod\`。
- 补丁日志关键词：`OstyDamageDetectionMod: applied 2/2 patches`，日志文件位于 `%APPDATA%\Godot\app_userdata\sts2\logs\godot*.log`。
- 玩家说明文档：`10.OUTPUT/04-发布素材/description/`（中文、英文各一份）。
- mod 列表图标加载逻辑：`NModInfoContainer.Fill`（0.111.1/0.114.0 反编译源码 `MegaCrit.Sts2.Core.Nodes.Screens.ModdingScreen\NModInfoContainer.cs:87`）——游戏从 pck 内 `res://<mod_id>/mod_image.png` 读取图标，manifest 无图标字段，缺失则该处显示为空。
