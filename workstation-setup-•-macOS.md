## For Apple’s 2020 Silicon M1 ARM processor

### First install _Rosetta 2_

> _Installing Rosetta 2 is required for backward compatibility of Intel generation softwares on new Apple Silicon_ M1 _processor._

* To install Rosetta 2 copy/paste the following command within the **Terminal** : `softwareupdate --install-rosetta`

### Then install _Homebrew_

* https://brew.sh/

> Step by step tutorial on « [_How to install Homebrew (and Python) on M1 Macs_](https://dev.to/kodebae/how-to-install-homebrew-and-other-packages-on-m1-macbook-4585) »

----

## 💡 OS tips & tricks

Alternative key combinations on « _**Canadian French - CSA**_ » language keyboard.

| Opening bracket | Characters | Closing bracket |
| ---: | :---: | :--- |
| `[⌥ Alt]+[7]` | `{` `}` | `[⌥ Alt]+[8]` |
| `[⌥ Alt]+[9]` | `[` `]` | `[⌥ Alt]+[0]` |
| `[⌥ Alt]+[,]` | `<` `>` | `[⌥ Alt]+[.]` |
| `[⌥ Alt]+[z]` | `«` `»` | `[⌥ Alt]+[x]` |
| `[⌥ Alt]+[p]` | `“` | _english quotes_|
| `[⌥ Alt]+[ç]` | `~` | _tilde_|
| `[⌥ Alt]+[;]` | `°` | _degree_|
| `[⌥ Alt]+[^]` | ` | _code symbol_|

> _For more characters visit the «_ [HTML characters cheatcheat](https://github.com/martindubenet/wed-dev/wiki/HTML-vs-HEX-characters-cheatsheet-%E2%80%93-En-Fr-lexicon) _»_

1. **Toggle view**
   * `[F11]` : Toggle from the actual view to **Desktop** and back.
   * `[⌘]+[Tab]` : Navigate through open apps.
   * `[⌘]+[h]` : Hide the active window.
   * `[⌘]+[⌥ Alt]+[h]` : Hide **ALL** windows.
1. **Finder**
   * `[⌘]+[Shift]+[.]` : Toggle system’s _HIDDEN FILES_ visibility.
   * `[⌘]+[Shift]+[g]` : Opens the « _GO TO FOLDER_ » window.
1. **Notifications**
   * Click on the date and time to toggle the _Notifications_ window.
   * Scroll down the _Notifications_ window and click on `Edit Widgets` to customize the view to your needs.
1. **Mail**
   * [Annotate email attachments](https://support.apple.com/en-ca/guide/mail/mlhl98889a61/mac).
1. **Screenshot on Mac**
   1. `[Shift]+[⌘]+[3]` : Captures the entire screen.
   1. `[Shift]+[⌘]+[4]` : Captures a portion of the screen.
   1. `[Shift]+[⌘]+[4]+[Space bar]` : Captures the active window (or menu).
   1. `[Shift]+[⌘]+[5]` : [Take pictures or screencast using the _Screenshot_ app](https://support.apple.com/en-ca/guide/mac-help/mh26782/mac).
   1. `[Shift]+[⌘]+[6]` : Captures the MacBook Pro _Touch Bar_.

> _By default the screenshuts are saved within_ `~/Documents/Screenshots/` _as_ `Screen Shot YYYY-MM-DD at HH.MM.SEC.png`. _[How to change where screenshots are saved on macOS](https://www.macrumors.com/how-to/change-screenshots-folder/)_

<p>&nbsp;</p>

## ⚙️ Apps preferences

### Finder

1. To display the path of the _CURRENT FOLDER LOCATION_ within the Finder’s header, copy/paste the following command line in **Terminal**:<br>`defaults write com.apple.finder _FXShowPosixPathInTitle -bool YES && killall Finder`
1. Finder Preferences ➥ Sidebar ➥ Show these in sidebar:
   * `Favorites ➥ ✅ Applications`
   * `Favorites ➥ ✅ Downloads`
   * `Favorites ➥ ✅ _Username_`
   * `Locations ➥ ✅ Hard disks`
   * `Locations ➥ ✅ External disks`
1. Finder Preferences ➥ Advanced:
   * `✅ Show all filename extensions`

### System preferences

* System Preferences ➥ Sharing ➥ **Computer name**.
* System Preferences ➥ Users & Groups ➥ _Click the lock (at the bottom) to make changes_ ➥ Enable **Guest User**.
* System Preferences ➥ Language & Region ➥ Preferred languages ➥ (1st) **English (Canada) _Primary_** then (2nd) **French (Canada)**.
* System Preferences ➥ Keyboard ➥ Input Sources ➥ _Browse using language and set the appropriate keyboard layout_.
* System Preferences ➥ Mouse ➥ **_Uncheck_** `⬜ Scroll direction: Natural`.
* System Preferences ➥ Internet Accounts ➥ _iCloud and Gmail accounts_.

### Safari preferences

1. Make the entire URL visible within the _Address Bar_ :<br>&nbsp;&nbsp;**Safari  Preferences ➥ Advanced ➥ _Smart Search Field :_** `✅ Show full website address`.
1. Show access tools for developing websites :<br>&nbsp;&nbsp;**Safari  Preferences ➥ Advanced ➥** `✅ Show Develop menu in menu bar`.

### Terminal preferences

1. General ➥ New window profile : `Homebrew`
1. General ➥ Shells open with : Command (complete path) : `/bin/bash`
1. General ➥ `✅  Use ⌘-1 through ⌘-9 to switch tabs`

#### Terminal shell : Zsh VS Bash

> _Since macOS Catalina, Apple is now using_ **Zsh** _as the default shell. Zsh is only the default shell on newly created user accounts, so any existing accounts you have on an upgraded  Mac will still use_ **Bash** _by default unless you change it. Each user account has its own default shell preference._

Toggle Terminal shell from Terminal :
* to Bash : `chsh -s /bin/bash`
* to Zsh : `chsh -s /bin/zsh`

 [Code Zsh Terminal](https://github.com/martindubenet/wed-dev/wiki/code-%E2%80%A2-Zsh-Terminal) | [Upgrading Bash on macOS](https://itnext.io/upgrading-bash-on-macos-7138bd1066ba)



<p>&nbsp;</p>

## ⏳ Productivity apps

### Required apps for web developers

Install these by other

1. [Xcode](https://apps.apple.com/ca/app/xcode/id497799835?mt=12)
   * To [upgrade/install your XCode command-line tools](https://andreaolivato.medium.com/how-to-solve-the-invalid-active-developer-path-brew-error-after-updating-to-mac-os-catalina-10-15-e351e743dd23) copy/paste this command line in Terminal :<br>`xcode-select --install`
1. [Homebrew](https://brew.sh/) : Package Manager for macOS (or Linux)<br>**!!! IMPORTANT !!!** For new *M1 Mac* [use the following instructions to install Homebrew using a custom **Terminal Rosetta**](https://5balloons.info/correct-way-to-install-and-use-homebrew-on-m1-macs/).
1. [MAMP _free version_](https://www.mamp.info/en/mac/) : Easy to set web solution for localhosted projects development. Ideal for Wordpress.

### Recommended apps

1. [Alfred](https://www.alfredapp.com/)
1. [Magnet](https://magnet.crowdcafe.com/)
1. [Paste Plain Text](https://apps.apple.com/ca/app/paste-plain-text/id1407015686?mt=12) : Pasting clipboard copied text as plain text
1. [PDFpen](https://pdfpen.com/pdfpen/) **$** : _(available within [SetApp](https://setapp.com/) package)_.
1. [Sensei](https://sensei.app/) **$** : All in one Mac system overview that comes with the included [Trim Enabler](https://cindori.org/trimenabler/) app that allow SSD disc maintenance.
1. [Paste Plain Text](https://apps.apple.com/us/app/paste-plain-text/id1407015686?mt=12) : Clear formatting from text as you copy it in the clipboard.

### Worth mentionning apps

* [ApoloOne](https://apps.apple.com/us/app/apolloone-photo-video-viewer/id1044484672?mt=12) photoviewer.
* [Gemini](https://macpaw.com/gemini) : Find and manage file duplicatas on your station.
* [iStat Menus](https://bjango.com/mac/istatmenus/) **$** : Minimalistic Mac system overview. (_See **Sensei** above for a more advance app_)
* [SetApp](https://setapp.com/) **$**.
* [Spark](https://sparkmailapp.com/) **$** : Mail reader that includes TEAM CHATS associated with a "by email" silos.
* [Tot](https://tot.rocks/) : Cloud note taking micro-app accross all Apple devices and support Markdown`.md` format. **$** on iOS.