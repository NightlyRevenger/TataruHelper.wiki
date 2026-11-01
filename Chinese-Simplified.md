# FAQ — 简体中文

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

遇到问题时，请先看本 FAQ 和[指南](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD)（英文）。如果仍无法解决，请到 [Discord](https://discord.gg/bSrpbd9) 提问，或附上诊断压缩包（**General → Collect diagnostics**）[提交 issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose)。

### 程序是怎么工作的？会被封号吗？

原理与 ACT 类似：程序从已知地址读取游戏内存，聊天来自聊天日志，剧情来自对话框。它不修改游戏及其文件，也不保存你的数据。它只是游戏和你选择的翻译引擎（Google Translate、DeepL 等）之间的中介。Square Enix 的规定一般禁止第三方工具，但目前没有听说过此类方式被检测或处罚：使用它与复制一行文字、在浏览器里翻译再粘贴结果相差不大。不过我们无法保证任何事，使用风险自负。

### 它能翻译什么？

所有进入聊天日志的内容、气泡中的剧情对话以及过场字幕。

### 在哪里下载，需要什么？

下载 [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe)。需要 64 位 Windows 10 或 11，游戏需运行在 DirectX 11（64 位客户端）下。无需安装 .NET。适用于国际服客户端（EU/NA/JP），包括免费试玩。

### 能在 Linux、macOS、主机上用吗？

Linux：游戏通过 Wine 运行时可以，参见 [Linux 上的 TataruHelper](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md)（英文）。macOS、32 位客户端、DirectX 9 和 PlayStation：不支持。

### 无法安装 / 杀毒软件报警。

Windows SmartScreen 会对任何尚未知名的程序发出警告：点击**更多信息**，然后点击**仍要运行**。部分杀毒软件会对读取其他程序内存的行为作出反应，请把程序加入例外（它位于 `%LocalAppData%\TataruHelper`）。如果出现 KERNEL32.dll 错误，请安装所有待安装的 Windows 更新。

### 游戏在运行，却提示 “Couldn't find FFXIV process”。

请依次检查：游戏先于 Tataru Helper 启动（或至少正在运行）；Tataru Helper 以管理员身份运行（它会自行请求，请勿取消）；游戏使用 DirectX 11 而非 DirectX 9；没有 Overwolf、RivaTuner 等覆盖层注入游戏；双显卡笔记本上游戏和程序使用同一块显卡。仍然不行：在管理员命令提示符中运行 `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` 重置文件夹权限，然后重启电脑。

### 状态正常，但什么都没翻译。

参见指南（英文）中的 [“When nothing is translated”](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated)：游戏内的聊天消息类型、**FF Language**、频道复选框、换一个引擎。

### 某个引擎不工作了。

免费引擎是通过其网页接口使用的，服务可能在一段时间内拒绝请求，尤其是连续请求很多之后。此时程序会自动切换到下一个已启用的引擎。你可以等大约一小时、重启程序、使用 VPN，或在 Translation 页面选择其他引擎。使用自己密钥的引擎（DeepL API、OpenAI 等）没有这个问题。如果某个引擎对所有人都坏了，请[告诉我们](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose)。

### 设置和日志在哪里？如何备份？

设置和 `Log.txt` 位于 `%AppData%\TataruHelper`；要备份设置，请复制其中的 `UserSettingsNew.json`。程序本体位于 `%LocalAppData%\TataruHelper`。在 Linux 上它们位于游戏的 Wine 前缀内：[见这里](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong)。**Collect diagnostics** 会替你打包日志。

### 程序如何更新？

自动更新：新版本在后台下载，并在程序重启时安装。**General → Tataru Updates** 显示版本并可立即检查。无需为此再次运行 `Setup.exe`。

### 如何更改字体、颜色或快捷键？

字体、颜色和行为在 Appearance 页面；快捷键在 Hotkeys 页面；聊天频道颜色在 Translation 页面。全部内容见[指南](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD)（英文）。系统或其他程序占用的组合无法分配，同一组合也不能重复使用。

### 我有双显卡、Overwolf、RivaTuner 或其他覆盖层。

请关闭游戏覆盖层。有双显卡时，在 AMD/Nvidia 控制面板中指定游戏使用的显卡。

### 运行程序时帧数下降。

在游戏中确认 “Limit frame rate when client is inactive” 已关闭：System Configuration → Display Settings → Frame rate。

### 台词被翻译两次、延迟或根本没翻译。

游戏更新后，读取文本的方式可能需要更新，请关注 [Discord](https://discord.gg/bSrpbd9) 的公告。否则请看上面的“什么都没翻译”，并在报告时附上诊断压缩包。

### 怎么翻译我自己的话来和外国人交流？

添加一个单独的聊天窗口，在其过滤器中选择 Echo 频道，然后在游戏中输入 `/e 你的内容`。

### 能把翻译放进 OBS 吗？

暂时还不能作为单独的来源；目前请捕获整个屏幕或游戏窗口。

### 我怎样才能帮忙？

在 [Crowdin](https://crowdin.com/project/tataru-helper) 翻译界面，通过 [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) 提交代码，或向其他人介绍这个项目。欢迎在 [Discord](https://discord.gg/bSrpbd9) 提问和提出想法。
