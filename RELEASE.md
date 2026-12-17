## NextMux 2.0.1

本次提供桌面安装包。GitHub 自动生成的归档仅含发行说明和校验表。选好操作系统和芯片后，请下载对应的安装包，使用本页的 `SHA256SUMS.txt` 核对文件。已安装旧版的用户请先备份重要项目和会话，再手动升级。

- 编程对话支持多段粘贴、队列恢复和独立小窗口。连续的工具调用可以折叠，模型问答结束后会重新显示队列。
- 固定中转商和型号的请求会保留原选择。自动最优可在授权范围内选择同型号的其他可用线路。
- 漫剧图片和画布视频生成期间显示等待状态。有真实进度时显示实际进度。
- 应用操控的部分第三方弹窗、悬停和多窗口输入仍有兼容性问题，将在后续版本继续处理。

**安装提示**

macOS 版使用 NextMux 自签名，未经 Apple 公证。Windows 版没有发布者签名。系统可能显示安全提示。请只从 [NextMux 官网](https://nextmux.app/download) 或本发布页下载。校验不符时请停止安装。自动更新保留原有签名验证。

如果 Mac 提示「已损坏」，请先核对安装包的校验值，并把 NextMux 拖入「应用程序」。双击安装盘中的 `复制命令 Copy.txt`，把里面的命令复制到终端。也可在[官网下载页](https://nextmux.app/download)一键复制。

## English

This release provides installers. GitHub’s automatic archives contain release notes and checksums only. It adds compact pasted-text attachments, queue recovery after model questions, independent chat windows and generation feedback for images and videos. A fixed provider and model stay selected. Automatic routing can use other eligible providers for the same model.

**Install manually.** Back up important projects and conversations first. The macOS application is self-signed by NextMux and has no Apple notarization. Windows installers have no publisher signature. Your operating system may display a warning. Download only from this page or the [NextMux website](https://nextmux.app/download). Check the file against `SHA256SUMS.txt` before installing. Automatic updates retain their signature requirements.

If macOS reports that NextMux is damaged, first verify the installer checksum and drag NextMux into Applications. Open `复制命令 Copy.txt` in the disk image to copy the command for Terminal. The [download page](https://nextmux.app/download) also provides a copy button.

**Known limitation.** Some third-party applications have issues with hover, pop-ups and input across multiple windows in App Control. Further compatibility work is planned for a later release.

## Downloads / 下载

| System | CPU | File |
| --- | --- | --- |
| macOS | Apple Silicon | [`NextMux-2.0.1-arm64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.1/NextMux-2.0.1-arm64.dmg) |
| macOS | Intel | [`NextMux-2.0.1-x64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.1/NextMux-2.0.1-x64.dmg) |
| Windows | Intel / AMD x64 | [`NextMux-2.0.1-x64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.1/NextMux-2.0.1-x64-setup.exe) |
| Windows | ARM64 | [`NextMux-2.0.1-arm64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.1/NextMux-2.0.1-arm64-setup.exe) |

[SHA-256](https://github.com/goodman-xh/NextMux/releases/download/v2.0.1/SHA256SUMS.txt)

**第三方媒体工具 / Third-party media tools**

FFmpeg © FFmpeg developers and contributors · [GPL v3 or later](https://opensource.org/license/gpl-3-0) · [macOS](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-macOS-sources.zip) · [Windows](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-Windows-sources-and-index.zip) · [SHA-256](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-SHA256SUMS.txt)
