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

因此，已观察到的数据库写入/读取边界是 C++ LevelDB API，而不是 Python LevelDB 绑定。Android 方案应优先评估 LevelDB 与 writer 的 NDK 构建、ABI 和文件路径适配。尚未取得完整 C++ 构建命令、链接参数或 LevelDB 源码版本，不能宣称其可直接在 Android 构建。

## 4. 迁移时的路径与模块化风险

源码片段中多处使用固定路径 `Path.home() / "DeltaMusic"`。Android 应用不能假设 Termux home 路径存在。建议核心 API 显式接收：
- 输入 MIDI URI/本地缓存路径；
- 模板导入后的工作目录；
- 输出工作目录；
- 日志与报告目录。

Android SAF 的 URI 不能直接当作普通文件路径使用；应由 Kotlin 层安全复制到应用私有工作区，或实现适当的 URI 读写桥接。

## 5. 仓库筛选原则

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

## 6. 尚需从 Termux 确认

1. C++ writer 的实际编译命令、LevelDB 版本/来源、链接库位置。
2. 最终 MCWORLD 打包入口及其 ZIP/文件复制逻辑。
3. 综合地图构建的最终脚本调用顺序与必需输入资产。
4. 核心测试脚本的最小可复现命令和依赖。
5. 哪些模板/测试 MIDI 可以随源码公开分发。
6. `numpy` 是否被最终转换路径实际使用。

## 7. 当前结论

原引擎已有丰富的历史验证成果。Android 项目的主要工作是有控制地迁移并封装现有引擎，补齐 Android 文件访问、Python 运行时、LevelDB NDK 适配、任务管理和 APK 构建；不应把它描述成从零实现 MIDI/红石地图引擎。
