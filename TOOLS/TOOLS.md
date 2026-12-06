# 工具与脚本索引（TOOLS）

一级子项只允许工具文件夹、自写脚本文件夹 `scripts/` 与本索引文件。

| 时间 | 工具/脚本 | 用途 | 版本 | 大小 | 来源 | 安装方式/依赖 |
|---|---|---|---|---|---|---|
| — | （无） | 本仓库未在 `TOOLS/` 内放置工具或自写脚本 | — | — | — | — |

## 说明

- 本 mod 的构建由源码目录内的 `9.SRC/OstyDamageDetectionMod/build.ps1` 完成，该脚本属于工程源码的一部分，因此保留在 `9.SRC/` 内，不搬入本目录。
- 构建依赖的**外部**环境不在仓库内，逐项记录如下：

| 依赖 | 版本 | 用途 | 本机位置 |
|---|---|---|---|
| .NET SDK | 满足 `net9.0` 目标框架（具体补丁版本未记录） | 编译 C# 程序集 | 系统全局安装 |
| Godot（.NET 版） | 4.5.1-stable mono | `--import` 生成资源元数据、`--export-pack` 打包 pck | `C:\Godot&GDRE\Godot_v4.5.1-stable_mono_win64\`（`build.ps1` 内硬编码） |
| Godot.NET.Sdk | 4.5.1 | `OstyDamageDetectionMod.csproj` 的构建 SDK | NuGet 包，随构建还原 |
| 游戏程序集 | 0.111.1（编译基准）/ 0.114.0（复编验证） | `sts2.dll`、`0Harmony.dll` 编译期引用 | `C:\Game\Steam\steamapps\common\Slay the Spire 2\data_sts2_windows_x86_64\`；0.111.1 另有参考库 `C:\Users\13167\Desktop\Mod\STS2-Reference\2.STS2-111Reference\assemblies\sts2.dll` |

## 兼容性分析工具

| 时间 | 工具 | 用途 | 版本 | 来源 | 安装位置 |
|---|---|---|---|---|---|
| 2026-12-06 | `ilspycmd` | 反编译 0.111.1 程序集，复核目标方法签名与实现 | 9.1.0.7988 | 既有 .NET 全局工具（非本次下载） | `C:\Users\13167\.dotnet\tools\ilspycmd.exe` |

## scripts/

`scripts/` 目录目前为空：整理过程中没有产生需要长期保留的一次性脚本。兼容性分析产生的临时反编译目录已移入回收站，不留在仓库内。
