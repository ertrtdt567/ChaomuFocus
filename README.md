# 朝暮专注 · ChaomuFocus

一款用 Kotlin 和 Jetpack Compose 编写的 Android 专注计时应用。你可以给不同的学习任务设置专注和休息时间，完成后查看累计时长、每日目标和连续打卡天数。

## 先试一次两分钟的计划

1. 在首页点「+ 新建计划」，名称填「背单词」，专注时长和休息时长都填 1 分钟，循环次数填 1，点「保存计划」。
2. 在「我的计划」中点「开始专注」。保持应用在前台，等专注倒计时结束，应用会自动进入休息阶段。
3. 等休息倒计时也结束后，回到首页点「查看统计」。这次计划应新增一条记录，计入 **1 分钟专注时长**，并获得 **10 金币**。

每轮都包含一次专注和一次休息。最后一轮休息结束后，应用统一结算整份计划。休息时间不计入专注时长，中途紧急退出不会结算。

## 功能

| 功能 | 使用方法 |
| --- | --- |
| 计划管理 | 选用内置模板，或自定义专注时长（1–120 分钟）、休息时长（1–30 分钟）和循环次数（1–10 轮）。已保存的计划可以编辑或删除。 |
| 计时控制 | 查看当前阶段和轮次，暂停、继续或紧急退出。 |
| 目标与统计 | 设置每日目标，查看今日和累计专注时长、历史记录、连续打卡天数及成就等级。 |
| 金币与兑换 | 每完成一整份计划获得轮数 × 10 枚金币，可在兑换商城使用。 |

## 在本地运行

准备支持 Android Gradle Plugin 9.2.1 的 Android Studio、JDK 21 和 Android SDK Platform 36.1。运行设备最低为 Android 10（API 29）。

1. 克隆仓库，在 Android Studio 中打开包含 `settings.gradle.kts` 的项目根目录。
2. 等待 Gradle 同步完成，按提示安装缺少的 SDK 组件。项目使用 Gradle Wrapper 9.4.1。
3. 选择 `app` 模块和模拟器或真机，点击 **Run**。

在已配置好 Android SDK 和 JDK 的 Windows PowerShell 中，也可以直接构建调试包：

```powershell
git clone https://github.com/ertrtdt567/ChaomuFocus.git
Set-Location ChaomuFocus
.\gradlew.bat assembleDebug
```

构建成功后，APK 位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 数据与使用限制

- 计划、记录及设置通过 Android 的 SharedPreferences 保存在本机。清除应用数据会删除这些信息。
- 白名单用于在计时页提示可用应用，当前版本不会在系统层面拦截其他应用。
- 紧急退出密码以明文保存在应用的本地偏好设置中，仅用于减少误操作。请勿复用手机解锁密码或其他重要密码。

## 代码入口

- [MainActivity.kt](app/src/main/java/com/example/chaomufocus/MainActivity.kt) 中的 `ChaomuApp` 管理页面和数据，`FocusScreen` 负责倒计时与阶段切换，`saveAppData` 保存本地数据。
- [应用构建配置](app/build.gradle.kts) 和 [依赖版本目录](gradle/libs.versions.toml) 记录了 SDK 要求与依赖版本。

## 许可证

本项目原创代码和文档采用 [MIT 许可证](LICENSE)，版权归 ertrtdt567 所有。复制或分发本软件或其实质性部分时，请保留版权声明与许可声明。第三方组件适用各自的许可证，详见[第三方许可说明](THIRD_PARTY_NOTICES.md)。
