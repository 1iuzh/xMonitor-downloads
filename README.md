# xMonitor

**任务栏上的小晴雨表。** 原生 Rust · Windows 10/11 x64。

官网：[https://liuzhangbin.com/creative/xMonitor/](https://liuzhangbin.com/creative/xMonitor/)

## 下载

当前正式版：**v1.12.1**（2026-12-25）· [查看本次 Release](https://github.com/1iuzh/xMonitor-downloads/releases/tag/v1.12.1) · [全部 Releases](https://github.com/1iuzh/xMonitor-downloads/releases)

| Release asset | 对应本地文件 | 说明 |
| --- | --- | --- |
| [xMonitor-portable-v1.12.1.zip](https://github.com/1iuzh/xMonitor-downloads/releases/download/v1.12.1/xMonitor-portable-v1.12.1.zip) | `xMonitor-便携版-v1.12.1.zip` | **推荐**。根目录只含 `xMonitor.exe`、`font\`、`docs\`，解压即用。 |
| [xMonitor-full-project-v1.12.1.zip](https://github.com/1iuzh/xMonitor-downloads/releases/download/v1.12.1/xMonitor-full-project-v1.12.1.zip) | `xMonitor-完整项目资料-v1.12.1.zip` | 完整源码、中文文档、测试报告与界面预览。 |

> GitHub Releases 的 asset 文件名只支持 ASCII，因此上传时文件名为 `xMonitor-portable-v1.12.1.zip` / `xMonitor-full-project-v1.12.1.zip`；在 Release 页面显示的中文标签为 `xMonitor-便携版-v1.12.1.zip` / `xMonitor-完整项目资料-v1.12.1.zip`，内容与本地文件逐字节一致。下载链接一律以本仓库 Releases 为准。

### SHA-256 校验

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `xMonitor-portable-v1.12.1.zip`（便携版） | 1,168,311 | `36fa322fcef423361375e985dd5fd8f2226fec1afda1075a629121fb89d0ec08` |
| `xMonitor-full-project-v1.12.1.zip`（完整资料） | 6,141,595 | `7aa1754abe8c3c1c1f885c9b3b2204a4514f20dd99e9ced7ac0f289a5215c6ce` |
| 包内 `xMonitor.exe` | 1,459,712 | `d67166d5c1078e92b276a9d23ad95a61ac32baa14a1593a698d2e157cd52a6f7` |

## 安装与使用

1. 下载并解压 `xMonitor-portable-v1.12.1.zip` 到有写入权限的普通文件夹（不要直接在压缩包内运行）。
2. 运行 `xMonitor.exe`。首次运行会在程序目录创建 `data\`，保存设置 `settings.json`、流量账本 `history.json`、更新检查结果 `update.json` 等；严格便携，不写入 AppData。
3. 默认在任务栏嵌入监控条并展开仪表盘；右键面板/托盘图标可打开设置（托盘图标默认隐藏，可再次运行 `xMonitor.exe` 唤出主界面）。

## 自动检查更新

- 从 **v1.12.0** 起支持自动检查更新，默认开启：启动约 3 秒后检查一次，运行期间成功每 24 小时再查，失败每 1 小时重试；可在「设置 → 更新」关闭或点击「立即检查」。
- 检查只请求本仓库的 GitHub Releases latest 接口，读取最新正式版本号等公开信息；不上传设备信息、流量历史或使用数据；不自动下载或安装。
- 发现比当前版本更高的正式版（非 prerelease/draft）时：「设置 → 更新」显示“发现新版本”与【下载新版本】，仪表盘/设置/历史页脚左侧出现【发现新版本 · 查看】。两者打开对应 GitHub Release 页，由你自行下载。
- 没有可下载的新版本时，「设置 → 更新」右侧【打开发布页】打开官网 https://liuzhangbin.com/creative/xMonitor/ 。
- 手动更新：退出 xMonitor，用新版 `xMonitor.exe` 替换旧文件（保留 `data\` 与 `font\`）；或解压新版到新目录。历史流量与设置保存在 `data\`，不随替换丢失。
- 若本仓库尚无正式 Release，检查会显示“暂无可用版本”，这不是故障。

## 发布约定（维护者）

- 在 [Releases](https://github.com/1iuzh/xMonitor-downloads/releases) 新建**正式** Release（不要勾选 “Set as a pre-release”）；Tag 使用 SemVer，且高于用户当前版本，例如 `v1.12.2`、`v1.13.0`。
- 上传 `xMonitor-便携版-vX.Y.Z.zip` 作为 Release asset。应用只读 `/releases/latest` 返回的 tag，不读取仓库根目录的 zip；仅在仓库根目录上传文件不会触发更新提示。
- v1.12.0/v1.12.1 用户看到本 Release（v1.12.1）为“已是最新版本”；发布更高的正式版本后，无需改代码或重新发版即可自动提示更新。

## 许可

xMonitor 代码采用 MIT License；内置字体 JetBrains Mono、Noto Sans Mono 采用 SIL Open Font License 1.1。完整许可原文随便携版 `docs\` 与完整资料包一并分发。
