# xMonitor

**任务栏上的小晴雨表。** 原生 Rust · Windows 10/11 x64。

官网：[https://liuzhangbin.com/creative/xMonitor/](https://liuzhangbin.com/creative/xMonitor/)

## 下载

当前正式版：**v1.13.0**（2026-12-25）· [查看本次 Release](https://github.com/1iuzh/xMonitor-downloads/releases/tag/v1.13.0) · [全部 Releases](https://github.com/1iuzh/xMonitor-downloads/releases)

本仓库**只发布便携版**：

| Release asset | 页面中文标签 | 说明 |
| --- | --- | --- |
| [xMonitor-portable-v1.13.0.zip](https://github.com/1iuzh/xMonitor-downloads/releases/download/v1.13.0/xMonitor-portable-v1.13.0.zip) | `xMonitor-便携版-v1.13.0.zip` | **推荐下载**。根目录只含 `xMonitor.exe`、`font\`、`docs\`，解压即用。 |

> GitHub Releases 的 asset 文件名只支持 ASCII，因此上传时文件名为 `xMonitor-portable-v1.13.0.zip`；页面中文标签为 `xMonitor-便携版-v1.13.0.zip`，内容与本地便携包逐字节一致。下载链接一律以本仓库 Releases 为准。

### SHA-256 校验

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `xMonitor-portable-v1.13.0.zip`（便携版） | 1,275,946 | `9332b5d1423a44ed68298634ef2c2e68fdaa846e68a68dc593fd1e18778de2da` |
| 包内 `xMonitor.exe` | 1,644,544 | `e6249e1d1e55a5bed357f1728a3069e02b1f5703a54689a8ee117eac9814cd7c` |

## 安装与使用

1. 下载并解压 `xMonitor-portable-v1.13.0.zip` 到有写入权限的普通文件夹（不要直接在压缩包内运行）。
2. 运行 `xMonitor.exe`。首次运行会在程序目录创建 `data\`，保存设置 `settings.json`、流量账本 `history.json`、更新检查结果 `update.json` 等；严格便携，不写入 AppData。
3. 默认在任务栏嵌入监控条并展开仪表盘；右键面板/托盘图标可打开设置（托盘图标默认隐藏，可再次运行 `xMonitor.exe` 唤出主界面）。

## 自动检查与后台更新

- **自动检查**从 v1.12.0 起支持，默认开启；启动约 3 秒后检查一次，运行期间成功每 24 小时再查，失败每 1 小时重试；可在「设置 → 更新」关闭或点击「立即检查」。检查只读取本仓库 GitHub Releases latest 的最新正式版本号等公开信息，不上传设备信息、流量历史或使用数据，**只检查不自动下载**。
- **确认后后台下载并自动重启**从 **v1.13.0** 起支持：发现高于当前版本的正式版后，「设置 → 更新」出现主按钮 **【下载并更新】**，页脚出现“发现新版本 vX · 下载更新”。点击确认后：后台下载便携 zip（显示进度，不阻塞监控）→ 校验字节数、Release asset 的 SHA-256 摘要、zip CRC 与解压出的 `xMonitor.exe` → 暂存到 `data\update\pending\xMonitor.exe` → 显示“正在重启更新”→ 主程序退出后由更新助手把旧 `xMonitor.exe` 备份为 `xMonitor.exe.old`，换入新 exe 并自动启动新版本。**无需打开浏览器、无需手动下载 zip 或手动解压替换。**
- 校验或下载失败会保留旧版本并显示原因，可用【重试下载】。仅替换 `xMonitor.exe`；`data\` 设置/账本/历史与 `font\`、`docs\` 不被替换。旧版 `xMonitor.exe.old` 保留在程序目录以便手动回退。
- 没有可下载的新版本时，【打开发布页】仍打开官网 https://liuzhangbin.com/creative/xMonitor/ ；若某个 Release 未提供带 SHA-256 digest 的便携 asset，则回退为提示并打开 Release 页，不自动下载。
- **一次性过渡**：v1.12.2 及更早版本没有后台下载/替换代码，发现 v1.13.0 时只能打开 Release 页手动下载安装本版；安装 v1.13.0 后，以后发布更高正式版即可在确认下载后自动完成全流程。
- 应用「设置 → 更新」页的说明与错误提示只使用“更新服务”“公开版本号”“发布页”“更新包”等通用表述，不显示 GitHub 字样。

## 发布约定（维护者）

- 在 [Releases](https://github.com/1iuzh/xMonitor-downloads/releases) 新建**正式** Release（不要勾选 “Set as a pre-release”）；Tag 使用 SemVer 且高于用户当前版本，例如 `v1.13.1`、`v1.14.0`。
- 只上传便携版 `xMonitor-便携版-vX.Y.Z.zip`（asset 名用 ASCII，如 `xMonitor-portable-vX.Y.Z.zip`）。**必须等待上传完成并让 GitHub API 返回 `digest: sha256:...`**；应用只读取 `/releases/latest` 的 tag、assets 的 name/size/digest 与下载 URL，不读取仓库根目录的 zip。
- v1.13.0 用户看到本 Release 为“已是最新版本”；发布更高正式版后，无需改代码或重新发版即可自动提示，用户确认下载后自动重启更新。

## 许可

xMonitor 代码采用 MIT License；内置字体 JetBrains Mono、Noto Sans Mono 采用 SIL Open Font License 1.1。完整许可原文随便携版 `docs\` 一并分发。
