## NextMux 2.0.8

**更稳定**

- 修复 Windows 上打开较多小窗口时客户端突然退出的问题。Coco 的动作图片以前会占满显卡的登记名额，现在合放在几张大图里，名额也提高了 32 倍。
- 某个页面排版、绘制或处理操作出错时，只重新加载这一页；一直出错就显示一页提示和返回按钮，过一会儿自动再试。其他窗口和正在进行的对话不受影响。
- 显卡驱动重启或显卡报错后，所有窗口自动重新画好，不再退出。
- 占用内存超过 4 GB 时，以前会直接退出，现在清理缓存并在铃铛里提示一次。
- 上次出错的位置会随自动脱敏上报发送，不含对话内容，可以在设置里关闭。
- 断网、睡眠或强制结束客户端后，服务器很快停止模型，只收已经写出的部分。重新连上后，回答从中断的那个字接着写。
- 点「退出并停止任务」后，模型马上停止。
- 平台结束的请求不再显示为「用户已停止」。
- 使用自己的 API 时，对方满三分钟没有任何回应会说明原因，不再只有计时在走。

**小窗口**

- 小窗口默认从屏幕右上角开始，向左排满一行再往下，互不遮挡；放不下时自动缩小一些。
- 文件夹里的对话不超过 8 个时，可以一次全部用小窗口打开；超过 8 个时这个菜单变灰。逐个打开没有数量限制。
- 小窗口在最前时，在主窗口点右键，菜单出现在点击的位置，不再跑到小窗口上。去别的窗口点一下，菜单就关闭。
- 鼠标移开后，悬停提示和小窗口的「上下文」卡片会自动收起。
- 按住标题拖动小窗口时，悬停文案不再一闪一闪；打字时也一样。小窗口的标题直接写在标题栏上，不再有方框，只有标题被截断时才悬停显示全文。

**操控电脑**

- 模型操作内置浏览器时，网页一直停在原位，不再一闪一闪，也不会抢走你正在打字的焦点。
- AI 控制台点按钮、滚动和输入时，每一步都先出现指针，Coco 也会伸手过去。
- 模型看不清屏幕上的小字时，可以只放大其中一小块。编程对话里的截图也按清晰度选择大小。
- 替你给别人发消息之前，模型会先问你想怎么回复，不替你做决定。
- 插件运行时，窗口保持插件要求的形状。以前窗口被拉长后，插件点的位置会偏。
- 插件靠图片找按钮更可靠。以前同一个按钮偏 1～3 个像素就可能找不到，插件会停手不动。
- 应用操控的标签名称按实际宽度显示，不再过早截断。
- 模型打开网页时直接使用空白标签，不再多出一个。

**Coco 与界面**

- 牢笼平时隐藏，她掰开栏杆时才出现，窗口更干净，也更省电。
- 右侧抽屉打开时，她从抽屉旁边出去和回来，不再从抽屉后面跑过。
- 她在两步之间说的是刚做完的那一步，例如「备忘录 · 点击」，写回答时才说在写回答。
- 操控桌面应用时，状态条和正文的步骤写出真实的应用名。以前常写成「桌面」或「应用」，Windows 上写的是程序文件名。
- 新安装的客户端保护遮罩默认 30%。已经在用的客户端保持原来的值。
- 你发出的消息改为半透明气泡。浅色主题下，她说的话更清楚。
- 对话已经滑到底时继续滑动，视频壁纸和 Coco 不再停住。以前每滑一下，下一帧就被推迟 0.7 秒。
- 壁纸设置里的预览图和「显示区域」只移动、缩放壁纸，Coco 固定在原位。没有壁纸时这些按钮变灰。
- 新对话页不再有「独立副本」按钮。创建分支时仍然可以勾选。
- 回答结束后的用时和用量在窄窗口里也能完整看到。
- 「+」菜单不再切掉最后一项，臭皮匠弹窗一打开就能看到开头的三个岗位。
- 在设置和应用操控页按 Esc，只关闭当前这一页。

**占用更低**

- 没有独立显卡、由处理器画图的电脑上，动画自动放慢，点击和输入照常立即显示。
- 系统字体只读取一次，以前每打开一个窗口都要读取一遍。每个窗口的图标缓存从 16 MB 降到 4 MB。

**模型列表**

- 列表不再按发布月份显示，改按 [Artificial Analysis](https://artificialanalysis.ai) 的榜单：文字和编程看综合智能前 30，图片、视频看前 15，语音、音乐、语音识别看前 30。榜单每小时检查一次。
- 新发布的模型先显示 2 天，之后没有进入榜单前列就不再显示。
- 你自己勾选或取消的、收藏的、正在使用的模型一直有效。不在列表里的模型可以在「设置 → 模型」里勾选。
- 编程、AI 控制台、漫剧对话、画布、漫剧左下角的工具和插件都用同一套规则。
- 一些很早的模型以前没法隐藏，一直留在列表里，现在一起收起。
- 插件的决策模型能直接看懂截图，不用每次先请另一个模型描述画面，反应更快，也更省钱。
- 中转商列表里超过 1 秒的延迟不再被截断，快慢的颜色也能看到。

**编程与漫剧**

- 价格卡把超长提示词的价格单独列出，主价是平时的价格。
- 在「完全访问」以外的权限下，命令要永久删除 Git 不保存的文件（如 `.env`、本地数据库）时，会先问你一次。
- 漫剧里说「照之前说的来画」，会先由对话模型把前面的要求整理成完整描述，再交给画图模型。
- 扫描件 PDF 没认完的页，下次接着认，并告诉模型哪几页还没有读到。

## English

**More stable**

- Fixed NextMux closing by itself on Windows when many small windows were open. Coco's pictures used to fill the list of places the graphics card keeps. They now share a few large pictures, and the list is 32 times as long.
- When laying out, drawing or handling a page fails, only that page is loaded again. If it keeps failing you see a short notice with a way back, and it is tried again after a while. Other windows and running conversations go on.
- After a restart or an error of the graphics driver, all windows are drawn again. The app no longer quits.
- Above 4 GB of memory the app used to quit. It now clears its caches and leaves one notice behind the bell.
- The place of the last fault is sent with the automatic anonymous reports. They hold nothing from your conversations and can be switched off in Settings.
- After a lost connection, sleep or a forced end of the app, the server soon stops the model and charges only what was written. When you are back, the answer goes on from the exact place where it stopped.
- "Quit and stop the task" stops the model at once.
- A request ended by the platform is no longer shown as stopped by you.
- With your own API, three minutes without any reply are now explained instead of only a running clock.

**Small windows**

- Small windows start at the upper right corner of the screen, fill the row to the left and go on below, and never cover one another. When there is no room they become a little smaller.
- A folder with up to 8 conversations opens in small windows all at once. Above 8 the menu entry is grey. One by one there is no limit.
- With a small window in front, a right-click menu of the main window comes up where you click instead of over the small window. A click in another window closes it.
- Tooltips and the context card of a small window close when the pointer leaves.
- Tooltips no longer flash while you drag a small window by its title or while you type. The title stands on the bar itself without a box, and its tooltip only comes when the title is cut.

**Computer control**

- While a model works in the built-in browser, the page stays in place. It no longer flickers and never takes the keyboard from you.
- The AI Console shows the pointer before every click, scroll and entry, and Coco reaches for it.
- A model can enlarge one small part of the screen when the text is too small. Screenshots in coding conversations are also sized so text can be read.
- Before a message goes to someone else in your name, the model asks what you want to reply and does not decide for you.
- A window keeps the shape a plugin was made for. A stretched window used to shift the places it clicks.
- Plugins find buttons by picture more reliably. A button one to three pixels off could be missed before, and the plugin stood still.
- Tab names in app control are cut by their real width, not too early.
- A page opened by a model takes the blank tab instead of adding another one.

**Coco and the interface**

- The cage stays hidden until she bends the bars. The window is calmer and takes less power.
- With the right drawer open she leaves and returns beside it instead of running behind it.
- Between two steps she names the step just done, such as "Notes · Click", and says she is writing only while she writes.
- While a desktop app is controlled, the status line and the steps name that app. They often said "Desktop" or "App" before, or the file name on Windows.
- New installations start with a protective mask of 30%. Existing ones keep theirs.
- Messages you send have a translucent bubble. On light themes her words are easier to read.
- The video wallpaper and Coco no longer stop when you keep scrolling at the end of a conversation. Every turn of the wheel used to put off the next picture by 0.7 seconds.
- The preview and the display area in the wallpaper settings move and enlarge only the wallpaper. Coco keeps her place. Without a wallpaper these buttons are grey.
- The new conversation page no longer has the "Work in a copy" switch. You can still tick it when you make a branch.
- Time and usage at the end of an answer are complete in narrow windows too.
- The "+" menu no longer cuts its last entry, and the council dialog shows its first three seats at once.
- Esc on the settings and app control pages closes only that page.

**Lighter**

- On computers that draw without a graphics card, animations slow down by themselves while clicks and typing appear at once.
- System fonts are read once instead of once per window. The icon cache of each window is 4 MB instead of 16 MB.

**Model lists**

- Lists follow the leaderboards of [Artificial Analysis](https://artificialanalysis.ai) instead of release months: the first 30 by intelligence for text and coding, the first 15 for pictures and video, the first 30 for speech, music and transcription. The boards are checked every hour.
- A new release is shown for 2 days. After that it stays only if it has reached the leading places.
- Models you ticked or unticked, favourites and the ones in use stay as they are. Any other model can be ticked under Settings → Models.
- Coding, the AI Console, comic chat, the canvas, the tools at the lower left of the comic studio and plugins all follow the same rule.
- Some very old models could not be hidden before and stood in every list. They are put away as well.
- The model that decides for a plugin reads screenshots itself. No second model has to describe the picture first, so plugins react faster and cost less.
- Response times above one second are no longer cut in the relay list, and their colour is shown.

**Coding and comic studio**

- The price card lists the price of very long prompts separately. The main price is the usual one.
- Below full access, a command that deletes files for good that Git does not keep, such as `.env` or a local database, asks you once.
- In the comic studio, "draw it as we said before" first has the talking model write a complete description from the earlier conversation, which then goes to the picture model.
- Scanned PDF pages that were not read in time are read next time, and the model is told which pages are missing.
