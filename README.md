# qBittorrent Helper

qBittorrent 桌面工具，为 qBittorrent 提供 Tracker 批量替换、数据自动备份与恢复、开机静默启动、系统托盘、主题跟随与全局日志。替换只改域名、保留路径与 passkey；备份支持自定义间隔与保留份数，清理前二次确认。

## 下载最新版

打开本仓库的 [Releases 页面](https://github.com/DYZY-EX/qBittorrentHelper/releases)，下载最新版本下的两个文件之一：

| 文件 | 说明 |
|---|---|
| `qBittorrentHelper_Setup_x64_<版本>.exe` | 安装包，当前用户安装（免管理员），可卸载 |
| `qBittorrentHelper_Portable_x64_<版本>.zip` | 便携包，解压即用，不写注册表、不建快捷方式 |

## 界面预览

### Tracker 批量替换

![Tracker 替换页](images/tracker-v2.png)

### 备份与恢复

![备份与恢复页](images/backup-v15.png)

## 运行环境

- Windows 10 1809（build 17763）及以上 / Windows 11
- **.NET 10 Desktop Runtime**（x64，[微软官方下载](https://dotnet.microsoft.com/download/dotnet/10.0)）
- **Windows App Runtime 2.7**（[微软官方下载](https://aka.ms/windowsappruntimeinstall)）
- x64 架构
- 技术栈：**.NET 10**（SDK `10.0.404`）+ **Windows App SDK `2.7.0`** + WinUI 3

两个运行时缺任何一个都会导致程序无法启动，请先安装再运行。

## 功能一览

- **Tracker 批量替换**：只替换 announce 域名，路径与 passkey 原样保留；改前备份、MD5 校验、原子写回、失败回滚。
- **数据自动备份**：自定义间隔与保留份数，显示下次备份时间；清理旧备份前有清单预览和二次确认。
- **开机静默启动**：登录 Windows 后只驻留托盘、不弹主窗口，后台照常备份。
- **系统托盘**：右键打开主窗口 / 开机静默启动 / 关闭到托盘 / 退出，适配深浅主题与 4K。
- **全局日志**：汇总所有操作，支持导出与清空。

## 使用说明

首次运行请在「设置」页指定 qBittorrent 的 `BT_backup` 目录（默认 `%LOCALAPPDATA%\qBittorrent\BT_backup`）。建议先用「单种子测试模式」验证，再执行批量替换。执行替换 / 恢复前请完全退出 qBittorrent。

## 安全与许可

- 本工具不联网、不上传任何数据，种子与 passkey 仅在本机处理。
- 问题反馈请在本仓库提 Issue；安全问题请勿公开披露细节。
