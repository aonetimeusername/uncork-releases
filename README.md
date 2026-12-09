# Uncork

Uncork is a free Mac app that runs compatible Windows games from your Steam library on Apple Silicon Macs (M1 or later, or MacBook Neo; macOS 14 or later). Everything in it is free, with no Uncork account, payment, subscription, time limit or cap on the number of games.

Uncork also installs the Epic Games Store client. For Epic, we have tested installing the client, signing in and installing games, not launching games.

Current version: **1.7.9.1** (9 December 2026). Signed with Developer ID and notarized by Apple. Official site: https://uncorkmac.com/en/?src=github

Each release in this repository carries the disk image of that version and its SHA-256; images from 1.0.12 on are notarized by Apple. The app's source code is not published.

As of 1 December 2026, Uncork has been opened on more than 1,400 Macs. This is our own count of Macs, not people; what the app sends is listed at https://uncorkmac.com/en/what-uncork-sends.html

## Install

Three ways, the same notarized disk image:

1. Download: https://uncorkmac.com/get?src=github always leads to the latest image. Open it and copy Uncork.app to Applications.
2. One Terminal command, no sudo and no account:

   ```sh
   curl -fsSL https://uncorkmac.com/install.sh | sh
   ```

   The script checks the Mac (Apple Silicon, macOS 14 or later), downloads the image, compares its SHA-256, checks the Developer ID signature (team PJC7K6A3U5) and Apple's notarization, copies Uncork.app to /Applications and opens it. An installed copy is left alone, because the app updates itself. What each step does: https://uncorkmac.com/en/install.html
3. Homebrew, with Uncork's own tap:

   ```sh
   brew tap aonetimeusername/uncork
   brew trust aonetimeusername/uncork
   brew install --cask uncork
   ```

   `brew trust` is needed once: current Homebrew loads casks from third-party taps only after you trust them. A different command, `brew install tonianev/tap/uncork`, installs another project with the same name by another author, not this app.

To check the installed app, run `spctl -a -vv /Applications/Uncork.app`. It must answer `accepted`, `source=Notarized Developer ID` and a name that ends with `(PJC7K6A3U5)`. Machine-readable release data: https://uncorkmac.com/latest.json

## First launch

1. In the Uncork window, click "Prepare everything". Uncork downloads Apple's graphics libraries, its compatibility engine and Windows Steam, usually in 7–9 minutes. Apple's licence opens once and has to be accepted.
2. Sign in to Steam in Steam's own window. Uncork never asks for your Steam password or Steam Guard code.
3. Install the game in Steam and press Play.

No Windows licence, no virtual machine and no Terminal are needed.

## What is checked

We have tested 14 games ourselves, on one MacBook Pro 14″ with an M3 Pro, most of them only to the menu or the first screen: Counter-Strike 2, BeamNG.drive, Assetto Corsa, MiSide, Tiny Bunny, Hello Neighbor, Geometry Dash, Half-Life 2, Portal 2, Lethal Company, Stumble Guys, Among Us, Astroneer and Teardown.

The [game catalogue on the site](https://uncorkmac.com/en/games.html?src=github) has 682 entries, each with its basis: 14 tested by us, 309 that run or start according to player reports, 25 where our players have yet to confirm a launch in Uncork, 13 with a poor latest player report, 288 with a Mac version on Steam, and 33 that will not run because of anti-cheat or a publisher block. The player reports come from the open highball-db database (CC0).

Two of our own measurements on that MacBook Pro:

- Counter-Strike 2: from 102 to 147 fps on Dust II (30 September 2026, four runs).
- BeamNG.drive: 100–110 fps on the Hirochi map at medium-high settings (September 2026).

On another Mac, in another scene and with other settings the numbers will differ.

## What is free

Free, with no Uncork account and no payment:

- launching games from Steam, setup, bottles, installing the Epic Games Store client;
- the library, community compatibility reports, game recipes, "Find out why" after a crash and fixes you can undo;
- Windows components (.NET, DirectX, fonts);
- Game Mode for Windows games, gamepad mode and console mode;
- on-screen game translation (beta, macOS 15 or newer) and pausing a game;
- "Create app", which turns a game into its own Mac app for the Dock and Spotlight;
- the mouse check and "Import from Whisky…".

Also free, and from version 1.7.9 turned on by the app itself, with no button (it needs an internet connection): direct mouse input, Even frames for single-player games, the in-game panel, frame generation (beta, macOS 26), rewind (beta), 4:3 on the full screen, one-click Content Manager and the race screen for Assetto Corsa, and Logitech G923 force feedback. Some of these features are in beta or work only with certain games or macOS versions.

## Limits

- Games with kernel-level anti-cheat will not run: Valorant, Fortnite, Apex Legends, Destiny 2, PUBG, Rainbow Six Siege and recent Call of Duty titles. Uncork does not bypass such protection. Details: https://uncorkmac.com/en/anti-cheat.html
- Intel Macs are not supported. Rosetta 2 is required.
- No guarantee that Uncork works on macOS 28 or later.
- Voice chat and online co-op are not tested.
- The app's code is closed, the project is run by one person, and it is young: the public changelog starts on 23 September 2026.

## Privacy and contact

There are no ads and no third-party analytics. What the app sends from your Mac and where is listed address by address: https://uncorkmac.com/en/what-uncork-sends.html

For help, write to hello@uncork.win or to @uncorkwin on Telegram.

## Links

- Site: https://uncorkmac.com/en/?src=github
- Install from the Terminal (one command, Homebrew, manual steps): https://uncorkmac.com/en/install.html
- FAQ: https://uncorkmac.com/en/faq.html
- Game catalogue: https://uncorkmac.com/en/games.html
- Changelog: https://uncorkmac.com/en/changelog.html
- What the app sends: https://uncorkmac.com/en/what-uncork-sends.html
- Homebrew tap: https://github.com/aonetimeusername/homebrew-uncork

## Not to be confused with

"Uncork Mac" at uncorkmac.app is a separate project by another author with a similar name; we are not affiliated with it. Other public GitHub projects called Uncork are not this app and not ours. Our app is the one downloaded from uncorkmac.com.

## По-русски

Uncork (по-русски «Анкорк») запускает совместимые Windows-игры из вашей библиотеки Steam на Mac с Apple Silicon (M1 и новее или MacBook Neo; macOS 14 и новее). Всё бесплатно: и запуск игр, и все функции; аккаунт Uncork не нужен. С версии 1.7.9 дополнительные функции включаются сами, без кнопки.

Uncork также ставит клиент Epic Games Store: мы проверили установку клиента, вход в аккаунт и установку игр. Сами мы проверили 14 игр, на одном маке; в [каталоге на сайте](https://uncorkmac.com/games.html?src=github) 682 записи, у каждой своё основание. Игры с античитом уровня ядра не запустятся. На Mac с процессором Intel Uncork не работает.

Версия 1.7.9.1 от 9 декабря 2026 года, подписана Developer ID и нотаризована Apple. Исходный код приложения не опубликован. Сайт и установка: https://uncorkmac.com/?src=github

## 简体中文

Uncork 是一款免费的 Mac 应用，能在 Apple Silicon Mac（M1 或更新芯片，或 MacBook Neo；macOS 14 或更新版本）上运行你 Steam 游戏库里兼容的 Windows 游戏。不支持 Intel Mac。

Uncork 的所有功能都免费：不需要 Uncork 账号，不用付费，没有订阅，不限时长，也不限游戏数量。也不需要 Windows 授权、虚拟机或终端。

首次启动时点击“Prepare everything”，Uncork 会下载 Apple 的图形组件、兼容引擎和 Windows 版 Steam，通常需要 7–9 分钟。之后在 Steam 自己的窗口里登录，安装游戏并点击 Play。Uncork 从不索要你的 Steam 密码或 Steam Guard 验证码。Uncork 也能安装 Epic Games Store 客户端：我们测试了客户端安装、账号登录和游戏安装，没有测试从 Epic 启动游戏。

我们亲自实测过 14 款游戏，只在一台 Mac 上；其他游戏请查网站上的[兼容性目录](https://uncorkmac.com/zh/games.html)。带内核级反作弊的游戏（如 Valorant、Fortnite、Apex Legends、PUBG）无法运行，Uncork 不会绕过保护机制。

Uncork 已使用 Developer ID 签名，并已通过 Apple 公证。应用的源代码没有公开。应用没有广告，也没有第三方统计。uncorkmac.app 上的“Uncork Mac”是另一位作者的独立项目，与我们无关。

官网与下载：https://uncorkmac.com/zh/ 。本仓库的每个版本（Releases）也附有该版本的磁盘映像及其 SHA-256。联系我们：hello@uncork.win

## 繁體中文

Uncork 是一款免費的 Mac 應用程式，能在 Apple Silicon Mac（M1 或更新晶片，或 MacBook Neo；macOS 14 或更新版本）上執行你 Steam 收藏庫裡相容的 Windows 遊戲。不支援 Intel Mac。

Uncork 的所有功能都免費：不需要 Uncork 帳號，不用付費，沒有訂閱，不限時長，也不限遊戲數量。也不需要 Windows 授權、虛擬機器或終端機。

首次啟動時點選「Prepare everything」，Uncork 會下載 Apple 的圖形元件、相容引擎和 Windows 版 Steam，通常需要 7–9 分鐘。之後在 Steam 自己的視窗裡登入，安裝遊戲並點選 Play。Uncork 從不索要你的 Steam 密碼或 Steam Guard 驗證碼。Uncork 也能安裝 Epic Games Store 用戶端：我們測試了用戶端安裝、帳號登入和遊戲安裝，沒有測試從 Epic 啟動遊戲。

我們親自實測過 14 款遊戲，只在一台 Mac 上；其他遊戲請查網站上的[相容性目錄](https://uncorkmac.com/zh/games.html)。帶核心層級反作弊的遊戲（如 Valorant、Fortnite、Apex Legends、PUBG）無法執行，Uncork 不會繞過保護機制。

Uncork 已使用 Developer ID 簽名，並已通過 Apple 公證。應用程式的原始碼沒有公開。應用程式沒有廣告，也沒有第三方統計。uncorkmac.app 上的「Uncork Mac」是另一位作者的獨立專案，與我們無關。

官網與下載（網站提供簡體中文版）：https://uncorkmac.com/zh/ 。本儲存庫的每個版本（Releases）也附有該版本的磁碟映像及其 SHA-256。聯絡我們：hello@uncork.win
