# xMonitor

**任务栏上的小晴雨表。** 原生 Rust · Windows 10/11 x64。

官网：[https://liuzhangbin.com/creative/xMonitor/](https://liuzhangbin.com/creative/xMonitor/)

## 下载

当前正式版：**v1.13.3**（2026-12-26）· [查看本次 Release](https://github.com/1iuzh/xMonitor-downloads/releases/tag/v1.13.3) · [全部 Releases](https://github.com/1iuzh/xMonitor-downloads/releases)

本仓库**只发布便携版**：

| Release asset | 页面中文标签 | 说明 |
| --- | --- | --- |
| [xMonitor-portable-v1.13.3.zip](https://github.com/1iuzh/xMonitor-downloads/releases/download/v1.13.3/xMonitor-portable-v1.13.3.zip) | `xMonitor-便携版-v1.13.3.zip` | **推荐下载**。根目录只含 `xMonitor.exe`、`font\`、`docs\`，解压即用。 |

> GitHub Releases 的 asset 文件名只支持 ASCII，因此上传时文件名为 `xMonitor-portable-v1.13.3.zip`；页面中文标签为 `xMonitor-便携版-v1.13.3.zip`，内容与本地便携包逐字节一致。下载链接一律以本仓库 Releases 为准。

### SHA-256 校验

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| `xMonitor-portable-v1.13.3.zip`（便携版） | 1,287,796 | `2bbd92515316fdff51be8d57933f9e53f3d63b77042766038928e4d7d6c3e819` |
| 包内 `xMonitor.exe` | 1,665,536 | `eff815f18af49697619612bd765615838c29f5b998ee5f4870b5acf231bcf06d` |

## 安装与使用

1. 下载并解压 `xMonitor-portable-v1.13.3.zip` 到有写入权限的普通文件夹（不要直接在压缩包内运行）。
2. 运行 `xMonitor.exe`。首次运行会在程序目录创建 `data\`，保存设置 `settings.json`、流量账本 `history.json`、更新检查结果 `update.json` 等；严格便携，不写入 AppData。
3. 全新默认：在任务栏**靠右显示**监控条并展开仪表盘、**显示托盘图标**、使用**单位短写**（KB/MB/GB/TB、KB/s、MB/s，仍按 1024 换算）。可在【外观 → 任务栏上显示】选择「不在任务栏上显示」「靠左显示」「靠右显示」；任务栏过窄时监控条会自动等比缩小。旧配置中已保存的明确选择会保留。
4. Windows 11：监控条贴在真实任务栏内；左对齐任务栏的「靠左显示」会利用最左侧图标组后的可用空档，不会覆盖开始按钮或应用图标。

## 本版重点（相对 v1.13.0）

- **Windows 11 任务栏兼容**：识别真实 XAML 任务栏并以 `Shell_TrayWnd` owner 方式停靠，避开右侧天气区，支持跟随任务栏尺寸、DPI 与 Explorer 重启恢复。
- **任务栏显示三选一**：不在任务栏上显示 / 靠左显示 / 靠右显示。
- **过窄任务栏自适应缩小**：高度或可用宽度不足时字号、箭头、间距、窗口与命中区一起等比缩放（最小 40%），空间恢复自动回 100%；可在【外观】底部看到“已自适应 N%”。
- **Win11 靠左显示修复**：使用只读 UI Automation 读取实际任务栏按钮矩形，在图标间/图标后的真实空档定位。
- **新默认值**：显示托盘图标、单位短写、任务栏靠右显示。

## 自动检查与后台更新

- **自动检查**从 v1.12.0 起支持，默认开启；启动约 3 秒后检查一次，运行期间成功每 24 小时再查，失败每 1 小时重试；可在「设置 → 更新」关闭或点击「立即检查」。检查只读取本仓库 GitHub Releases latest 的最新正式版本号等公开信息，不上传设备信息、流量历史或使用数据，**只检查不自动下载**。
- **确认后后台下载并自动重启**从 **v1.13.0** 起支持：发现高于当前版本的正式版后，「设置 → 更新」出现主按钮 **【下载并更新】**，页脚出现“发现新版本 vX · 下载更新”。点击确认后：后台下载便携 zip（显示进度，不阻塞监控）→ 校验字节数、Release asset 的 SHA-256 摘要、zip CRC 与解压出的 `xMonitor.exe` → 暂存到 `data\update\pending\xMonitor.exe` → 显示“正在重启更新”→ 主程序退出后由更新助手把旧 `xMonitor.exe` 备份为 `xMonitor.exe.old`，换入新 exe 并自动启动新版本。**无需打开浏览器、无需手动下载 zip 或手动解压替换。**
- 校验或下载失败会保留旧版本并显示原因，可用【重试下载】。仅替换 `xMonitor.exe`；`data\` 设置/账本/历史与 `font\`、`docs\` 不被替换。旧版 `xMonitor.exe.old` 保留在程序目录以便手动回退。
- 没有可下载的新版本时，【打开发布页】仍打开官网 https://liuzhangbin.com/creative/xMonitor/ ；若某个 Release 未提供带 SHA-256 digest 的便携 asset，则回退为提示并打开 Release 页，不自动下载。
- **从 v1.13.0 升级**：该版本已包含确认后下载/校验/自动重启功能，发现 v1.13.3 后点击【下载并更新】确认即可。v1.12.2 及更早版本没有后台下载/替换代码，请先手动下载本便携包。
- 应用「设置 → 更新」页的说明与错误提示只使用“更新服务”“公开版本号”“发布页”“更新包”等通用表述，不显示 GitHub 字样。

## 发布约定（维护者）

- 在 [Releases](https://github.com/1iuzh/xMonitor-downloads/releases) 新建**正式** Release（不要勾选 “Set as a pre-release”）；Tag 使用 SemVer 且高于用户当前版本，例如 `v1.13.3`、`v1.14.0`。
- 只上传便携版 `xMonitor-便携版-vX.Y.Z.zip`（asset 名用 ASCII，如 `xMonitor-portable-vX.Y.Z.zip`）。**必须等待上传完成并让 GitHub API 返回 `digest: sha256:...`**；应用只读取 `/releases/latest` 的 tag、assets 的 name/size/digest 与下载 URL，不读取仓库根目录的 zip。
- 仓库只保留当前正式版的 Release/资产与根目录 README；完整项目资料包不上传。v1.13.0 用户安装后，以后发布更高正式版会自动提示，确认下载后自动重启更新。

## 许可

xMonitor 代码采用 MIT License；内置字体 JetBrains Mono、Noto Sans Mono 采用 SIL Open Font License 1.1。完整许可原文随便携版 `docs\` 一并分发。
