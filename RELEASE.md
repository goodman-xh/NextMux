## NextMux 2.0.3

**应用操控**

- 同一应用的多个窗口可以分别留在标签里或显示在桌面上。窗口关闭后，标签会保留，方便重新打开。
- 改进弹窗、菜单、悬停和组合键操作。修复关闭应用时误接管其他窗口，以及退出后部分程序仍然静音的问题。
- AI 控制台的历史对话可在顶部切换。生成时显示用时，回复区只展示正文，减少工具执行过程中内容上下跳动。

**工作台**

- 拖宽右侧抽屉时，左边保留部分正文，点击正文即可收起抽屉。
- 改进内置浏览器打开本地网页、文件路径和显示工具栏提示时的表现。

部分应用会限制画面采集。遇到这种情况，请在桌面原窗口中操作。

**安装提示**

请只从 [NextMux 官网](https://nextmux.app/download) 或本发布页下载。校验不符时请停止安装。

如果 Mac 提示「已损坏」，请先核对安装包的校验值，并把 NextMux 拖入「应用程序」。双击安装盘中的 `复制命令 Copy.txt`，把里面的命令复制到终端。也可在[官网下载页](https://nextmux.app/download)一键复制。

## English

**App Control**

- Choose which windows stay in a tab and which appear on the desktop. If a window closes, its tab stays available for reopening.
- Improved pop-ups, hover feedback and keyboard shortcuts. Fixed cases where a tab captured a different window or left an application muted after exit.
- Switch conversations at the top of the AI console. The console shows elapsed time during generation and keeps tool steps out of the reply.

**Workspace**

- Widen the side panel while keeping part of the conversation visible. Click the conversation to close the panel.
- Improved local page and file handling in the built-in browser and made toolbar hints easier to see.

Some apps restrict screen capture. Use their desktop window when this happens.

**Install.** Download only from this page or the [NextMux website](https://nextmux.app/download) and check the file against `SHA256SUMS.txt`. If macOS reports that NextMux is damaged, first verify the installer checksum and drag NextMux into Applications. Open `复制命令 Copy.txt` in the disk image to copy the command for Terminal. The [download page](https://nextmux.app/download) also provides a copy button.

## Downloads / 下载

| System | CPU | File |
| --- | --- | --- |
| macOS | Apple Silicon | [`NextMux-2.0.3-arm64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.3/NextMux-2.0.3-arm64.dmg) |
| macOS | Intel | [`NextMux-2.0.3-x64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.3/NextMux-2.0.3-x64.dmg) |
| Windows | Intel / AMD x64 | [`NextMux-2.0.3-x64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.3/NextMux-2.0.3-x64-setup.exe) |
| Windows | ARM64 | [`NextMux-2.0.3-arm64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.3/NextMux-2.0.3-arm64-setup.exe) |

[SHA-256](https://github.com/goodman-xh/NextMux/releases/download/v2.0.3/SHA256SUMS.txt)

**第三方媒体工具 / Third-party media tools**

FFmpeg © FFmpeg developers and contributors · [GPL v3 or later](https://opensource.org/license/gpl-3-0) · [macOS](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-macOS-sources.zip) · [Windows](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-Windows-sources-and-index.zip) · [SHA-256](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-SHA256SUMS.txt)
