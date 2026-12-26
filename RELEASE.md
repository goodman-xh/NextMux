## NextMux 2.0.7

**新功能**

- 窗口里多了一位虚拟人物 Coco。她住在一个铺满整个窗口、数字一直在流动的数据世界里。有任务在运行时，她会搬运、码放数字方块或敲键盘。没有任务时，她会数羊、拧魔方、伸懒腰，困了就上床盖被子睡觉。你一开始打字或有任务运行，她马上起床。她用气泡告诉你哪个对话出了结果、正在做哪一步、有什么在等你确认，每句话都来自真实的进展。说话前她会走到没有文字的地方，气泡不会被正文盖住。漫剧的对话、画布和音乐制作里也一样，她会告诉你正在生成图片、视频还是配音，做到第几个。
- 模型操控右侧浏览器时，她会朝点击的位置伸手。模型操控你的电脑时，她跑到窗口边上，用双手拉开栏杆，从蓝光画出的指针里跳到桌面上，变成真人的样子，指出每一步操作的位置。点击处就在腿边时，她会轻轻踢一下。结束后指针重新出现，她从破口跳回窗口，栏杆随即复原。她不会挡住点击，也不会出现在发给模型的画面里。
- 左下角头像旁边的按钮可以随时开启或关闭 Coco，「壁纸」设置里也有同一个开关。原来的设置按钮移到了头像菜单里。壁纸和虚拟人物可以一起开，也可以只开一个。只要开着一个，就能调整遮罩和显示区域，柔化只作用于壁纸，人物始终清晰。设置里的预览就是整个窗口的缩小版，人物和壁纸都在里面。
- 切换到别的软件时，壁纸视频和虚拟人物也会继续动，不想要可以在「壁纸」页关掉。窗口最小化时自动暂停。
- 点击文件就能直接在客户端里看，不需要安装 Office：Excel 和 CSV 显示成表格，Word、PPT、PDF、电子书、Jupyter 笔记和 Markdown 显示成排好版的页面，压缩包列出里面的文件。对话里的链接、文件抽屉、输入框附件、AI 控制台和插件生成的文件都可以这样打开。表格里没有保存结果的常用公式，会直接算好显示。
- 你和模型可以同时使用电脑。你在一个软件里打字时，模型在别的软件里点击和输入，互不等待。你打的字不会丢，正在用输入法选字时会错开操作。Mac 和 Windows 都一样。
- 模型操控电脑时，总是先用不占你鼠标键盘的虚拟键鼠。只有窗口不接受时，才换成真实的鼠标键盘，做完这一步再换回来。Mac 和 Windows 都一样。
- 模型还能直接操作桌面图标和任务栏，在 Mac 上是桌面文件和程序坞。单击和双击不移动你的鼠标；右键和拖动会短暂使用真实鼠标，做完这一步就还给你。
- 模型用真实鼠标点击时，NextMux 靠在屏幕一侧，挡住下一个目标就自动换到另一侧。两侧都会挡住时，点击会穿过它。
- 几个对话可以同时操控电脑。操作不同窗口时同时进行；要用同一个窗口或真实鼠标键盘时自动排队，并写明在等什么。
- 聊了上千轮后，模型仍然能找到早先的做法。你说「按之前的方法来做」，它会查出当时的完整步骤和命令，再照着做。编程、AI 控制台和漫剧都可以。
- 编程、AI 控制台和漫剧的对话可以一直往上滚到第一条消息，几万条也不用点「加载更早」。往上看时，正在生成的回答不会把画面顶走。
- 把复制的对话 ID 粘贴到任何一个对话里，模型就能打开那个对话来查。AI 控制台和漫剧的对话列表也有复制 ID 的按钮。
- 你移动鼠标、滚动或打字时，模型会继续工作。只有你正在同一个窗口里打字时，它才等你停下。想让它停下来，按 Esc 或点停止。
- 应用操控里推荐的软件，点图标就下载，图标上显示进度，下完自动打开安装包。有新版本时，图标上会提示。
- AI 控制台更简单：不用再选中转商和模型，直接使用平台推荐的型号。没有登录或余额用完时，自动改用你自己的 API。输入框「+」右边新增「真实屏幕控制」图标，默认关闭，打开后这个对话可以操作整个桌面，不影响其他对话。
- AI 控制台可以拖入文件夹，也可以直接写文件或文件夹的路径，模型会自己打开来看。它只能打开你在这个对话里写过或拖进来的，只看不改。
- 左下角点头像或「未登录」打开的菜单重新排版，账号、余额和常用入口一眼能找到。
- 有新版本时，右上角的「更新」直接在客户端里下载并显示百分比，下载好后变成「重启」。安装进度一直显示到新版本打开为止。设置里的更新页也有同样的按钮。
- 「自动最优」的总开关现在真正管到每个选中转商的地方。打开后全部改为自动选择。关掉后恢复你以前选过的中转商，没有选过的地方显示「请选择」。只要有一处改成指定中转商，总开关就会自动关掉。

**编程**

- 创建对话分支时不再复制整个项目文件夹，文件很多的项目也能马上建好。需要和原对话的文件分开时，勾选「独立副本」。
- 所有模型列表默认只显示近 8 个月发布的模型，新模型会自动出现。你自己勾选过的模型不受影响。
- AI 控制台的回复更短：接到任务时说一句，完成后给出结果，中间的步骤和模型名称不再占地方。
- 在 AI 控制台里连续发送的消息会直接出现在对话里。模型正在操作时，做完手上这一步就会读到。
- 模型一次要看几个文件时，最多 5 个同时读取，大项目里更快。
- 「我的 API」能认出更多模型写法，例如 `opus5.5 high`、`opus5.5-high` 和 `opus5.5_high` 会合并成一个型号，思考档位和上下文在悬停的滑块里选。滑块新增 Max、Ultra 和自动档。
- 搜索不再只看前 5,000 个文件，现在最多 100,000 个。没有看完时会写明还剩多少。
- 子代理能完成更大的任务，最多 100 轮。快到上限时先写清楚做完了什么、还剩什么，没做完不会显示为已完成。
- 模型可以修改最大 16 MB 的文件，以前是 1 MB。
- 对话进行几个月也能正常使用。搜索能找到最近的每一条消息。对话数据库损坏时会自动救回能读的内容，磁盘满了没存下来的回答会提示。
- 上下文特别大的模型，没有手动选择大小时默认使用 25 万左右，避免整次请求按加倍的价格计费。你选过的大小不变。
- 定时任务运行很多次后，费用不再越来越高。
- 从某条回答新开对话时，会带上前面的摘要。很长的对话重启后，最新几轮的图片和改动记录不再消失。
- 会删掉整个磁盘、个人文件夹或项目外层文件夹的命令不会执行，完全访问时也一样。
- 你在两条消息之间手动改过的文件，模型会先重新读取，不会直接覆盖。
- 询问能不能写到项目外面时，会一直等你回答，不再 10 秒后自动拒绝。
- Mac 上，模型运行命令时使用的 Python、Git、Node 和你的终端一致。
- 模型在几个步骤之间来回重复、没有进展时，会先收到提醒，再重复就暂停。MCP 服务没有连上时，模型会说出是哪一个。
- Mac 的系统识别服务卡住时，图片和扫描件里的文字也能识别。
- 步骤后面显示的数量只取程序自己的统计，不再误取命令输出里的数字。
- 长对话自动压缩的次数约少一半，你交代过的要求优先保留。中转商用各种说法表示「内容太长」时都能认出，自动缩短后继续。
- 重复发送的内容更多按缓存价计费，长对话更省钱。使用自己的 API 时也一样，包括亚马逊 Bedrock 上的 Claude。
- 导入插件时会直接指出哪些地方需要改正，也可以直接选 `plugin.json`。0.1.x 里装过的插件会带进新客户端。

**修复**

- 按 OpenAI 格式对接的中转商生成图片时，也能使用参考图。
- 外部工具（MCP）选过「始终允许」后，不再重复询问。
- 新安装的客户端默认使用平台推荐的编程模型，不再停在旧型号上。
- 输入框能收到 Mac 表情面板里的表情，Mac 的「编辑」菜单增加了「表情与符号」。阿拉伯文、印地文、泰文等语言一次按键打出几个字时不再丢字，光标和选中的位置也对了，泰文不再出现方块。
- 弹出的菜单和提示不再透出后面的文字。
- 网络较慢时，外部工具（MCP）的推荐列表也能打开。
- 同一个对话再建分支时，名字后面会带编号，在列表里分得清。
- AI 控制台发给模型的窗口画面更小，字仍然看得清，图片的用量大约少三分之一到三分之二。
- 应用操控的标签很多时，正在看的那个始终露在外面，名字也看得更全。
- 文件标签很多时，自动滚动到正在看的那个。表格最后一行不再压住底部的说明。
- 中转商列表能完整显示商家名称，模型列表的倍率上下对齐。壁纸上的小字加了底色，不会再被亮的栏杆盖住。
- 使用自己的 API 或本机模型时，模型在同一个对话里会记得之前读过的文件和做过的操作，不再重做一遍。
- 模型操控电脑时，每查看一次窗口，发给模型的内容少了约四分之三，用同样的功能花更少的钱。
- 模型中途停下、等你决定时，任务显示为「已暂停」，不再当成已完成。点「继续任务」会接着已完成的部分往下做，不从头再来。长期目标不会自己往下跑，定时任务也不会记成成功。
- 模型按任务描述就能找到需要的工具。网页还没打开完就去读取时，会先等页面，不再直接失败。
- AI 控制台从第一条消息起就使用平台推荐的快速模型，能看图，也能操控标签窗口。
- 系统的权限弹窗只能由你自己处理，模型不能读取也不能点击。
- 模型输入一行带换行的文字时，会真的按下回车，聊天消息能直接发出去。
- 列表打开时直接点输入框，就能马上接着打字。
- 重新打开客户端时，窗口保持上次的大小和位置，不再缩回默认大小。Windows 上还会记住最大化。
- 重新打开客户端停在「应用操控」页，点击软件能直接打开。
- 模型第一次查看窗口时就按真实大小计算位置。
- Mac 上软件反应较慢时，模型第一次查看它的窗口不再只看到空白。
- Windows 上操控 .NET 软件时，列表能正确选中，多行文字保留换行，也不会把你正在用的窗口挤到后面。
- Windows 上用 Alt+Tab 切回来后，不移动鼠标直接点击也有反应。
- 你自己启动的插件正常完成后，不再自动向模型发请求，不会多花钱。
- 插件不用再选中转商和模型，平台已经设好默认的。没有登录或余额用完时，自动改用你自己的 API 或本机模型。
- 插件不会再按过时的画面点击：模型回答得太晚，或者窗口刚被别的任务用过，都会先重新看一次。
- 插件停下来时会写明原因，暂停的时间不再算进运行时限。
- 几个任务一起进行时不再互相影响：一个对话用完余额，不会停掉已经付过款的图片和视频；在同一个项目文件夹里撤销一个对话的命令，不会退回另一个对话写的内容。
- 输入框里的长路径和长链接会自动换行。从网页复制的图片可以直接贴进漫剧输入框。
- AI 控制台的输入框也能用麦克风说话了。Mac 上听写会自动加标点，几种语言的两句话之间会留空格。
- 插件启动窗口的「遇到情况时交给 AI 控制台处理」写明了作用和费用。
- Windows 上选择最小化着的软件后，AI 控制台可以马上操作它。
- 插件结束后，「按 Esc 退出插件控制」的提示会马上消失。设置里显示插件自己的图标。Windows 上较旧的软件图标不再带灰框，也不会缩得很小。
- Coco 在屏幕上时，她说的话不会再和你发出的消息叠在一起。
- 被操控的窗口有一部分压在客户端下面时，Coco 会站在看得见的一侧，不再被客户端挡住。
- AI 控制台较窄时，输入框的提示文字不再被按钮遮住一半。
- 抽屉打开时，鼠标停留的提示文字不再闪烁。
- 在「添加自有 API」里手动输入地址时，输入框不再丢失焦点。
- 关闭 Coco 后，重新打开或更新客户端都会保持关闭。
- 漫剧对话里的图片、视频、音频和文件卡片更紧凑，竖图和方图也不再占满一屏，点击可以看大图。计费说明在明亮的图片上也能看清。
- 新的漫剧对话马上出现在左侧列表里。没有选文件夹的对话不再显示内部文件夹名。
- 漫剧里选好中转商后，旁边直接列出当前模式的模型。还没选模型时会提示「请先选择模型」，点一下就能选。
- 打开模型或中转商列表时，会直接滚动到正在使用的那一个。
- 「添加自有 API」里推荐的模型更新为各家目前在售的型号。
- 在漫剧画布里新建或点选卡片后，下面的提示词面板会自动露出来。
- 剪辑页打开时或加入素材后，会滚动到那个片段，预览马上有画面。播完停在最后一帧，不再变黑。重新打开客户端后，点返回会回到原来的对话。工具栏和属性面板更清楚。
- 在模型列表里搜索，也能找到没有显示出来的较早型号，勾选后就能用。
- 图片或视频模型不支持项目的画面比例时，会选最接近的比例，竖屏不会变成方图。
- 音乐制作会自动填好推荐的文案模型。
- Mac 上切换输入法时出现的小标记，不会再留在窗口上。
- Windows 上最小化再恢复窗口时，不再留下残影。
- 中转商的报价正在变动时，模型列表也保持完整。
- 重新打开客户端，或者从对话进入画布、剪辑台时，漫剧项目会先读入。以前画布看起来是空的，加进去的内容也不会保存。
- 从对话或素材库「发送到剪辑」时，素材总是加进这条对话自己的时间线，不会进到别的项目。
- 插件和臭皮匠的模型列表，也只列出近几个月发布的型号。
- AI 控制台需要授权时，「应用操控」页会直接显示询问。
- 只生成了声音或图片时，不再显示「+0 −0」。
- 打开文件时，右侧文件列表会自动展开并滚动到它。
- 回复里的文字和步骤始终按发生的先后显示。
- 没有安装 VC++ 运行库的 Windows 电脑也能直接打开客户端。
- 在较早的 Windows 10 上，屏幕边框、指针和人物不再在截图和共享屏幕里变成黑块。
- 在 macOS 11 到 12.2 上，软件自己弹出的菜单和对话框会显示在标签画面里。
- 模型操作最小化或隐藏的窗口时，不再误以为窗口已经关闭。点输入框后，光标停在点击的位置。
- Coco 回到窗口时，会等窗口停稳，再从标志的洞口跳进去。系统菜单里也能开关她。
- 几个任务同时操作桌面时，Coco 等最后一个结束才回家。她始终在最上层，任务栏和 Dock 也挡不住她。
- Coco 在桌面上的走路、起步、停下和踢腿全部重做，像真人一样连贯，大小跟着屏幕按比例变化。她的床现在靠着房间的墙角。
- 应用标签上会转圈显示哪个应用正在工作。你在看别的标签时，Coco 会说出是哪个应用做好了。
- AI 控制台需要点很小的东西时，会近看那一小块，看到的和屏幕上每个像素都一样。
- 打开客户端时不再先闪一下白色窗口（Windows）。第一次打开的设置页会先选中系统的语言。开机动画、设置页和弹窗打开时，按住窗口顶部都能拖动窗口。
- 模型操作桌面时，虚拟指针一直看得见，Windows 上也改成了紫色，不会和你的鼠标混淆。
- 漫剧的剪辑预览、导出成片、配音和字幕直接使用安装包自带的解码组件，不用再另外下载。
- Windows 上放在同一个文件夹里的两个软件，可以分别打开和操控。
- AI 控制台操作的软件登录后换了窗口，或者弹出新窗口时，任务会跟过去接着做，不再停下。
- Windows 上的列表被别的窗口盖住一部分时，模型会点露出来的地方，双击能正常打开。
- 电脑时间不准时，用量页和充值窗口也能正常使用。账单历史里点「加载更多」后，不会再被新的回复收回去。
- 窗口很窄时，对话里的提示会自动换行，不再被「已停止」盖住。
- 使用自己的 API 或本机 Ollama 时，模型在工具步骤之间会接着想，不再每一步重新思考。「加载模型能力」只标出真正支持的思考档位。
- 漫剧对话能记住整份长剧本。以前每条回复只有前 2000 字会发给模型。
- 漫剧里选几张图就生成几张，选的画面比例在 4K 下也有效。画布上配音的语速设置现在有效。
- 参考图超过 5 MB 或者是 GIF 时，会自动缩小后发送。能放几张参考图，按所选中转商的实际数量提示。
- 「图片转视频」和「主题一键成片」能使用 Veo 3.1，更多视频模型可以直接下单。
- 视频已经接单但中途断线时，再次点击会取回原来那一个，不会重复付费。
- 点赞、点踩或者中断任务后，下一条消息不再让整段对话重新按原价计费。
- 被操控的窗口正在移动或切换标签时，模型不再看到空白窗口。
- 选择应用时，图标下的窗口标题在壁纸和 Coco 上也能看清。

**安全**（「只读」和「工作区写入」权限）

- 项目自带的设置不能再让程序在保护之外启动。检查代码用的编译器和语言服务也在保护里运行。
- 「始终允许」过的命令，换成会影响其他文件的参数时重新询问。
- 更多存放密钥的文件不再允许读取。Mac 上受保护的命令不能再连接 Docker、tmux 等已打开的程序，需要时可以单独允许。Windows 上命令写到存放密钥的文件夹时会先询问。
- 点击打开名字像应用的文件夹时，只在访达里显示它，不会启动它。

**安装提示**

请只从 [NextMux 官网](https://nextmux.app/download) 或本发布页下载。校验不符时请停止安装。正在使用 2.0.6 或更早版本时，需要手动安装这一次，以后的版本会直接在客户端里更新。

如果 Mac 提示「已损坏」，请先核对安装包的校验值，并把 NextMux 拖入「应用程序」。双击安装盘中的 `复制命令 Copy.txt`，把里面的命令复制到终端。也可在[官网下载页](https://nextmux.app/download)一键复制。

## English

**New**

- Coco, a virtual character, lives in the window, in a world of flowing digits that fills it. While tasks run she carries and stacks blocks of digits or types. When nothing runs she counts sheep, turns her magic cube or stretches, and when she is tired she sleeps under the quilt of her bed. As soon as you type or a task runs she is up. Her speech bubble tells you which conversation has its result, which step is running and what waits for you, always from what really happens. Before she speaks she walks to a place without text, so the page does not cover her words. She does the same in the comic studio, where she tells you whether pictures, videos or voices are being made and how many are done.
- When a model uses the browser on the right, she reaches towards the place of the click. When it controls your computer, she runs to the edge of the window, pulls the bars apart with both hands, jumps through a pointer drawn in blue light onto the desktop, turns into a real woman there and points at every action, with a light kick when the place is right beside her legs. When it is done the pointer comes back, she leaps home through the hole in it, and the bars close. She never blocks a click and never appears in the pictures sent to the model.
- The button next to your picture at the bottom left shows or hides Coco at any time, the same switch as on the Wallpaper page. Settings is now in the menu behind your picture. Wallpaper and character can be on together or one by one; with either of them on, mask and visible area can be adjusted; blur only softens the wallpaper, and she stays sharp. The preview in Settings is a small copy of the whole window, with the character and the wallpaper in it.
- The video wallpaper and the character keep moving while you use another app. The Wallpaper page has a switch for it. They pause while the window is minimized.
- Files open inside NextMux with a click, without Office: Excel and CSV as tables, Word, PowerPoint, PDF, e-books, Jupyter notebooks and Markdown as pages, archives as a list of what is in them. It works for links in conversations, the Files drawer, attachments, the AI Console and files made by plugins. Common formulas saved without a result are calculated.
- You and a model can use the computer at the same time. While you type in one app, it clicks and types in another, and neither waits for the other. No letter of yours is lost, and while your input method is composing a word it waits for the gap. This works on macOS and on Windows.
- When a model controls the computer it always starts with a virtual mouse and keyboard and leaves yours free. Only when a window does not accept them does it take the real ones, for that step alone. This is the same on macOS and on Windows.
- A model can also use desktop icons and the taskbar, on a Mac the files on the desktop and the Dock. Clicks and double clicks leave your mouse alone; a right click or a drag takes the real mouse for that step and hands it back.
- While a model uses the real mouse, NextMux stays at one side of the screen and changes sides by itself when it covers the next target. Where both sides would cover it, the click goes through NextMux.
- Several conversations can control the computer at the same time. In different windows they work side by side; for the same window, or for the real mouse and keyboard, they take turns by themselves and say what they are waiting for.
- Even after thousands of rounds a model finds how something was done earlier. Say "do it the way we did before", and it looks up the full steps and commands of that time and follows them. This works in Coding, the AI Console and the comic studio.
- Conversations in Coding, the AI Console and the comic studio scroll up to the very first message, even with tens of thousands of them and without "Load earlier". While you read further up, an answer that is still being written does not push the page away.
- Paste a copied conversation ID into any conversation, and the model can open that conversation and look things up. The lists of the AI Console and the comic studio have a button that copies the ID, too.
- A model keeps working while you move the mouse, scroll or type. It waits only while you type in the very window it is using. Press Esc or Stop to end it.
- Suggested apps on the App Control page download with one click. The icon shows the progress, the installer opens by itself, and the icon tells you when a newer version is there.
- The AI Console is simpler: there is no relay or model to choose, it uses the model the platform recommends. When you are not signed in, or your balance is used up, it uses your own API by itself. A new icon to the right of the + allows control of the whole desktop. It is off by default and counts for that one conversation only.
- You can drop a folder into the AI Console or just type the path of a file or folder, and the model opens it. It can open only what you typed or dropped in that conversation, and it never changes anything.
- The menu behind your picture at the bottom left has a new layout: account, balance and the entries you use most are easy to find.
- When there is a new version, Update at the top right downloads it inside NextMux and shows the percentage, then turns into Restart. The installation progress stays until the new version is open. The update page in Settings has the same buttons.
- The main Auto-best switch now covers every place where a relay is chosen. On: all of them choose automatically. Off: the relays you chose before come back, and places without one ask you to select. When a single place uses a fixed relay, the main switch goes off by itself.

**Coding**

- Branching a conversation no longer copies the project folder, so it works at once even in very large projects. Tick the separate copy when the branch should not share its files.
- All model lists show models released in the last 8 months by default, and new ones appear by themselves. Models you ticked yourself stay.
- The AI Console answers briefly: one line when it takes the job, then the result. The steps in between and the model name no longer take up room.
- Messages you send one after another in the AI Console appear in the conversation at once. While the model is working, it reads them after the step at hand.
- When a model wants several files, up to 5 are read at the same time, which is quicker in large projects.
- "My API" recognises many more spellings of a model: `opus5.5 high`, `opus5.5-high` and `opus5.5_high` become one entry, with thinking level and context on the sliders next to it. The slider now also has Max, Ultra and Auto.
- A search no longer ends after the first 5,000 files. It covers up to 100,000 and says how many are left when it did not see all.
- Sub-agents finish larger tasks, with up to 100 turns. Near the limit they write down what is done and what is open, and unfinished work is no longer shown as finished.
- Models can edit files of up to 16 MB instead of 1 MB.
- Conversations can go on for months. Search finds the newest messages too, a damaged conversation database is repaired with everything that can still be read, and a notice tells you when a full disk kept an answer from being saved.
- Models with a very large context use about 250,000 tokens unless you choose a size, so a request is not billed at the doubled price for long prompts. A size you chose stays.
- Scheduled tasks no longer cost more with every run.
- A new conversation started from an answer takes the summary before it along. After a restart, very long conversations keep the pictures and the change records of the latest rounds.
- Commands that would delete a whole disk, your personal folder or the folder around the project are never run, not even with full access.
- Files you changed by hand between two messages are read again before the model edits them.
- The question whether a file outside the project may be written waits for your answer. It no longer refuses by itself after 10 seconds.
- On a Mac, commands of a model use the same Python, Git and Node as your terminal.
- A model that repeats the same steps without getting further is told so first, and paused if it goes on. When an MCP server is not connected, the model names it.
- Text in pictures and scans is recognised even when the recognition service of macOS is stuck.
- Numbers behind a step come only from the program itself and are no longer read from the output of a command.
- Long conversations are summed up about half as often, and what you asked for is kept first. "Too long" is understood in the many wordings relays use, and the conversation is shortened and goes on.
- More of what is sent again is billed at the cached price, which makes long conversations cheaper. This also holds for your own API, including Claude on Amazon Bedrock.
- Importing a plugin names the places that need correcting, and `plugin.json` can be chosen directly. Plugins installed in 0.1.x are carried over.

**Fixed**

- Reference pictures also work with relays that use the OpenAI format.
- External tools (MCP) no longer ask again after "Always allow".
- A new installation starts with the coding model the platform recommends instead of an old one.
- Input fields take emoji from the emoji panel of macOS, and the Edit menu has an entry for it. Arabic, Hindi, Thai and other languages no longer lose letters when one key types several, the caret and the selection are in the right place, and Thai shows no boxes.
- Menus and hints no longer let the text behind them shine through.
- The list of external tools (MCP) also opens on slow networks.
- Further branches of the same conversation get a number, so they can be told apart in the list.
- The pictures of a window that the AI Console sends to the model are smaller and still readable, which saves about one to two thirds of their tokens.
- With many app tabs the one you look at is always in sight, and more of each name can be read.
- With many file tabs, the strip scrolls to the open one. The last row of a table no longer covers the line below it.
- The relay list shows names in full, and the multipliers of the model list stand in one column. Small text on the wallpaper has a ground of its own, so bright bars no longer swallow it.
- With your own API or a local model, the model now remembers the files it read and the work it did earlier in the same conversation, instead of doing it again.
- When a model controls the computer, each look at a window sends it about three quarters less text, so the same work costs less.
- When a model stops early and waits for you, the task shows as paused, no longer as finished. Continue goes on from there and does not start over. A goal does not run on by itself, and a scheduled task is not counted as a success.
- A model finds the tools it needs from a description of the task, and waits for a page that is still opening instead of failing.
- The AI Console uses the fast model the platform recommends from the first message on. It can see pictures and control the tab window.
- Permission prompts of the system are yours alone: a model can neither read nor click them.
- When a model types a line that ends with a line break, Return is really pressed, so chat messages are sent.
- With a list open, one click into the message field closes it and puts the caret there.
- The window opens again at the size and place it had, instead of shrinking to the default size. On Windows it also stays maximized.
- Apps can be opened at once when NextMux starts on the App Control page.
- The first look a model takes at a window already uses its real size.
- When a Mac app answers slowly, the first look at its window is no longer empty.
- In .NET programs on Windows, list entries are selected reliably, line breaks are kept, and the window you work in stays in front.
- On Windows, a click right after switching back with Alt+Tab counts even if the mouse did not move.
- A plugin you started yourself no longer sends a model request when it finishes normally, so it costs nothing extra.
- You no longer pick a relay or model for a plugin; the platform sets one. When you are not signed in or your balance is used up, the plugin uses your own API or a local model by itself.
- A plugin no longer clicks by an outdated picture: when the model answers too late, or another task has just used the window, it looks again first.
- A plugin that stops says why, and breaks no longer count towards its time limit.
- Tasks that run side by side no longer disturb each other: a conversation that uses up the balance does not stop pictures and videos already paid for, and undoing a command in one conversation keeps what another one wrote in the same project folder.
- Long paths and links wrap in every input box. Pictures copied from a web page can be pasted into the comic composer.
- The AI console takes dictation too. On the Mac, dictated text gets punctuation, and two spoken sentences are separated by a space in languages that write one.
- The plugin start window now says what handing situations to the AI Console does and that it costs tokens.
- On Windows, the AI Console can work at once with an app that was minimized when you picked it.
- The "press Esc to leave plugin control" hint goes away as soon as the plugin has ended, and Settings shows each plugin with its own icon. On Windows, older app icons no longer come small and in a grey frame.
- Coco's words no longer show through the messages you sent.
- When the window being controlled lies partly under the client, Coco stands where you can see her.
- The hint in a narrow AI console input is no longer cut in half.
- Hints under the mouse no longer flicker while a drawer is open.
- Typing the address by hand in "Add your own API" no longer loses the caret after the first letter.
- Once you switch Coco off, she stays off after a restart or an update.
- Pictures, videos, audio and files in comic conversations take much less room; click one to see it large. The billing note stays readable on bright pictures.
- A new comic conversation is in the list on the left at once, and one without a folder no longer shows the name of an internal folder.
- After choosing a relay in Comic, the models of the current mode are listed next to it. Without a model the page asks you to select one and opens the list.
- The model and relay lists open at the entry in use.
- A search in a model list also finds older models that are not shown. Tick one to use it.
- "Add your own API" suggests the models each provider sells today.
- When you add or click a card on the comic canvas, the panel for its prompt comes into sight.
- The video editor scrolls to the clip when it opens and when you add one, and stays on the last picture at the end instead of turning black. Its toolbar and panels are easier to read.
- When a picture or video model lacks the ratio of the project, the closest one is used, so upright stays upright.
- The music studio fills in the recommended model for lyrics.
- On a Mac, the small badge shown when the input source changes no longer stays on the window.
- On Windows, minimizing and restoring the window no longer leaves a ghost of it on the screen.
- The model list stays complete while relays change their offers at the same moment.
- A comic project is read in again after a restart, and when you go to the canvas or the editor from a conversation. Before, the canvas looked empty and what you added there was not saved.
- "Send to edit" from a conversation or the library adds the clip to the timeline of that conversation, never to that of another project.
- The model lists of plugins and of the Council also show only models released in the last months.
- When the AI Console needs your permission, the App Control page shows the question itself.
- A turn that only made sounds or pictures no longer shows "+0 −0".
- When a file opens, the list on the right opens its folder and scrolls to it.
- Words and steps of a reply always stand in the order they happened.
- NextMux opens on Windows computers without the VC++ runtime.
- On early versions of Windows 10 the screen frame, the pointers and the character no longer turn into black areas in screenshots and shared screens.
- On macOS 11 to 12.2 the menus and dialogs an app opens appear in the picture of its tab.
- A model no longer takes a minimized or hidden window for a closed one, and the caret stays where a click in a text field put it.
- Coco waits until the window stands still and then leaps back in through the hole in the logo. The system menu also shows or hides her.
- When several tasks work on the desktop at once, Coco goes home after the last one ends. She is always in front, also of the taskbar and the Dock.
- Coco walks, sets off, stops and kicks in a new way on the desktop, fluid like a real person, and her size follows the screen. Her bed now stands in the corner of her room.
- A turning mark on an app tab shows where work is going on. While you look at another tab, Coco names the app whose task is done.
- When the AI console has to hit something very small, it takes a close look at that place, with every pixel as on the screen.
- The app no longer flashes a white window when it starts (Windows). The first setup page opens in the language of the system. The window can be moved by its top during the start animation, the setup and while a dialog is open.
- The virtual pointer stays visible while a model works on the desktop. On Windows it is now violet too, so it cannot be mistaken for your own pointer.
- Comic previews, exports, voice mixing and subtitles use the decoder that comes with the client. There is nothing extra to download.
- On Windows, two apps in the same folder can be opened and controlled separately.
- When an app the AI Console works in changes its window, after signing in or by opening another one, the task follows it and goes on.
- On Windows, a list that lies partly under another window opens its entries again: the model double-clicks where it can be seen.
- With a wrong computer clock, the usage page and the top-up window work. "Load more" in the billing history is no longer undone by the next reply.
- In a narrow window, notices in a conversation wrap and are no longer covered by "Stopped".
- With your own API or a local Ollama, a model goes on from its earlier thinking between tool steps instead of starting over. "Load model capabilities" marks only the thinking levels that are really supported.
- A comic conversation remembers a long script as a whole. Before, only the first 2,000 characters of each reply were sent to the model.
- In comics you get as many pictures as you choose, in the shape you choose, at 4K as well. The speech speed on canvas cards works.
- Reference pictures above 5 MB and GIFs are sent as a smaller copy. The number of reference pictures you can add follows the relay you chose.
- "Image to video" and "One-click topic film" work with Veo 3.1, and more video models can be ordered.
- When the connection breaks after a video was accepted, clicking again fetches that video instead of ordering and paying for a second one.
- After a like, a dislike or an interrupted task, the next message no longer bills the whole conversation at the full price again.
- A model no longer sees an empty window while that window is being moved or its tab is changing.
- Window titles in the app picker are easy to read over a wallpaper and over Coco.

**Security** (read only and workspace write)

- Settings that come with a project can no longer start programs outside the protection. Compilers and language servers used for checking code run inside it too.
- A command you always allow asks again when an option lets it reach other files.
- More files that hold keys can no longer be read. On a Mac, protected commands no longer reach programs that are already open, such as Docker or tmux, unless you allow that run. On Windows, NextMux asks before a command that names a folder with keys.
- Opening a folder that is named like an app only shows it in Finder and does not start it.

**Install.** Download only from this page or the [NextMux website](https://nextmux.app/download) and check the file against `SHA256SUMS.txt`. From 2.0.6 and earlier this one has to be installed by hand; later versions update inside NextMux. If macOS reports that NextMux is damaged, first verify the installer checksum and drag NextMux into Applications. Open `复制命令 Copy.txt` in the disk image to copy the command for Terminal. The [download page](https://nextmux.app/download) also provides a copy button.
