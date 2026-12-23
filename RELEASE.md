## NextMux 2.0.6

**编程**

- 新对话可以在项目的「独立副本」里工作，几件事同时改代码互不影响。做完后从文件夹菜单合并回项目，也可以撤销合并。两边改了同一处时先问你，不会直接覆盖。
- 对话里可以直接生成图片和视频，保存为项目里的新文件。使用你在漫剧里选的模型和线路，生成前先显示模型和价格；「完全访问」下直接生成。
- 在内置浏览器里点一下网页元素，就能把它的位置、代码和样式带进输入框。
- 「只读」和「只写工作区」下，「总是允许」会记住同一类操作，例如 `git log`，不再每次都问。读取 `.env` 这类可能存有密码的文件前会先问一次。
- 独立副本和分支对话里能看到其他本地分支和暂存。
- 会读取子文件夹里的 `AGENTS.md`。
- 正文里的单个换行按换行显示。
- 「只读」和「只写工作区」下使用外部工具（MCP）时先问你，可以选「总是允许」。
- 网页还在加载时会先等待，不再直接放弃。
- 上下文圆环移到输入框下面，在文件夹和权限图标的右侧，输入框里更宽敞。

**更快、更省**

- 发送后更快开始回复。上传内容会先压缩，连接提前准备好，中国大陆等离服务器较远的地区更明显。
- 同一段内容不再反复按全价计费：对话开头保持不变，更多输入可以按缓存价计算。
- 中文按当前模型的分词计 token，不再多算。图片按模型官方规则计算。
- 长对话会提前在后台整理，不用停下来等。

**电脑控制**

- 每次按键或输入后，模型直接看到窗口的新状态，少一次来回，更快也更省。
- AI 控制台里，画面上已经能看到的几步由模型一次做完，例如计算器的一串按键，不再点一下等一次。
- 目标窗口被别的窗口完全盖住时，也能点击、打字和滚动，不用把它拿到前面，不影响你正在用的程序。Chrome、Edge 等网页窗口被盖住后，画面也会继续更新。
- Mac：后台窗口失去焦点后，输入的文字不再丢失。
- Windows：后台输入文字后马上用快捷键，文字不再丢失。
- Windows：操控全屏程序后，原来最大化的窗口放回来仍是最大化。
- 「应用操控」的软件列表改成图标宫格，一眼能看到更多软件。搜索框、清空和刷新始终在同一行。
- 软件列表上方会显示可以下载的软件。点图标并确认后，文件保存到「下载」文件夹，图标上显示进度。下载好后不会自动打开，点图标可以找到文件。

**修复**

- 回答还在写的时候跳到较早的位置，再回到底部，正在写的内容不再消失。
- 搜索较长的中文不再报错。
- 图片、音乐和配音已经生成并扣费、但没能存到本地时，重试直接取回，不再重新收费。
- 较早注册的账号在漫剧里用平台线路生成图片、视频或让助手回答时，不再误提示「请先关联账户」。
- 切换漫剧对话后，另一个对话的回答会完整保留。
- 选 3:4、21:9 等画幅时，剪辑和导出使用所选比例。
- 把已有视频的镜头一分为二时，两半各放对应的一段。
- 正在检查更新时点「重启更新」，会照常安装并重新打开。
- 定时任务没有执行时，显示真正的原因。
- 没有选默认商家时，按平台的推荐和价格选择。
- AI 控制台的对话标签按标题长短显示宽度。
- 商家新上架的图片模型支持参考图时，会按它的规则发送参考图。
- 笔记暂时读不出来时，新加的图片会先另存，下次打开自动并回。
- 关闭带有大附件的独立小窗时不再卡顿。
- 读取网页内嵌页面更稳定。
- 右侧抽屉缩到最小时，「更新」按钮不再压在抽屉边线上。
- 连点两下删除按钮，不会再跳过确认直接删除。
- 「只写工作区」下，Git、Python、Node、npm、Cargo 等工具能正常运行。命令仍然只能写项目文件夹和临时文件夹，Mac 上读不到密钥和浏览器数据。
- Mac：内置浏览器能打开 `http://` 网页，包括本机的 `http://localhost`。
- Mac：网页打不开时显示原因和「重试」，不再一片空白。
- 内置浏览器里没有写背景色的网页按白底显示，深色界面下也能看清。
- 点过内置浏览器里的网页后，第一次点击 NextMux 界面不再没反应。
- Mac：操控 Chrome 等浏览器时，文字确实写进输入框，不再出现显示成功却没有写入的情况。
- 重启后，对话的 token 总数与重启前一致。
- 权限菜单里的说明文字更清楚。
- Mac：可以把截图粘贴到编程输入框、便签和漫剧。
- 漫剧里按张一口价的图片模型会显示价格，不再写「价格待确认」。
- 刚打开漫剧时，不再误提示「没有可用的模型」。
- 两个不同的模型同名时，列表里显示各自的型号名。
- 漫剧里打开图片、视频、声音的页面重新做过，和编程里的一致。点空白处、点 × 或按 Esc 都会收回。
- 商家用自己的名字上架的视频模型，不再一律显示成没有声音。
- 素材库里的视频显示封面。
- 漫剧停在作品列表、画布或剪辑页时，点左侧的对话能直接打开。
- 窄窗口的输入框里，放得下时也会写出中转商和模型名。
- 左上角的铃铛只显示系统通知、账单和平台公告。下载、导出、定时任务等结果显示在各自的对话里。
- 模型用内置浏览器下载文件时，同一个文件不再重复下载，也不再留下空白标签页。
- 不操作时占用的处理器和内存更少。

**安装提示**

请只从 [NextMux 官网](https://nextmux.app/download) 或本发布页下载。校验不符时请停止安装。

如果 Mac 提示「已损坏」，请先核对安装包的校验值，并把 NextMux 拖入「应用程序」。双击安装盘中的 `复制命令 Copy.txt`，把里面的命令复制到终端。也可在[官网下载页](https://nextmux.app/download)一键复制。

## English

**Coding**

- A new conversation can work in its own copy of the project, so several tasks change code without getting in each other's way. Merge the result back from the folder menu, or undo the merge. Where both sides changed the same place you are asked first; nothing is overwritten.
- Pictures and videos can be made right in a coding conversation and are saved as new files of the project. They use the model and route you chose in Comic Studio. You see the model and the price first; with Full access they are made directly.
- Click an element of a page in the built-in browser to put its place, code and styles into the message box.
- In Read-only and Workspace-write, "Always allow" remembers the kind of command, such as `git log`, instead of asking each time. Files that often hold passwords, such as `.env`, are asked about once before they are read.
- Copies of a project and branched conversations include your other local branches and stashes.
- `AGENTS.md` files in subfolders are read.
- A single line break in a reply is shown as a line break.
- With Read-only or Workspace access, external tools (MCP) ask first and offer Always allow.
- A web page that is still loading is waited for.
- The context ring moved below the message box, to the right of the folder and access icons, which leaves more room in the box.

**Faster and cheaper**

- Replies start sooner. Uploads are compressed and the connection is prepared in advance, which helps most in places far from the servers, such as mainland China.
- The same content is no longer charged at the full price again and again: the start of a conversation stays the same, so more input counts at the cached price.
- Chinese text is counted the way current models read it, no longer too high. Pictures follow the model's official rule.
- Long conversations are condensed in the background ahead of time, so you do not have to wait.

**Computer control**

- After each key press or input the model sees the new state of the window at once: one round trip less, faster and cheaper.
- In the AI Console the model does several steps it can already see in one go, such as the keys of a calculator, instead of waiting after each click.
- A window that lies completely below other windows can be clicked, typed into and scrolled without bringing it to the front or disturbing the app you use. Browser windows such as Chrome and Edge also keep their picture up to date there.
- Mac: text typed into a background window that lost the focus is no longer lost.
- Windows: text typed into a background window right before a shortcut is no longer lost.
- Windows: windows that were maximized come back maximized after a full-screen app was controlled.
- The software list in App Control is now a grid of icons, so more apps fit on the screen. The search box, Clear and Refresh always stay on one line.
- Apps you can download appear above the software list. Click an icon and confirm: the file goes to your Downloads folder and the icon shows the progress. It is not opened by itself; click the icon to find the file.

**Fixed**

- Jumping to an earlier place while an answer is being written, then back to the bottom, no longer loses the answer.
- Searching for longer Chinese text no longer fails.
- A picture, song or voice that was generated and charged but could not be saved is fetched on retry, without a new charge.
- Accounts registered early are no longer told to link an account when they make pictures or videos, or ask the assistant, over a platform route in Comic Studio.
- After you switch to another Comic Studio chat, the answer of the first one is kept in full.
- Editing and export use the chosen aspect ratio, such as 3:4 or 21:9.
- Splitting a shot that already has a video gives each half its own part.
- Restart to update also works while NextMux is checking for updates.
- A scheduled task that did not run shows the real reason.
- When no default merchant is chosen, the platform's recommendation and the price decide.
- Conversation tabs in the AI Console are as wide as their titles.
- Newly listed picture models that accept reference pictures now receive them.
- Pictures added to a note while it cannot be read are kept aside and added when it opens again.
- Closing a small window with large attachments no longer stutters.
- Reading pages embedded in a web page is more reliable.
- The Update button no longer sits on the edge of the right panel when the panel is at its narrowest.
- Double-clicking a delete button no longer skips the confirmation.
- Git, Python, Node, npm, Cargo and other tools work with Workspace-write access. Commands still write only to the project folder and temporary folders; on a Mac they cannot read keys or browser data.
- Mac: the built-in browser opens `http://` pages, including `http://localhost`.
- Mac: a page that cannot be reached shows the reason and a Retry button instead of a blank page.
- Pages without a background color of their own are shown on white in the built-in browser, so they are readable in the dark theme too.
- The first click in NextMux after clicking in a web page is no longer lost.
- The descriptions in the access menu are easier to read.
- Mac: screenshots can be pasted into the coding message box, notes and Comic Studio.
- Picture models with one price per picture show that price in Comic Studio instead of "Price TBD".
- Comic Studio no longer says that no model is available while the list is still loading.
- Two different models with the same name show their technical names in the list.
- Pictures, videos and sounds open in the same redesigned viewer in Comic Studio as in coding. Click beside the item, click ×, or press Esc to close it.
- Video models that merchants list under their own names are no longer always shown as silent.
- Videos in the asset library show a cover.
- In Comic Studio, a conversation in the sidebar opens from the project lists, the canvas and the editor too.
- A narrow message box also names the relay and the model when both fit.
- The bell at the top left shows only system notices, billing and platform announcements. Results of downloads, exports and scheduled tasks appear in their own conversations.
- When a model downloads a file in the built-in browser, the same file is no longer downloaded twice and no blank tab is left behind.
- NextMux uses less processor time and memory while you are not doing anything.

**Install.** Download only from this page or the [NextMux website](https://nextmux.app/download) and check the file against `SHA256SUMS.txt`. If macOS reports that NextMux is damaged, first verify the installer checksum and drag NextMux into Applications. Open `复制命令 Copy.txt` in the disk image to copy the command for Terminal. The [download page](https://nextmux.app/download) also provides a copy button.
