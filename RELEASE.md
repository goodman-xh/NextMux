## NextMux 2.0.2

本次提供桌面安装包。GitHub 自动生成的归档仅含发行说明和校验表。选好操作系统和芯片后，请下载对应的安装包，使用本页的 `SHA256SUMS.txt` 核对文件。已安装旧版的用户可以直接覆盖安装，建议先备份重要项目和会话。

**对话**

- 对话过长时，由当前模型先总结再继续，不换商家，任务不中断。
- 步骤卡片重新排版：文字与步骤按实际顺序交替显示，重新进入对话后步骤仍在；有思考过程的模型可以展开查看。
- 网络短暂中断、商家响应慢或回复超长时自动恢复，不再突然结束。
- 输入框只保留一个发送按钮；运行中发送的消息进入队列，可以直接插入。
- 正文里的本机文件、文件夹和网址链接都能打开；多张图片紧凑排列，点空白处收回。
- 没有可用商家的模型会自动从列表消失，恢复后自动出现。

**运行命令与工具**

- Windows 上带引号的命令、长路径、技能安装和部分 MCP 服务的启动问题已修复，后台命令不再弹出黑窗口。
- 内置视频处理工具，支持显卡加速。

**界面**

- 统一字体显示，深浅色、壁纸和缩放窗口时的显示都做了改进，长对话更流畅。
- 官网有新版本时，客户端会在标题栏提醒。

**费用**

- 缓存与低谷时段价格自动更新并按实际用量计费，被拒绝或没有内容的请求不收费。

应用操控的部分第三方弹窗、悬停和多窗口输入仍有兼容性问题，将在下一个版本处理。

**安装提示**

请只从 [NextMux 官网](https://nextmux.app/download) 或本发布页下载。校验不符时请停止安装。

如果 Mac 提示「已损坏」，请先核对安装包的校验值，并把 NextMux 拖入「应用程序」。双击安装盘中的 `复制命令 Copy.txt`，把里面的命令复制到终端。也可在[官网下载页](https://nextmux.app/download)一键复制。

## English

This release provides installers. GitHub’s automatic archives contain release notes and checksums only. You can install over an earlier version; back up important projects and conversations first.

**Conversations.** When a conversation gets too long, the current model summarises it and the task continues with the same provider. Text and steps now appear in the order they happened and stay after you reopen a conversation, and thinking can be expanded. Short network drops, slow providers and very long replies recover by themselves. There is one send button; messages sent during a run are queued and can be inserted at once. Links to local files, folders and web addresses open. Models without an available provider leave the list and return when one is back.

**Commands and tools.** Quoted commands, long paths, skill installation and some MCP servers now work on Windows, and background commands no longer show a console window. Video tools are built in, with graphics-card acceleration.

**Interface.** Consistent fonts, clearer light and dark themes and wallpapers, smoother resizing and long conversations. The title bar tells you when the website has a newer version.

**Billing.** Cache and off-peak prices update automatically, and refused or empty requests are free.

**Known limitation.** Some third-party applications have issues with hover, pop-ups and input across multiple windows in App Control. This is planned for the next version.

**Install.** Download only from this page or the [NextMux website](https://nextmux.app/download) and check the file against `SHA256SUMS.txt`. If macOS reports that NextMux is damaged, first verify the installer checksum and drag NextMux into Applications. Open `复制命令 Copy.txt` in the disk image to copy the command for Terminal. The [download page](https://nextmux.app/download) also provides a copy button.

## Downloads / 下载

| System | CPU | File |
| --- | --- | --- |
| macOS | Apple Silicon | [`NextMux-2.0.2-arm64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.2/NextMux-2.0.2-arm64.dmg) |
| macOS | Intel | [`NextMux-2.0.2-x64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.2/NextMux-2.0.2-x64.dmg) |
| Windows | Intel / AMD x64 | [`NextMux-2.0.2-x64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.2/NextMux-2.0.2-x64-setup.exe) |
| Windows | ARM64 | [`NextMux-2.0.2-arm64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.2/NextMux-2.0.2-arm64-setup.exe) |

[SHA-256](https://github.com/goodman-xh/NextMux/releases/download/v2.0.2/SHA256SUMS.txt)

**第三方媒体工具 / Third-party media tools**

FFmpeg © FFmpeg developers and contributors · [GPL v3 or later](https://opensource.org/license/gpl-3-0) · [macOS](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-macOS-sources.zip) · [Windows](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-Windows-sources-and-index.zip) · [SHA-256](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-SHA256SUMS.txt)
