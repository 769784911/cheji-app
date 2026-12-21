# cheji-app — 安卓 4.2.2 车机 App 模板

给 18 款吉利远景（安卓 4.2.2 / API 17）用的最小可编译工程：
用 GitHub Actions 云端编译出 APK，下载后拷 U 盘装到车机。

## 一键出包

每次 push 到 `main`，Actions 自动编译：

- 构建产物：仓库 **Releases → latest → app-release.apk**
  直链：https://github.com/769784911/cheji-app/releases/download/latest/app-release.apk
- 也可在 **Actions → build-apk → 最新一次 → Artifacts** 下载 `cheji-app-apk.zip`

改完代码想重新出包：直接改文件并 commit/push，等 2~3 分钟即可。

## 装到车机

1. 把 `app-release.apk` 拷进 U 盘（FAT32）
2. 车机插 U 盘 → 文件管理 → 点 APK 安装
3. 若提示「未知来源」：设置 → 安全 → 勾选「未知来源」
4. 装完打开「车机模板」图标，看到本机 Android 版本就成功了

## 兼容性硬规矩（别踩）

| 项 | 值 | 说明 |
|---|---|---|
| minSdk | **17** | 4.2.2 是 API 17，别改高 |
| targetSdk | 19~22 | 别用 31+，会触发 AndroidX 强制要求 |
| 依赖 | **不用 AndroidX / Compose / Kotlin** | 它们最低要 Android 5.0+ |
| 界面 | 系统原生控件（`android.widget.*`） | 构造代码写界面，不依赖 appcompat |
| 网络 | `HttpURLConnection` / OkHttp 老版本 | 系统根证书很老，HTTPS 站点可能握手失败；WebView 是 Chromium 30，别用网页套壳 |
| 签名 | 仓库自带 `keystore.p12`（v1 签名） | Android 4.2.2 只认 v1 签名；同一密钥才能覆盖升级 |

## 目录

```
app/src/main/java/com/cheji/app/MainActivity.java   ← 主程序，改这里
app/src/main/AndroidManifest.xml                    ← 权限/页面声明
app/build.gradle                                    ← minSdk/版本号(versionCode 每次 +1 才能覆盖安装)
keystore.p12                                         ← 签名密钥（密码 android / 别名 cheji）
.github/workflows/build.yml                          ← 自动编译流程
```

## 编译环境（已验证）

GitHub Actions 跑的是：**JDK 17 + Gradle 7.6.4 + AGP 7.4.2 + compileSdk 33**。
别升 AGP 8（对超低 minSdk 不友好），也别把 JDK 降回 11（runner 的 sdkmanager 16 要 JDK 17）。
`android-actions/setup-android@v3` 已弃用（它的 `tools` 包已从 SDK 仓库下架），流程里改成直接调 runner 自带的 sdkmanager。
注意 Release 直链可能被 GitHub CDN 缓存拿到旧包，急用就看 Actions 的 Artifacts。

## 本地编译（可选）

装了 JDK 11 + Android SDK 33 的机器上：

```
./gradlew assembleRelease
```

没装的直接用 GitHub Actions，不用管环境。
