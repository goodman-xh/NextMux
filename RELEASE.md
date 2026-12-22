## NextMux 2.0.5

**防止丢失内容**

- 漫剧里新建歌曲时，已打开项目的歌词和歌曲版本不再被清掉。
- 结束或重启应用标签里的软件前会先确认。在「文件资源管理器」标签上操作，不再关闭从桌面打开的其他程序。
- 笔记、草稿和漫剧项目文件暂时读不出来时，保留原内容，不再当成空的覆盖掉。
- 程序中途被关闭后，正在执行工具的对话可以继续使用。

**对话与编程**

- 切到别的对话后，原来的对话会继续接收回复，排队的消息照常发出。
- 支持修改 GBK 等老编码的文件，保存时保留原编码。
- 可以引用项目内带 `..` 的路径，运行更长的命令，读取大文件的后半部分。
- 更多 Mermaid 图能正常显示。
- 等待你批准或回答时会发系统通知。

**漫剧与媒体**

- 已经生成并扣费的视频，下载中断或重启后可以直接取回，不再重新下单。
- 排队的卡片停止后可以重新生成或删除。
- 带 GIF 的时间轴可以导出，较长的视频倒放不再占满内存。

**桌面操控与浏览器**

- 修复 Mac 截取整个屏幕时闪退，以及定时任务到点时抢走焦点。
- Mac 的「文本编辑」等应用里，全选之后的复制和粘贴不再中途停住。
- 按一次 Esc 就停止操控，关闭小浮层时不再误停任务。
- Word 和 Excel 可以各开一个标签。Windows 商店应用关闭标签后，窗口会回到桌面。
- 模型能看到网页上更靠后的按钮和输入框。

**安全**

- 回复中的图片不再自动连接网络共享，SVG 不能读取本机文件。
- 权限设置读不出来时按「只读」处理。
- 项目文件夹自带的目标文件需要你确认后才会使用。

**安装提示**

请只从 [NextMux 官网](https://nextmux.app/download) 或本发布页下载。校验不符时请停止安装。

如果 Mac 提示「已损坏」，请先核对安装包的校验值，并把 NextMux 拖入「应用程序」。双击安装盘中的 `复制命令 Copy.txt`，把里面的命令复制到终端。也可在[官网下载页](https://nextmux.app/download)一键复制。

## English

**Keeping your content**

- Creating a new song in Comic Studio no longer clears the lyrics and versions of the project that is open.
- Ending or restarting an app in a tab now asks first. Doing so on a File Explorer tab no longer closes other programs you opened from the desktop.
- Notes, drafts and comic projects that cannot be read for a moment are kept, instead of being replaced with empty ones.
- A conversation can continue after the app was closed while a tool was running.

**Conversations and coding**

- A conversation keeps receiving its reply after you switch to another one, and queued messages are sent.
- Files in older encodings such as GBK can be edited and keep their encoding.
- Paths with `..` inside the project, longer commands and the later part of large files now work.
- More Mermaid diagrams are displayed.
- You get a system notification when an approval or an answer is needed.

**Comic Studio and media**

- A video that was generated and charged can be fetched after an interrupted download or a restart, without ordering it again.
- A queued card can be generated again or deleted after you stop it.
- Timelines with a GIF can be exported, and reversing a longer video no longer fills the memory.

**Desktop control and browser**

- Fixed a crash on Mac when capturing the whole screen, and scheduled tasks taking focus.
- In TextEdit and similar Mac apps, copying and pasting after Select All no longer stops halfway.
- One press of Esc stops desktop control. Closing a small popup no longer stops the task.
- Word and Excel can each have their own tab. Microsoft Store apps return to the desktop when their tab is closed.
- The model can see buttons and fields further down a web page.

**Security**

- Pictures in a reply no longer connect to network shares, and SVG files cannot read files on your computer.
- If the permission setting cannot be read, NextMux uses read-only.
- A goal file that comes with a project folder is used only after you confirm it.

**Install.** Download only from this page or the [NextMux website](https://nextmux.app/download) and check the file against `SHA256SUMS.txt`. If macOS reports that NextMux is damaged, first verify the installer checksum and drag NextMux into Applications. Open `复制命令 Copy.txt` in the disk image to copy the command for Terminal. The [download page](https://nextmux.app/download) also provides a copy button.

## Downloads / 下载

| System | CPU | File |
| --- | --- | --- |
| macOS | Apple Silicon | [`NextMux-2.0.5-arm64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.5/NextMux-2.0.5-arm64.dmg) |
| macOS | Intel | [`NextMux-2.0.5-x64.dmg`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.5/NextMux-2.0.5-x64.dmg) |
| Windows | Intel / AMD x64 | [`NextMux-2.0.5-x64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.5/NextMux-2.0.5-x64-setup.exe) |
| Windows | ARM64 | [`NextMux-2.0.5-arm64-setup.exe`](https://github.com/goodman-xh/NextMux/releases/download/v2.0.5/NextMux-2.0.5-arm64-setup.exe) |

[SHA-256](https://github.com/goodman-xh/NextMux/releases/download/v2.0.5/SHA256SUMS.txt)

**第三方媒体工具 / Third-party media tools**

FFmpeg © FFmpeg developers and contributors · [GPL v3 or later](https://opensource.org/license/gpl-3-0) · [macOS](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-macOS-sources.zip) · [Windows](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-Windows-sources-and-index.zip) · [SHA-256](https://dl.nextmux.app/updates/releases/v2.0.1/third-party/NextMux-2.0.1-FFmpeg-SHA256SUMS.txt)
