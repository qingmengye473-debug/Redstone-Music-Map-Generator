# 红石音乐地图生成器
# Redstone Music Map Generator

将 MIDI 音乐转换为 Minecraft Bedrock Edition 可导入的红石音乐地图（`.mcworld`）的离线 Android 应用。

> 当前仓库仍处于源码迁移与 Android 工程建设前期。原 DeltaMusic 引擎已积累多项历史验证成果，但核心源码尚未迁入本仓库，因此目前还不能构建可用 APK。

## 项目目标

- 完全离线地在 Android 设备上完成 MIDI 到 MCWORLD 的转换。
- 支持 MIDI 多轨解析、音轨启停与编辑、乐器映射和时间/音高调整。
- 支持地图模板选择、模板检查、批量转换和转换历史。
- 导出 Minecraft Bedrock 可导入的 `.mcworld` 文件。
- 转换完成后生成校验报告与 SHA-256 摘要。

## 应用信息

| 项目 | 值 |
|---|---|
| 中文名称 | 红石音乐地图生成器 |
| 英文名称 | Redstone Music Map Generator |
| Android applicationId（计划） | `com.delta.redstonemusic` |
| APK 文件名（计划） | `RedstoneMusicMapGenerator.apk` |
| 内部项目代号 | DeltaMusic |
| 目标平台 | Android / Minecraft Bedrock Edition |

## 技术路线

- **Android UI：** Kotlin + Jetpack Compose。
- **文件访问：** Android Storage Access Framework。
- **转换核心：** 优先迁移并复用已验证的 DeltaMusic Python 代码。
- **Python 集成：** 评估 Chaquopy；只有在依赖和原生库兼容性验证通过后才确定。
- **地图数据：** 保留现有 NBT、Subchunk、Chunk 和实体构建逻辑。
- **LevelDB：** 现有 C++ 工具直接使用 LevelDB API；评估 Android NDK 原生构建与存储适配，不重写地图生成引擎。
- **APK 构建：** GitHub Actions 自动构建；签名配置通过安全 Secrets 管理，不提交密钥。

## 已有引擎成果（历史验证）

以下成果来自原 Termux / Minecraft Bedrock 开发环境，不代表已在本仓库迁移后重新测试：

- MIDI 多轨解析、自适应分析、音色感知映射与触发调度脚本。
- Subchunk 编解码、Palette 编辑与 NBT 实体处理。
- 1555 条 Subchunk 记录解码再编码，失败 0、字节差异 0。
- Music Block Entity 写入、音高 0–24、短脉冲、连续重复触发测试通过。
- 四路启动扇出与四轨歌曲实机播放通过。
- 64-Chunk 扩展通过 Minecraft Bedrock 1.26.51 实机验证。
- 已有 C++ LevelDB 写入器和数据库检查工具，以及成功生成的 MCWORLD 测试产物。

历史验证与迁移后的回归测试必须分开记录。结构检查不等同于游戏内播放测试。

## 当前状态

- [x] 创建 GitHub 项目仓库与基础文档。
- [x] 确定应用名称、计划包名和 APK 文件名。
- [x] 完成 Termux 环境、依赖、源码目录初步盘点。
- [x] 确认现有 C++ LevelDB 工具使用 LevelDB 原生 API。
- [ ] 将经过筛选的核心源码迁入本仓库。
- [ ] 建立可复现的依赖清单与核心回归测试。
- [ ] 验证 Python 运行时及 LevelDB 在 Android ABI 上的兼容性。
- [ ] 建立 Kotlin / Compose Android 工程。
- [ ] 接入文件选择、模板导入、转换任务和 MCWORLD 导出。
- [ ] 建立自动构建与测试工作流。
- [ ] 在目标手机上完成 APK 安装、转换和游戏内导入验证。

## 源码与授权

本仓库暂不添加开放源代码许可证。除适用法律另有规定外，仓库内容仍由权利人保留所有权；未经权利人明确许可，不应将其复制、修改、再分发或用于商业用途。

## 文档

- [项目路线图与迁移计划](docs/PROJECT_PLAN.md)
- [歌曲专用地图构建进度](docs/SONG_BUILD_PROGRESS.md)
- [源码迁移审计](docs/SOURCE_MIGRATION_AUDIT.md)
- [测试矩阵](docs/TEST_MATRIX.md)

## 重要说明

本项目目前尚未发布可用版本。任何 APK 文件名、包名和功能列表在完成实现与测试前均属于计划信息，不代表对应功能已经交付。
