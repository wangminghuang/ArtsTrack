# ArtsTrack

Android 应用工程，目前处于 **Jetpack Compose 脚手架阶段**：仓库里只有 Android Studio 模板生成的界面与主题代码，业务功能尚未开始实现。

这份 README 先交代清楚“现在有什么、怎么跑起来、接下来打算做什么”，避免打开项目后面对一堆模板文件无从下手。

## 当前状态

| 项 | 情况 |
| --- | --- |
| 仓库内容 | 单模块 Android 工程（`:app`），初始提交 1 次 |
| 界面 | `MainActivity` 中一个 `Scaffold` + `Greeting` 文本，显示 `Hello Android!` |
| 主题 | `ui/theme/` 下 Material3 的 `Color.kt`、`Theme.kt`、`Type.kt` |
| 业务代码 | 无，尚未实现任何数据层、网络层或页面 |
| 测试 | 模板自带 `ExampleUnitTest`、`ExampleInstrumentedTest` 各一个 |

包名 `com.museflower.artstrack`，应用名 `ArtsTrack`，从命名看方向是艺术作品 / 收藏相关的追踪工具，具体功能待定。

## 技术栈与构建配置

| 项 | 取值 |
| --- | --- |
| 语言 | Kotlin 2.2.10 |
| UI | Jetpack Compose（BOM 2026.02.01）+ Material3 |
| 构建工具 | Gradle + Android Gradle Plugin 9.6.0-alpha02 |
| 编译 / 目标 SDK | 37（Android 17 预览线） |
| 最低 SDK | 26（Android 8.0） |
| Java 兼容级别 | Java 11 |
| 其他 | `enableEdgeToEdge()`、Compose Preview、`androidx.lifecycle` |

依赖统一在 `gradle/libs.versions.toml` 中管理版本，`app/build.gradle.kts` 只引用别名，升级时改 toml 即可。

## 目录结构

```text
ArtsTrack/
├── app/
│   ├── build.gradle.kts                 # 模块配置、Compose、release 优化与依赖
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/museflower/artstrack/
│       │   │   ├── MainActivity.kt      # 唯一的 Activity，模板示例界面
│       │   │   └── ui/theme/            # Color / Theme / Type
│       │   ├── keepRules/rules.keep     # release 压缩保留规则
│       │   └── res/                     # 图标、颜色、字符串、备份规则
│       ├── test/                        # 本地单元测试（模板）
│       └── androidTest/                 # 仪器测试（模板）
├── gradle/
│   ├── libs.versions.toml               # 版本目录
│   └── wrapper/                         # Gradle Wrapper
├── build.gradle.kts / settings.gradle.kts / gradle.properties
└── gradlew / gradlew.bat
```

## 构建与运行

前置：Android Studio（支持 AGP 9.x 的版本）与 JDK 17 及以上；SDK 37 平台与 Build Tools 需在 SDK Manager 中安装。

```bash
# 命令行构建 Debug 包
./gradlew assembleDebug

# 装到已连接的设备或模拟器
./gradlew installDebug

# 跑模板单元测试
./gradlew test
```

Windows 下把 `./gradlew` 换成 `gradlew.bat`。

release 构建开启了代码优化，作用域限定 `androidx.**`、`kotlin.**`、`kotlinx.**`，额外规则写在 `app/src/main/keepRules/rules.keep`。

## 后续规划（尚未实现）

下面只是建议路线，仓库里目前没有任何对应代码：

1. 数据层：用 Room 建实体与 DAO，先落“作品 / 作者 / 收藏记录”三张表
2. 列表与详情：Compose 列表页 + 详情页，导航用 Navigation Compose
3. 图片：本地相册选图（Photo Picker）+ 缩略图缓存
4. 组织与检索：标签、搜索、按时间/作者筛选
5. 数据出口：导出为 JSON / CSV，或备份到本地目录

## 已知问题

- 模板示例代码未清理：`Greeting`、`GreetingPreview` 与两个 `Example*Test` 仍在，正式开发前建议删掉。
- AGP 使用的是 `9.6.0-alpha02` 预览版，接口可能变动，升级 Android Studio 时注意兼容性。
- 没有任何业务代码与真实测试，也没有 CI 配置。
- 仓库未声明开源许可证，如需对外分发请先补 `LICENSE`。
