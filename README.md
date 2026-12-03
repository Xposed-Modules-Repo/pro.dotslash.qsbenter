# qsbenter

LSPosed / Xposed 模块，修改小米 HyperOS 全局搜索（`com.android.quicksearchbox`）：

- **回车打开第一个本机应用结果**，而不是跳到浏览器的搜索引擎结果页。
  走全局搜索自己的点击流程（`InterfaceApiImpl.handleClick`），点击统计与历史照常记录。
- **没有应用结果时回车不做任何事**，不再发起网页搜索。
- **屏蔽联网搜索**：拦截结果页 WebView 的联想词（`/searchapi/`）、App 内搜索（`/qsb/searchInApp`）、
  意图识别（`/qsb/getQueryIntention`）请求，只保留本机结果。
- **屏蔽埋点**：拦截 `tracking.miui.com`、Sentry、`onetrack.js`，并让原生 OneTrack / MiStat 的上报方法空操作。

> 结果页本身是从 `global-search.browser.miui.com` 加载的在线页面，所以不能直接给全局搜索断网，
> 否则整个结果页会报错；本模块只拦截搜索与埋点接口。

## 兼容性

在以下环境测试：

- HyperOS OS4.0.16.0.XBMCNXM，Android 17（平板）
- 全局搜索 10.0.0.96（`QuickSearchBoxPadMIUI15`）
- Vector（LSPosed 分支）v2.2 + NeoZygisk，KernelSU

全局搜索更新后 hook 点可能失效；失效时回车会恢复为原版行为，不会崩溃。

## 安装

1. 安装 APK，在 LSPosed 中启用模块，作用域勾选 **全局搜索**（`com.android.quicksearchbox`）。
2. 强行停止全局搜索（或重启）。

也可用 Vector CLI（root）：

```sh
/data/adb/lspd/cli scope set pro.dotslash.qsbenter com.android.quicksearchbox/0
/data/adb/lspd/cli modules enable pro.dotslash.qsbenter
am force-stop com.android.quicksearchbox
```

日志：`adb logcat -s QsbEnter`

## 构建

无 Gradle，直接用 `javac` + D8 + pyaxml 打包，可在 Termux / proot 中本机构建：

```sh
./build.sh        # 输出 out/qsbenter.apk
```

依赖（路径可用环境变量覆盖，见 `build.sh` 顶部）：

| 变量 | 说明 |
| --- | --- |
| `JAVA_BIN` | JDK 17+ 的 `bin` 目录 |
| `ANDROID_JAR` | 平台 `android.jar`（编译用，已测 API 30） |
| `XPOSED_JAR` | `de.robv.android.xposed:api:82`（仅编译） |
| `R8_JAR` | `com.android.tools:r8`（使用其中的 D8） |
| `PYTHON` | 装有 `pyaxml`、`lxml` 的 Python（编译二进制 Manifest） |
| `ZIPALIGN` / `APKSIGNER_JAR` | zipalign 与 apksigner |
| `KEYSTORE` / `KS_PASS` | 签名密钥；不存在时自动生成 |

Termux 自带的 `aapt` 无法解析 `android:` 属性，所以 Manifest 用 `mkmanifest.py`（pyaxml）编译。

## 实现要点

| Hook | 作用 |
| --- | --- |
| `suggestion.SuggestionsParse.parse` | 读取结果 JSON，记住每次查询第一个 `type == "local_app"` 的结果 |
| `ui.SearchActivityView.onSearchBtnClick` | 拦截回车/搜索按钮：有应用就打开，否则吞掉 |
| `WebViewClient.shouldInterceptRequest` | 拦截联网搜索与埋点请求 |
| `com.xiaomi.onetrack.OneTrack` / `com.xiaomi.stat.MiStat` | `track*` 方法空操作，`isDisable()` 返回 true |

## CI / Release

`.github/workflows/build.yml` 在 GitHub Actions（Ubuntu）上构建：

- push / PR：构建并上传 APK artifact。
- 推送 `v*` tag：额外创建 GitHub Release 并附上 APK。

签名密钥来自仓库 Secrets：`KEYSTORE_BASE64`（`base64 -w0 debug.keystore`）与 `KEYSTORE_PASSWORD`，
别名为 `key`。没有 Secrets（如 fork 的 PR）时用临时密钥签名。
