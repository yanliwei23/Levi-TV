# Levi TV

基于 TVBox 开源项目二次打包的安卓电视盒子直播/点播应用。

> 全新图标、内置默认数据源，开箱即用。

## 简介

Levi TV 是一款运行在 Android TV / 电视盒子上的视频聚合应用，完整保留原版 TVBox 的全部功能，并做了以下定制：

- 🔧 更换为全新的 Levi TV 应用图标
- 🔗 内置默认「配置地址」与「数据源地址」，安装后首次启动即可直接加载数据源

## 下载

最新版本 APK 请在 [Releases](https://github.com/yanliwei23/Levi-TV/releases) 页面下载。

> 文件名格式：`Levi TV（YYMMDD）.apk`，例如 `Levi TV（261214）.apk`。
> 每次更新都会带当天日期，便于区分版本。

## 安装方法

1. 从 [Releases](https://github.com/yanliwei23/Levi-TV/releases) 下载最新日期的 APK；
2. 将 APK 拷贝到 U 盘，插入电视/盒子，用文件管理器安装；
3. 或通过 ADB 安装：

```bash
adb install "Levi TV（261214）.apk"
```

> ⚠️ 若设备上已安装过原版 TVBox（签名不同），请先卸载原版，否则会因签名冲突导致安装失败。

## 默认数据源

- **配置地址（接口地址）**：`https://raw.giteeusercontent.com/yanliwei23/levi/raw/master/master_local.json`
- **数据源地址**：`https://raw.giteeusercontent.com/yanliwei23/levi/raw/master/master_local.json`

首次启动应用后，「设置 → 配置地址」与「数据源地址」会自动填入上述地址。
如需切换其他数据源，可在设置页面手动修改。

## 应用信息

| 项目 | 值 |
|------|-----|
| 包名 | `com.github.tvbox.osc.jun` |
| 应用名称 | Levi TV |
| 版本号 | 1 |
| 版本名 | 20261111-1518 |
| 最低系统 | Android 4.4（API 19） |
| 目标系统 | Android 9.0（API 28） |

## 免责声明

本项目仅用于学习与技术交流，请勿用于任何商业用途或侵犯第三方权益。
视频内容与数据源均来自网络，与本项目无关。

## 致谢

- [TVBox](https://github.com/o0HalfLife0o/TVBoxOSC) 开源项目
