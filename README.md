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

> **arm64e 说明**：iOS 15 起「设置」App 以 arm64e 运行，偏好组件（PreferenceBundle）
> 必须是 arm64e 切片，否则会报 `incompatible architecture (have 'arm64', need 'arm64e')`。
> 本版本已修复该问题。

## 使用

1. 3D 触控桌面图标，或在壁纸空白处连点三下，呼出 Atria 编辑器
2. 拖动滑块实时预览，点按滑块下方数值可输入精确值
3. 点按编辑器上的「仅第 N 页」图标，可只修改当前页布局
4. 更多开关在「设置 → Atria」中

## 构建

仓库自带 GitHub Actions 工作流（macOS runner + Theos）：

1. 打开 Actions 页面，启用工作流
2. 手动运行 `Atria macOS baseline`
3. 在 Artifacts 中下载 `.deb`

本地构建需要 macOS + Xcode + Theos，或 Linux 版 Theos 工具链：

```bash
export THEOS=~/theos
make clean package FINALPACKAGE=1
```

---

# Atria iOS 17 (upstream)

Unofficial port of Atria to iOS 17 versions.

iOS 18-26 currently not supported, will crash to safe-mode.

The resulting package is intended for rootless / roothide jailbreaks.
Compatibility has only been confirmed on iOS 17.1.1 - 17.3.1

All credits go to the original creator ren7995, iOS 17 fixes by s-gdn.
