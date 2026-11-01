# FAQ — English

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

If something does not work, go through this FAQ and the [Guide](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD). If that does not help, ask in [Discord](https://discord.gg/bSrpbd9) or [open an issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose) with the diagnostics archive (**General → Collect diagnostics**).

### How does the app work? Can I get banned?

The principle is similar to ACT: the app reads the game's memory at known addresses, the chat log for chat and the dialogue boxes for story. It does not modify the game or its files, and it does not store your data. It sits between the game and the translation engine you chose (Google Translate, DeepL, and so on). Square Enix's rules forbid third-party tools in general, but nothing like this has been known to be detected or punished: using the app is not very different from copying a line, translating it in a browser and pasting the answer. We cannot promise anything, though; you use it at your own risk.

### What can it translate?

Everything that reaches the chat log, the story dialogue in the bubbles, and the cutscene subtitles.

### Where do I get it, and what does it need?

Download [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). It needs 64-bit Windows 10 or 11 and the game in DirectX 11 (64-bit client). No .NET to install. It works with the global client (EU/NA/JP), including the free trial.

### Does it work on Linux, macOS, consoles?

Linux: yes, when the game runs under Wine; see [TataruHelper on Linux](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md). macOS, the 32-bit client, DirectX 9 and PlayStation: no.

### I cannot install it / the antivirus complains.

Windows SmartScreen shows a warning for any program it does not know yet: select **More info**, then **Run anyway**. Some antivirus programs react to the way the app reads another program's memory; add the app to its exceptions (the program lives in `%LocalAppData%\TataruHelper`). If you get a KERNEL32.dll error, install all pending Windows updates.

### "Couldn't find FFXIV process", but the game is running.

Check, in this order: the game was started before Tataru Helper (or at least is running); Tataru Helper runs as administrator (it asks for it; do not cancel); the game uses DirectX 11, not DirectX 9; no overlay such as Overwolf or RivaTuner is injected into the game; on a laptop with two video cards the game and the app use the same one. Still nothing: reset folder permissions with `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` in a command prompt run as administrator, then restart the computer.

### The status is fine, but nothing is translated.

See [When nothing is translated](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated) in the Guide: the chat message types in the game, the **FF Language**, the channel checkboxes, another engine.

### An engine stopped working.

Free engines are used through their web interfaces, and a service may refuse requests for a while, especially after many in a row. The app then switches to the next enabled engine by itself. You can wait about an hour, restart the app or use a VPN, or choose another engine on the Translation page. Engines with your own key (DeepL API, OpenAI and others) do not have this problem. If one engine breaks for everyone, [tell us](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### Where are the settings and the log? How do I back them up?

Settings and `Log.txt` are in `%AppData%\TataruHelper`; to back up your settings, copy `UserSettingsNew.json` from there. The program itself is in `%LocalAppData%\TataruHelper`. On Linux they are inside the game's Wine prefix: [see here](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). **Collect diagnostics** packs the log for you.

### How does the app update?

By itself: new versions download in the background and install when the program restarts. **General → Tataru Updates** shows the version and can check at once. Do not run `Setup.exe` again for that.

### How do I change the font, colors or hotkeys?

Font, colors and behaviour are on the Appearance page; hotkeys on the Hotkeys page; the colors of chat channels on Translation. Everything is described in the [Guide](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD). A combination used by the system or another program cannot be assigned, and each one can be used only once.

### I have two video cards, Overwolf, RivaTuner or another overlay.

Disable game overlays. On two video cards, force the game to use one in the AMD/Nvidia control panel.

### FPS drops while the app is running.

In the game, make sure "Limit frame rate when client is inactive" is off: System Configuration → Display Settings → Frame rate.

### The line is translated twice, late, or not at all.

Right after a game patch the way the text is read may need an update; watch the announcements in [Discord](https://discord.gg/bSrpbd9). Otherwise see "nothing is translated" above, and include the diagnostics archive when you report it.

### How do I translate my own text to talk to foreigners?

Add a separate chat window, choose the Echo channel in its filter and write in the game with `/e your text`.

### Can I put the translation into OBS?

Not as a separate source yet; capture the whole screen or the game window for now.

### How can I help?

Translate the interface in [Crowdin](https://crowdin.com/project/tataru-helper), send code through a [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md), or tell others about the project. Questions and ideas are welcome in [Discord](https://discord.gg/bSrpbd9).
