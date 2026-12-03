# Atria iOS 17 · 简体中文版

Atria 的 iOS 17 非官方移植分支（原作者 ren7995，iOS 17 修复与维护 s-gdn），本仓库为**完整简体中文汉化版**。

- 插件本体：`me.lau.atria`，版本 `1.4.2-cn2`，rootless（Dopamine 3 / roothide）
- 已汉化：设置面板全部条目与说明、编辑器设置名、3D 触控快捷菜单、首次引导浮层、欢迎语、启动页、导入/导出弹窗
- 仅确认支持 iOS 17.1.1 - 17.3.1；iOS 18 及以上会崩溃进入安全模式

## 下载安装

直接下载：[Atria_1.4.2-cn2_iphoneos-arm64.deb](https://github.com/mingzi88066/Atria-iOS17-CN/releases/download/v1.4.2-cn2/Atria_1.4.2-cn2_iphoneos-arm64.deb)

在 Sileo / Zebra 中安装该 deb，或命令行：

```bash
dpkg -i me.lau.atria_1.4.2-cn2_iphoneos-arm64.deb
killall -9 SpringBoard
```

> 这是 rootless 插件（`.deb`），不是 IPA。越狱设备请用包管理器安装；
> 若你确实需要 IPA，必须把 dylib 注入到宿主 App，属于另一套方案。

### 关于 arm64e

iOS 15 起「设置」App 以 arm64e 运行，它加载的偏好组件（PreferenceBundle）必须是 arm64e 切片，
否则会报：

```
incompatible architecture (have 'arm64', need 'arm64e')
```

`1.4.2-cn1` 及更早版本只有 arm64 切片，因此在 A12 及以上设备上设置面板无法打开。
`1.4.2-cn2` 已修复，两个二进制均为 **arm64 + arm64e 双架构**：

| 组件 | 架构 | 说明 |
|---|---|---|
| `Atria.dylib` | arm64 + arm64e | 注入 SpringBoard |
| `AtriaPrefs` | arm64 + arm64e | 偏好面板，必须含 arm64e |

arm64e 切片的 cpusubtype 为 `0x80000002`（正版 arm64e ABI，非伪装标记），
由 macOS runner 上的 Xcode 16.4 + Theos 原生编译产出。

### 依赖

偏好面板使用 `HBColorPickerTableCell`，链接 `@rpath/libcolorpicker.dylib`。
若设置面板打不开且日志提示找不到该镜像，安装 `libcolorpicker` 包即可。

## 使用

1. 3D 触控桌面图标，或在壁纸空白处连点三下，呼出 Atria 编辑器
2. 拖动滑块实时预览，点按滑块下方数值可输入精确值
3. 点按编辑器上的「仅第 N 页」图标，可只修改当前页布局
4. 更多开关在「设置 → Atria」中

## 构建

仓库自带 GitHub Actions 工作流 `.github/workflows/build.yml`（macOS 15 runner + Xcode 16.4 + Theos）：

1. 打开 Actions 页面，选择 `Atria macOS baseline`
2. `Run workflow`（或推送后手动触发）
3. 跑完后在 Artifacts 下载 `atria-ios17-baseline-*`

工作流会校验两个二进制都含 `arm64` 与 `arm64e` 切片，缺失即失败，
同时把架构、加载命令、依赖库、SHA-256 输出到 `build-report/`。

本地构建需要 macOS + Xcode + Theos：

```bash
export THEOS=~/theos
make clean package FINALPACKAGE=1
```

> Linux 上也能用 Theos + ld64.lld 交叉编译，但 lld 不会正确写入 arm64e 的
> cpusubtype，产物只能通过修改 Mach-O 头伪造架构标记——这种方式无法通过
> `dlopen_preflight` 之外的其他校验，**不建议用于发布**。

---

# Atria iOS 17 (upstream)

Unofficial port of Atria to iOS 17 versions.

iOS 18-26 currently not supported, will crash to safe-mode.

The resulting package is intended for rootless / roothide jailbreaks.
Compatibility has only been confirmed on iOS 17.1.1 - 17.3.1

All credits go to the original creator ren7995, iOS 17 fixes by s-gdn.
