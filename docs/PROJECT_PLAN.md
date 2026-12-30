# 项目路线图与源码迁移计划

## 0. 当前基线

GitHub 仓库已完成基础说明文档；原始 DeltaMusic 转换引擎仍位于开发者手机 Termux 的 `~/DeltaMusic/`，尚未迁移到本仓库。

应用目标：
- 名称：红石音乐地图生成器 / Redstone Music Map Generator
- applicationId 计划值：`com.delta.redstonemusic`
- APK 文件名计划值：`RedstoneMusicMapGenerator.apk`
- 离线处理 MIDI，输出 Minecraft Bedrock `.mcworld`

## 1. 已知原引擎基线

根据 Termux 审计输出：
- Python 3.14.11，Android Termux，`aarch64`。
- 已安装依赖：`mido==1.3.3`、`nbtlib==2.0.4`、`numpy==2.5.5`。
- 未发现 `requirements.txt`、`pyproject.toml`、`setup.py` 或 `Pipfile`。
- pip 列表中未发现 Python LevelDB 绑定。
- C++ `world_writer.cpp`、`world_writer_generic.cpp`、`db_dump.cpp` 等直接包含 LevelDB 头文件并调用 LevelDB API。
- 当前目录约 76 MB，含源代码、测试数据、模板、MIDI、地图产物、数据库中间文件和历史检查点；不能整体盲目上传。

详细证据与移植注意事项见 [SOURCE_MIGRATION_AUDIT.md](SOURCE_MIGRATION_AUDIT.md)。

## 2. 保留已验证的转换核心

原 DeltaMusic 开发环境历史记录中已有以下通过项目，迁移后必须复测，不能直接把历史结果当作新仓库的 CI 结果：

- Subchunk 编码器：1555 条记录解码/编码往返，失败 0、字节差异 0。
- Music Block Entity 的 NBT 写入与坐标/note 字段验证。
- 音高 0–24 测试。
- 短脉冲与连续重复触发测试。
- 四路启动扇出测试。
- 四轨歌曲游戏内播放测试。
- 64-Chunk 扩展的 Bedrock 1.26.51 实机验证。
- 已有 LevelDB 记录写入、重新打开检查工具，以及 MCWORLD 构建产物。

必须区分历史结构验证、历史游戏内实机验证和迁移后的新测试。

## 3. 源码迁移步骤

1. 在 Termux 盘点核心脚本调用关系、C++ 编译方式、压缩打包入口和测试命令。
2. 识别核心运行时必需文件；排除 `__pycache__`、备份脚本、临时数据库、重复地图、个人 MIDI 和生成产物，除非明确选为小型回归样本。
3. 建立 Python 依赖清单，逐项确认 Android 运行时兼容性。
4. 将路径配置改为显式输入/输出目录，避免核心模块依赖 `Path.home() / "DeltaMusic"`。
5. 以小步提交迁移 MIDI、调度、NBT、Subchunk、布局与数据库适配代码。
6. 为每次迁移保留原始输入 SHA-256、输出摘要和可复现测试命令。

不要在没有审查依赖关系前将整个 `scripts/` 目录机械复制到 APK。

## 4. Android 兼容性验证

- Kotlin + Jetpack Compose 负责 UI、文件选择和任务状态。
- Python 核心运行时候选为 Chaquopy，但必须验证 Python 版本、包 wheel、ABI 与打包体积；Termux 的 Python 3.14 环境不等于 Android 应用运行时可直接复用。
- 现有 C++ LevelDB 写入器使用 LevelDB 原生 API。优先评估通过 Android NDK 编译 LevelDB 和现有写入器；若存储适配需要变化，只替换适配层，保留已经验证的 NBT、Subchunk、Chunk 与地图布局逻辑。
- Android 文件选择和导出使用 Storage Access Framework。
- 不能在完成兼容性验证前承诺所有 Termux Python 包都能直接在 APK 中运行。

## 5. 建议目录结构（迁移目标，不代表已创建）

```text
Redstone-Music-Map-Generator/
├── app/                       # Kotlin / Compose Android app
├── core/
│   ├── python/                # 迁移后的 Python 转换核心
│   ├── native/                # LevelDB / C++ writer adapter
│   └── tests/                 # 核心回归测试
├── docs/
├── .github/
│   └── workflows/
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

## 6. 功能开发顺序

1. **核心源码迁移：** 先迁移并复测已有引擎，不改动已验证算法。
2. **可构建 Android 空壳：** 文件选择、模板列表、任务状态、导出入口。
3. **MIDI 分析与编辑：** 轨道、乐器、音符数、音域、时长；支持启停、映射、音高、时间缩放和轨道位置。
4. **地图转换：** 模板检查、NBT/Chunk/Subchunk 写入、LevelDB、MCWORLD 打包。
5. **批量任务：** 首版串行队列，避免手机内存和 CPU 压力过大。
6. **校验与报告：** 写入检查、实体坐标/note 检查、压缩包结构检查、SHA-256。
7. **发布：** 固定签名、版本号和升级验证。

## 7. 发布与安全

- 不将 keystore、密码、访问令牌或个人配置提交到 Git。
- GitHub Actions 使用 Secrets 保存正式签名配置。
- 未配置签名 Secrets 时，不应让发布工作流伪装成正式签名发布。
- 发布前在目标 Android 设备上安装测试，并验证升级安装不会要求卸载旧版本。
- 仓库暂不添加开放源代码许可证；除非权利人另行决定，不擅自添加 MIT、GPL 等许可证。


## 8. 2026-12-31 歌曲专用地图构建进度

本地 Termux 中已完成《愿戴荣光坠入天渊.mid》的布局、三层石英地台方案和第一轮内存预检。预检报告：5,172 条输入记录、384 个编辑 Subchunk、95,382 个石英方块、11,573 个歌曲布局方块、2,589 个新音符 Music 实体；55 个被地台覆盖的旧实体计划清理，46 个范围外实体保留。源记录与 MIDI SHA-256 均匹配。

**这只是本地结构预检，不代表最终世界已写出或已在 Minecraft 实机播放。** 在实际写出前，仍须补齐范围外旧实体逐实体原始 NBT 字节保留校验，以及打包后记录的真实重新解析检查。详细数字和后续阻断项见 [SONG_BUILD_PROGRESS.md](SONG_BUILD_PROGRESS.md)。
