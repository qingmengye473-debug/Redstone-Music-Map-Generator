# 原 DeltaMusic 源码迁移审计

审计依据：开发者在 Termux 中执行的只读目录、环境、依赖与源码片段检查。此文档记录的是已观察到的事实，不代表源码已迁移或 Android 兼容性已通过。

## 1. Termux 环境

- Python：3.14.11
- pip：26.3.1
- 架构：`aarch64`
- 项目目录：`~/DeltaMusic/`
- 目录总大小：约 76 MB
- pip 依赖：`mido==1.3.3`、`nbtlib==2.0.4`、`numpy==2.5.5`（另有 pip 和 proot-distro 环境包）
- 未找到 `requirements*.txt`、`pyproject.toml`、`setup.py` 或 `Pipfile`。

## 2. 已识别的 Python 模块

| 模块 | 已观察到的用途/依赖 | 移植注意事项 |
|---|---|---|
| `midi_analyzer_adaptive.py` | 只读 MIDI 分析；使用 mido、标准库 | 可作为分析核心候选；确认完整入口和输出协议 |
| `midi_parser.py` | MIDI 音符事件解析；使用 mido | 当前直接写入 `Path.home()/DeltaMusic/output`，需解耦路径 |
| `midi_parser_instruments.py` | MIDI Program Change 与音符事件处理 | 需要审查通道/轨道语义和控制器边界 |
| `prepare_midi_schedule*.py` | 音高、音色、支撑方块和时间步映射 | 示例代码固定使用 0.1 秒时间分辨率；迁移时保持既有默认行为 |
| `build_trigger_schedule*.py` | 将映射事件聚合为红石触发计划 | 需保留聚合规则与输出格式 |
| `subchunk_encoder.py` | Subchunk layer 解码/编码；使用 nbtlib、struct、io | 是高优先级复用模块；保持逐字节回归测试 |
| `subchunk_editor.py` | Palette、索引与方块层编辑；导入 encoder | 当前使用同目录裸模块导入，打包为 Python package 时需调整导入方式 |
| `prepare_compat.py` | 从记录准备兼容世界副本与二进制记录 | 含删除/复制目录等文件系统操作；Android 适配时必须明确工作目录和安全边界 |

此表只列出已查看到源码片段的模块，不是完整依赖图。

## 3. LevelDB 原生边界

已检查的 C++ 源码：
- `world_writer.cpp`
- `world_writer_generic.cpp`
- `db_dump.cpp`
- `test_writer.cpp`

它们直接包含 `<leveldb/db.h>`、`<leveldb/options.h>`、`<leveldb/iterator.h>` 等头文件，并调用 `leveldb::DB::Open`、`Put`、`Get`、Iterator 等 API。

Termux 环境确认安装 LevelDB 1.23，头文件位于 `$PREFIX/include/leveldb`，动态库位于 `$PREFIX/lib/libleveldb.so`。历史编译命令为：

```bash
clang++ -std=c++17 -O2 scripts/world_writer_generic.cpp \
  -o scripts/world_writer_generic -lleveldb
```

`readelf -d scripts/world_writer_generic` 显示该可执行文件依赖 `libleveldb.so`、`libc++_shared.so`、`libdl.so`、`libm.so`、`libc.so`，并带有 Termux 专用 RUNPATH（指向 Termux 的 usr/lib）。这证明 Termux 构建产物不能直接作为 APK 原生可执行文件使用。Android 方案需要用 NDK 为目标 ABI 重新构建 LevelDB 与 writer，并清除对 Termux RUNPATH/目录的依赖。

`world_writer_generic.cpp` 的已检查逻辑包括：读取带长度前缀的二进制记录、检查 Key 严格升序和唯一性、拒绝已存在的输出数据库路径、创建全新 LevelDB、逐条 Put、重新打开数据库并逐条比对 Key/Value。该逻辑值得保留并补充 Android 错误处理与生命周期封装。

## 4. 迁移时的路径与模块化风险

源码片段中多处使用固定路径 `Path.home() / "DeltaMusic"`。Android 应用不能假设 Termux home 路径存在。建议核心 API 显式接收：
- 输入 MIDI URI/本地缓存路径；
- 模板导入后的工作目录；
- 输出工作目录；
- 日志与报告目录。

Android SAF 的 URI 不能直接当作普通文件路径使用；应由 Kotlin 层安全复制到应用私有工作区，或实现适当的 URI 读写桥接。

## 5. MCWORLD 打包流程（已确认）

历史 Termux 命令已还原，实际打包源目录为 `work/combined_comprehensive_test_world`，输出为 `work/DeltaMusic_Combined_Comprehensive_Test.mcworld`。核心命令：

```bash
cd work/combined_comprehensive_test_world
zip -r -0 ../DeltaMusic_Combined_Comprehensive_Test.mcworld .
unzip -t ../DeltaMusic_Combined_Comprehensive_Test.mcworld
```

- 使用 Info-ZIP 3.0，`-r` 递归收集世界文件，`-0` 表示不压缩文件内容。
- ZIP 根目录直接包含 `db/`、`level.dat`、`level.dat_old`、`levelname.txt`、`world_icon.jpeg`、`world_behavior_packs.json`、`world_resource_packs.json`；不能额外套一层世界文件夹。
- 综合地图压缩包实际列出 14 个条目，包括目录项和 LevelDB 文件；世界目录内可见 LevelDB 的 `CURRENT`、`MANIFEST`、`*.ldb`、`*.log`、`LOG`、`LOCK`。
- 另一个 Stage1 MCWORLD 也具有相同的根目录结构，包含 13 个条目。
- 已发现多张历史 `.mcworld` 文件，包括 Bedrock、Note Pitch、Redstone、Repeater、64 Chunk、Comprehensive Stage1、Stage2 Pulse 和 Combined Comprehensive 测试地图。
- 对已检查的 Combined Comprehensive 包，ZIP 列表显示总未压缩大小 1,697,764 bytes；源世界目录的文件布局与压缩包条目相符。
- 在当前检查范围内，没有找到 Python `zipfile` / `ZipFile` 打包实现；打包流程是通过 Termux shell 命令执行，而不是已确认的 Python 打包模块。

### Combined Comprehensive 包的复核结果（2026-12-30）

在确认工作目录后，用户重新运行了 ZIP 命令。命令输出为 `updating:`，表明目标归档当时已存在并被更新，而不是从一个不存在的目标新建。随后切回项目根目录执行：

```bash
unzip -t work/DeltaMusic_Combined_Comprehensive_Test.mcworld
sha256sum work/DeltaMusic_Combined_Comprehensive_Test.mcworld
```

- 归档大小约 1.7 MiB。
- ZIP 完整性检查对列出的 14 个条目全部报告 `OK`，并输出 `No errors detected in compressed data`。
- SHA-256：`7186306020be5b108debf14c1eb02efdd8634284cc85e506e8ea4beac07b1319`。
- 该结果证明当前归档可通过 ZIP 数据完整性检查；不等于 Minecraft 已导入、世界已加载或红石音乐已实机播放。

Android 打包实现必须先确保 LevelDB 已关闭/flush 完成，再从世界根目录创建 ZIP；保留完整 DB 元文件和 LevelDB 文件；拒绝覆盖已有目标；验证 ZIP 可读性、必需根目录文件及数据库文件存在；最后计算 SHA-256。需在 Android 环境确认 ZIP 实现对文件名、空文件和目录项的处理与原流程兼容。不能把 ZIP 完整性测试等同于 Minecraft 实机导入验证。

## 6. 仓库筛选原则

当前 76 MB 目录混合了源码、输入 MIDI、模板 ZIP、输出地图、JSONL/JSON 中间结果、LevelDB 工作目录、编译产物、备份脚本和 Python 缓存。迁移时不要整体上传。

优先考虑：
- 经依赖关系确认的核心 Python 源码；
- C++ writer 源码及可追溯的构建说明；
- 小型、可公开且去除个人信息的回归样本；
- 对应测试脚本和精简测试报告。

默认排除：
- `__pycache__/`、`*.pyc`、`*.bak`；
- 临时 LevelDB 目录、`*.ldb`、`*.log`、`MANIFEST*`、`LOCK`；
- 大型重复地图和自动生成的中间输出；
- 未确认授权或不适合公开的 MIDI、模板、个人文件；
- 编译二进制，除非有明确的发布需求和可复现构建流程。

## 7. 尚需从 Termux 确认

1. 最终综合地图从源记录到世界目录的完整调用顺序与必需输入资产。
2. LevelDB NDK 构建所需的源码版本、CMake 配置和 Android ABI 细节。
3. Android ZIP 实现与现有 Info-ZIP `zip -r -0` 结果的兼容性。
4. 核心测试脚本的最小可复现命令和完整依赖。
5. 哪些模板/测试 MIDI 可以随源码公开分发。
6. `numpy` 是否被最终转换路径实际使用。

## 8. 当前结论

原引擎已有丰富的历史验证成果。Android 项目的主要工作是有控制地迁移并封装现有引擎，补齐 Android 文件访问、Python 运行时、LevelDB NDK 适配、世界目录管理、MCWORLD ZIP 打包、任务管理和 APK 构建；不应把它描述成从零实现 MIDI/红石地图引擎。
