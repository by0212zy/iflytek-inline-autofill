# 讯飞输入法 · 键盘内嵌自动填充建议（Xposed 模块）

一个基于 [libxposed API 102](https://github.com/libxposed/api) 的 LSPosed 模块，为**讯飞输入法（含小米定制版）**补齐 Android 原生「内联自动填充（Inline Autofill）」能力：密码管理器（1Password / Bitwarden / KeePassDX / Google 密码管理工具等）的建议条会直接**内嵌显示在键盘候选栏内**，点击即可填充，不再退化为悬浮弹窗。

> 本项目针对讯飞输入法适配，核心实现源自开源项目 [KeyFill](https://github.com/zrmugua/keyfill)（Apache-2.0），并精简为讯飞专用构建。

## 功能

- 在 `system_server` 为讯飞输入法打开 `mInlineSuggestionsEnabled` 内联能力
- 在输入法进程注入 `InlineSuggestionsRequest` 请求与 `InlineSuggestionsResponse` 响应回调
- 将建议条挂载到讯飞候选栏（`CandidateNext` / 智慧栏 / 经典顶栏与 FIGI / 小米版皮肤主题）
- 跟随系统深浅色与输入法皮肤自动重绘
- 打字 / 展开面板时自动避让，保留原生入口图标

## 适配目标

| 输入法 | 包名 |
| :--- | :--- |
| 讯飞输入法 | `com.iflytek.inputmethod` |
| 讯飞输入法小米版 | `com.iflytek.inputmethod.miui` |

## 环境要求

- Android 13 – 17（API 33+）
- 支持 libxposed API 102 的 Xposed 框架（如新版 LSPosed）
- 已配置支持内联自动填充的密码管理器

## 安装与配置

1. 安装本模块 APK。
2. 在 LSPosed 中启用模块，勾选作用域：**系统框架（`android`）** + 正在使用的讯飞输入法（`com.iflytek.inputmethod` 或 `com.iflytek.inputmethod.miui`）。
3. 重启设备（或重载对应进程）。
4. 在系统设置中确认自动填充服务与默认输入法配置正确。

## 工作原理

1. **系统侧**：`AutofillModule` 拦截 `InputMethodInfo` 构造，为目标讯飞输入法开启 `mInlineSuggestionsEnabled`；`InlineThemeRenderer` 同步深浅色渲染。
2. **输入法侧**：通过 `ActivityThread.handleCreateService` 注入 `mInlineSuggestionSessionController` 的请求/响应回调；`KeyboardInlineUi` + `IflytekToolbar` 将远程 `InlineSuggestion` Surface 挂载至候选栏顶栏。

## 本地构建

```bash
# 依赖 JDK 17+ 与 Android SDK（compileSdk 35）
gradle assembleDebug
# 输出：app/build/outputs/apk/debug/app-debug.apk
```

## 许可

本项目基于 [Apache License 2.0](LICENSE) 开源。核心实现版权归原作者所有（见 [KeyFill](https://github.com/zrmugua/keyfill)）。
