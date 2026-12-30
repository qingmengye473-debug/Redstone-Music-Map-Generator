# 项目路线图与源码迁移计划

## 0. 当前基线

仓库初始阶段只有项目说明文件。转换核心仍位于开发者手机 Termux 的 `~/DeltaMusic/`，尚未迁移到本仓库。

应用目标：
- 名称：红石音乐地图生成器 / Redstone Music Map Generator
- applicationId 计划值：`com.delta.redstonemusic`
- APK 文件名计划值：`RedstoneMusicMapGenerator.apk`
- 离线处理 MIDI，输出 Minecraft Bedrock `.mcworld`

## 1. 源码迁移审计（第一优先级）

从 Termux 取得以下信息后再迁移，避免凭空创建或覆盖文件：

1. 完整目录树（至少 3 层）。
2. Python 版本、pip 版本和依赖清单。
3. `scripts/` 下脚本清单及各脚本入口。
4. 模板文件、测试样本和输出文件的目录分布。
5. LevelDB Python 包及其原生库来源。
6. 现有测试脚本和测试结果。

迁移时应排除大型临时输出、虚拟环境、缓存和个人数据；对需要保留的模板与测试样本单独确认。

## 2. 保留已验证的转换核心

历史开发记录中已有以下通过项目，迁移后必须复测，不能直接把历史结果当作新仓库的 CI 结果：

- Subchunk 编码器：1555 条记录解码/编码往返，失败 0、字节差异 0。
- Music Block Entity 的 NBT 写入与坐标/note 字段验证。
- 音高 0–24 测试。
- 短脉冲与连续重复触发测试。
- 四路启动扇出测试。
- 四轨歌曲游戏内播放测试。
- 64-Chunk 扩展的 Bedrock 1.26.51 实机验证。

迁移后建立回归测试清单，并保留原始测试输入及可核验的输出摘要。结构校验和游戏内播放验证必须分别记录。

## 3. Android 兼容性验证

优先审计纯 Python 依赖；重点风险是 LevelDB 的原生绑定和 Android ABI。

候选方案：
- Kotlin + Jetpack Compose 作为 Android 界面和任务管理层。
- Python 核心通过 Android Python 运行时调用，但需先验证依赖能否安装和运行。
- 如果 LevelDB 绑定不兼容，只替换 LevelDB 访问适配层，保留已经验证的 NBT、Subchunk、Chunk 和地图布局逻辑。
- Android 文件选择和导出使用 Storage Access Framework。

不能在完成兼容性验证前承诺所有 Termux Python 包都能直接在 APK 中运行。

## 4. 建议目录结构（迁移目标，不代表已创建）

```text
Redstone-Music-Map-Generator/
├── app/                       # Kotlin / Compose Android app
├── core/
│   ├── python/                # 迁移后的 Python 转换核心
│   └── tests/                 # 核心回归测试
├── docs/
│   ├── PROJECT_PLAN.md
│   └── TEST_MATRIX.md
├── .github/
│   └── workflows/             # Android build / test workflows
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── .gitignore
└── README.md
```

## 5. 功能开发顺序

1. **可构建的 Android 空壳：** 文件选择、模板列表、任务状态、导出入口。
2. **MIDI 分析：** 轨道、乐器、音符数、音域和时长信息。
3. **音轨编辑：** 启停、映射、音高、时间缩放、轨道位置与并发参数。
4. **地图转换：** 模板检查、NBT/Chunk/Subchunk 写入、LevelDB、MCWORLD 打包。
5. **批量任务：** 首版串行队列，避免手机内存和 CPU 压力过大。
6. **校验与报告：** 写入检查、实体坐标/note 检查、压缩包结构检查、SHA-256。
7. **发布：** 固定签名、版本号和升级验证。

## 6. 发布与安全

- 不将 keystore、密码、访问令牌或个人配置提交到 Git。
- GitHub Actions 使用 Secrets 保存正式签名配置。
- 未配置签名 Secrets 时，不应让发布工作流伪装成正式签名发布。
- 发布前在目标 Android 设备上安装测试，并验证升级安装不会要求卸载旧版本。
- 仓库暂不添加开放源代码许可证；除非权利人另行决定，不擅自添加 MIT、GPL 等许可证。
