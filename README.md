# 三角洲开箱模拟器（Android）

一个纯离线 Android WebView 小程序，只有四地图开箱玩法：零号大坝、长弓溪谷、巴克什、航天基地。包含单抽/五连/十连、虚拟哈夫币、物资仓库、出售和记录。

## 用 Android Studio 生成 APK
1. 安装 Android Studio（建议当前稳定版）及 Android SDK 35。
2. Android Studio 选择 **Open**，打开本项目文件夹 `DeltaForceLootSimulator`。
3. 等待 Gradle Sync 完成。
4. 选择 **Build > Build Bundle(s) / APK(s) > Build APK(s)**。
5. APK 通常生成在 `app/build/outputs/apk/debug/app-debug.apk`。

也可在项目根目录运行：

```bash
gradle assembleDebug
```

需要本机安装 Android SDK 和 Gradle。此项目为粉丝创作的离线模拟器，非官方游戏客户端，不使用官方素材或账号系统。
