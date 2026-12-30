# 红石音乐地图生成器
# Redstone Music Map Generator

将 MIDI 音乐转换为 Minecraft Bedrock Edition 可导入的红石音乐地图（`.mcworld`）的离线 Android 应用。

> 当前仓库处于项目初始化与源码迁移阶段。应用界面、Android 工程和转换核心尚未全部迁入，因此目前还不能构建可用 APK。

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
- **LevelDB：** 单独审查 Android 原生兼容性；必要时只替换存储适配层，不重写地图生成引擎。
- **APK 构建：** GitHub Actions 自动构建；签名配置通过安全 Secrets 管理，不提交密钥。

## 开发原则

1. 不覆盖或重写已经通过验证的地图数据编码与写入逻辑。
2. 迁移时保留原始测试样本、哈希值和测试报告。
3. 区分结构校验通过与 Minecraft 游戏内实机播放通过。
4. 新增 Android 适配层必须有独立测试，不能用空实现冒充已接入功能。
5. 默认离线运行；不要求用户注册账号或连接服务器。
6. 未提供签名密钥时，CI 可以构建未签名调试 APK；正式发布签名另行配置。

## 当前状态

- [x] 创建 GitHub 项目仓库。
- [x] 确定应用名称、计划包名和 APK 文件名。
- [ ] 从 Termux 的 `~/DeltaMusic/` 迁移源码。
- [ ] 完成 Python 依赖与 Android ABI 兼容性审计。
- [ ] 验证 LevelDB Android 适配方案。
- [ ] 建立 Kotlin / Compose Android 工程。
- [ ] 接入 MIDI 解析、音轨编辑和地图转换流程。
- [ ] 建立自动构建与测试工作流。
- [ ] 在目标手机上完成 APK 安装、转换和游戏内导入验证。

## 源码与授权

本仓库暂不添加开放源代码许可证。除适用法律另有规定外，仓库内容仍由权利人保留所有权；未经权利人明确许可，不应将其复制、修改、再分发或用于商业用途。

## 文档

- [项目路线图与迁移计划](docs/PROJECT_PLAN.md)

## 重要说明

本项目目前尚未发布可用版本。任何 APK 文件名、包名和功能列表在完成实现与测试前均属于计划信息，不代表对应功能已经交付。
