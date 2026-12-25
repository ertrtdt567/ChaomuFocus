# 第三方许可说明

本仓库的 [MIT 许可证](LICENSE) 适用于项目原创部分。已有的第三方代码、工具和资源保留各自的版权及许可声明。

## 随仓库提供的构建工具

仓库包含 Gradle Wrapper 的启动脚本和引导程序。脚本中的原始声明保留如下：

- [gradlew](gradlew) — Copyright © 2015 the original authors.
- [gradlew.bat](gradlew.bat) — Copyright 2015 the original author or authors.

Gradle 使用 [Apache License 2.0](licenses/Apache-2.0.txt)。[Wrapper 配置](gradle/wrapper/gradle-wrapper.properties)指定下载 Gradle 9.4.1。完整发行包所含组件的许可见 [Gradle 9.4.1 上游许可清单](https://github.com/gradle/gradle/blob/v9.4.1/LICENSE)。

## 应用与测试所用的主要依赖

| 组件 | 用途 | 上游许可 |
| --- | --- | --- |
| AndroidX Core、Activity、Lifecycle、Jetpack Compose、Material 3 | Android 平台支持、界面与生命周期 | [Apache-2.0](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt) |
| kotlinx.coroutines | 计时协程中的延时操作 | [Apache-2.0](https://github.com/Kotlin/kotlinx.coroutines/blob/master/LICENSE.txt) |
| JUnit 4.13.2 | 本地单元测试，配置为 `testImplementation` | [EPL-1.0](https://github.com/junit-team/junit4/blob/r4.13.2/LICENSE-junit.txt) |

## 分发前检查

以上清单依据[构建脚本](app/build.gradle.kts)、[版本目录](gradle/libs.versions.toml)和源码中的引用整理，未逐项核验最终 APK 内的全部传递依赖与资源。

- 分发源码时，保留仓库中的版权声明、许可证及第三方文件原有的许可头。
- 分发 APK 前，可在 Windows 项目根目录运行 `.\gradlew.bat :app:dependencies --configuration releaseRuntimeClasspath` 查看发布版本的依赖树，再结合实际打包内容核对各组件及资源要求随附的许可证、版权和 NOTICE 声明。
- 升级依赖或引入第三方代码、图标和字体时，同步更新本说明。
