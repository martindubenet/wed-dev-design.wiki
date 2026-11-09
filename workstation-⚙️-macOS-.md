## 💡 Mac tips & tricks


### [Mac keyboard shortcuts](https://support.apple.com/en-us/HT201236)

#### Clear copied text
* After copying an element click on theis 4 keys combination <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>⌘Command</kbd>+<kbd>V</kbd> to clear the styling format from what is in your clipboard BEFORE pasting it as **plain text**. If you find this too much, scroll down to see how to create your own « _App Shortcut_ » for the command `Paste and Match Style` ([_Option-Shift-Command-V_](https://support.apple.com/en-us/HT201236)).
#### Safari
* <kbd>⌘Command</kbd>+<kbd>L</kbd> : Set focus in address bar.
#### Search
1. <kbd>⌘Command</kbd>+<kbd>Spacebar</kbd> : Opens **Spot light** (_floating window_) to search on macOS.
1. <kbd>⌥Option</kbd>+<kbd>⌘Command</kbd>+<kbd>Spacebar</kbd> : Opens the Search field within **Finder** window.
#### Color picker
* <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>C</kbd> : Copy color values as text. _More about the (macOS native) utility app **Digital Color Meter** is available on Apple's support page [_Digital Color Meter User Guide_](https://support.apple.com/en-ca/guide/digital-color-meter/welcome/mac)_.
#### Text inputs
1. _Toggle keyboard’s [input sources languages](#keyboard-languages-in-menu-bar) using one of those two options:<br>(request to [enable shortcut](#peripherals) in Keyboard settings)_
      * <kbd>fn⬆</kbd> (_when NOT within a text editor_),
      * If within a text editor ⮕ <kbd>⌃Ctrl</kbd>+<kbd>⌥Option</kbd>+<kbd>Spacebar</kbd>
1. Emoticons 🎭👉 <kbd>⌃Ctrl</kbd>+<kbd>⌘Command</kbd>+<kbd>Spacebar</kbd>
#### Toggle view
1. <kbd>fn⬆</kbd>+<kbd>F11</kbd> : Toggle from the actual view to **Desktop** and back.
1. <kbd>⌘Command</kbd>+<kbd>↦Tab</kbd> : Navigate through open apps.
1. <kbd>⌘Command</kbd>+<kbd>h</kbd> : Hide the active window.
#### Finder
1. _**Focus on an image**_ + <kbd>Spacebar</kbd> : Opens preview while you keep the key down.
1. <kbd>⌥Option</kbd>+<kbd>⌘Command</kbd>+<kbd>Spacebar</kbd> : Focus on the Search field within **Finder** window.
1. <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>.</kbd> : Toggle system’s _HIDDEN FILES_ visibility.
1. <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>g</kbd> : Opens the « _GO TO FOLDER_ » window.
1. <kbd>⌘Command</kbd>+<kbd>J</kbd> : Show View Options
   * <kbd>Check</kbd>`✅ Calculate all sizes` : Displays _FOLDER SIZE_ in Finder’s **Sizes** columns
   * <kbd>Check</kbd>`✅ Show Library folder` : Turns _Library_ visible in the list.
#### Notifications
1. Click on the date and time to toggle the _Notifications_ window.
1. Scroll down the _Notifications_ window and click on Edit Widgets to customize the view to your needs.
#### Mail
* [Annotate email attachments](https://support.apple.com/en-ca/guide/mail/mlhl98889a61/mac).
#### Screenshot on Mac
1. <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>3</kbd> : Captures the entire screen.
1. <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>4</kbd> : Captures a portion of the screen.
1. <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>4</kbd>+<kbd>Spacebar</kbd> : Captures the active window (or menu).
1. <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>5</kbd> : [Take pictures or screencast using the _Screenshot_ app](https://support.apple.com/en-ca/guide/mac-help/mh26782/mac).
1. <kbd>↑SHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>6</kbd> : Captures the MacBook Pro _Touch Bar_.

### Displays

#### iPad as an additional display

You can use iPad as an aditional touch screen display for you macOS workstation. Up to iPadOS 26 and macOS 26 this was possible via the ~~Sidecar~~ option (Settings/Display/Sidecar) but this option is now obsolete, replaced by a different method:

1. Connect both your macOS computer and your iPad via a compatible USB cable.
1. Go to <kbd>System Settings</kbd> ➥ <kbd>Displays</kbd>.
1. Click on the _**Plus**_ button <kbd>+ ▼</kbd> in the bottom-Right corner of the modal.
1. Select your iPad.
1. Your iPad should now appear on top of the modal as one of the displays.
1. Click the <kbd>Arrange</kbd> button next to the _**Plus**_ button you clicked previously.

* Read more: [_Use your iPad as a second display for your Mac_](https://support.apple.com/en-om/guide/mac-help/mchlf3c6f7ae/mac) on Mac User Guide.

#### Screenshots and Screenrecordings

> _Try [Shottr](https://shottr.cc/) free app with incorporated features like ruler, pixelate area, remote saves, etc._

By default the screenshots are saved within `~/Documents/Screenshots/` _as_ `Screenshot YYYY-MM-DD at HH.MM.SEC.png`.

> If you want to reformat the screenshot file names you have the option of :
> 1. Edit only the prefix « `Screenshot` » without changing the formating of the date and time string « `YYYY-MM-DD at HH.MM.SEC` » that comes after by this command line in Terminal: `defaults write com.apple.screencapture name "" && killall SystemUIServer`.
> 1. Setup a custom local automated script `screenshot-rename`. See [instructions by Claude.ai here](#)
> 1. MacRumors post [_How to change where screenshots are saved on macOS_](https://www.macrumors.com/how-to/change-screenshots-folder/)

Native screen recordings (or _**screencasts**_) are saved within the (hidden by default) «_User's Library_» under `~/Library/ScreenRecordings/`. **Keep an eye on this folder size** because it gets huge very fast.

##### iMovie default projects repository
* `~/Movies/iMovie Library.imovielibrary/*`


### Fix the « _dot__ » file polution generated by osx duplicated gost files.

> `find . -type f -name '._*' -delete`
>
> _apple.stackexchange.com: [dot_clean](https://apple.stackexchange.com/questions/14980/why-are-dot-underscore-files-created-and-how-can-i-avoid-them#answer-163498)_


### Key boards

> _These hidden characters are SO useful to get when you’re stuck with a keyboard layout that those not match the active language you are typing in._

#### Mac « _**Canadian English**_ » input keyboard layout

| Combination | Character | Description
|:---|:---:|:---
| <kbd>⌥Option</kbd>+<kbd>7</kbd> | `¶` | Paragraph character
| <kbd>⌥Option</kbd>+<kbd>8</kbd> | `•` | Bullet character (unordered list icon)
| <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>8</kbd> | `˚` | Degree character
| <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>=</kbd> | `≠` | NOT equal
| <kbd>⌥Option</kbd>+<kbd>Q</kbd> | `œ` | French character
| <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>Q</kbd> | `Œ` | Uppercase french character
| <kbd>⌥Option</kbd>+<kbd>E</kbd> | `´` | French acute accent symbol.<br>Do not confuse with “right single quotation mark” (`’`)<br>(fr: _Symbole d’accent aigu_)
| <kbd>⌥Option</kbd>+<kbd>I</kbd> | `ˆ` | French circumflex accent
| <kbd>⌥Option</kbd>+<kbd>[</kbd> | `“` | Left curly opening double quotes
| <kbd>⌥Option</kbd>+<kbd>]</kbd> | `‘` | Left curly opening single quote
| <kbd>⌥Option</kbd>+<kbd>&#92;</kbd> | `«` | Opening french citation quotation mark<br>(fr: _Guillemet d’ouverture de citation_)
| <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>&#92;</kbd> | `»` | Closing french citation quotation mark<br>(fr: _Guillemet de fermeture de citation_)
| <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>K</kbd> | `` | Mac OS icon
| <kbd>⌥Option</kbd>+<kbd>G</kbd> | `©` | Compyrights character
| <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>G</kbd> | `˝` | Right double quotes
| <kbd>⌥Option</kbd>+<kbd>;</kbd> | `…` | Hellips
| <kbd>⌥Option</kbd>+<kbd>&#47;</kbd> | `÷` | Division
| <kbd>⌥Option</kbd>+<kbd>C</kbd> | `ç` | French character
| <kbd>↑SHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>C</kbd> | `Ç` | Uppercase french character



#### Mac « _**Canadian French - CSA**_ » input keyboard layout

| Opening bracket | Characters | Closing bracket
|:---|:---:|:---
| <kbd>⌥Option</kbd>+<kbd>7</kbd> | `{` `}` | <kbd>⌥Option</kbd>+<kbd>8</kbd>
| <kbd>⌥Option</kbd>+<kbd>9</kbd> | `[` `]` | <kbd>⌥Option</kbd>+<kbd>0</kbd>
| <kbd>⌥Option</kbd>+<kbd>,</kbd> | `<` `>` | <kbd>⌥Option</kbd>+<kbd>.</kbd>
| <kbd>⌥Option</kbd>+<kbd>Z</kbd> | `«` `»` | <kbd>⌥Option</kbd>+<kbd>X</kbd>

| Combination | Character | Description
|:---|:---:|:---
| <kbd>⌥Option</kbd>+<kbd>2</kbd> | `@` | Commercial AT sign<br>(fr: _Arobase_)
| <kbd>⌥Option</kbd>+<kbd>P</kbd> | `“` | Left curly opening double quotes
| <kbd>⌥Option</kbd>+<kbd>Ç</kbd> | `~` | Tilde
| <kbd>⌥Option</kbd>+<kbd>;</kbd> | `°` | Degree
| <kbd>⌥Option</kbd>+<kbd>^</kbd> | ` | Escaping code, back tilde


> _For more characters visit the «_ [HTML characters cheatcheat](https://github.com/martindubenet/wed-dev/wiki/HTML-vs-HEX-characters-cheatsheet-%E2%80%93-En-Fr-lexicon) _»_


### Automator app

> The _Automator User Guide_ is available on Apple support : https://support.apple.com/en-ca/guide/automator/welcome/mac

#### Create custom actions for shortcuts

1. Create a new _Quick Action_:
   1. Open _**Automator**_,
   1. Click «_**New Document**_», choose «⚙️ _**Quick Action**_».
   1. In the top-right section select those options:
      * _Workflow receives current:_ `✅ no input`,
      * _In:_ `✅ any application`.
   1. In the top-left section « _Actions_ », search for `Launch Application`.
   1. Grab this action and **Drag+Drop** it within the grey « _Workflow_ » section on the right-center.
   1. From the main menu do <kbd>File</kbd>➥<kbd>Save</kbd> and name it « _Open …_ ».
1. Set the Shortcut:
   1. From the « ⚙️ _System Settings_ » window, go to <kbd>Keyboard</kbd>➥<kbd>Keyboard Navigation</kbd> and make sure the switch is set to `enable`.
   1. From there click on the button <kbd>[Keyboard Shortcuts…]</kbd> » to open the modal window.
   1. From the left navigation list, click on «_**Services**_»
   1. From the right section, find the directory 📁 <kbd>[>] General</kbd> and toggle it open,
   1. You should see your created _Quick Action_ listed there: <kbd>📁 General ➥ « Open … »</kbd>
   1. Select the line of your action and click on the right, within the grey area <kbd>none</kbd>,
   1. On your keyboard, type your shortcut keys as you would do it. It should then be visible within that same grey area.
   1. Type the button «_**Done**_».


### Access write issue in Terminal

When you don't have _Read &amp; Write_ privileges on a file you may get `Permission Denied` message in the Terminal. Then simply run the “[chmod 777](https://electrictoolbox.com/chmod-777-tutorial/)” command line to allow access to the file.
```bash
chmod 777 example.txt
```

### Batch renaming files or folders from _Finder_

1. Select one or multiple files or folders,
1. <kbd>⌃Ctrl</kbd>+<kbd>🖱Click</kbd>,
1. Select « _**Rename**_ » from the contextual menu.

> See [_renaming options and examples_](https://tidbits.com/2018/06/28/macos-hidden-treasures-batch-rename-items-in-the-finder/).

### Internet speed test from Terminal

This Terminal command will run the download speed test first and then check your upload speeds.
```bash
networkQuality -s
```

### Keyboard languages toggle in _Menu bar_

![Keyboard text input menu in macOS menu bar](https://i.ibb.co/xdwVCyX/mac-OS26-settings-Keyboard-text-input-menu-in-mac-OS-menu-bar-700x204.png)

System Settings ➥ **Keyboard** ➥ Text input ➥ Input sources ➥ <kbd>Edit</kbd> to access the « **_All Input Sources_** » modal window,

1. Click **[+]** button located in the Bottom-Left and add your desired languages and select the input source type for each:
   * « **Canadian English** » = [_Apple Magic Keyboard en-US (with touch id)_](https://www.apple.com/ca/shop/product/MK2C3LL/A/magic-keyboard-with-touch-id-and-numeric-keypad-for-mac-models-with-apple-silicon-us-english)
   * « **Canadian French - CSA** » = [_Apple Magic Keyboard fr-CA_](https://www.apple.com/ca/shop/product/MQ052C/A/magic-keyboard-with-numeric-keypad-french-canadian)
   * « **Canadian French — PC** » = [_Logitech K800 (French Canadian Layout)_](https://www.google.com/search?q=Logitech+wireless+illuminated+K800+french+canadian+keyboard+layout&newwindow=1&client=safari&rls=en)
1. In the main area of the modal window, toggle the following options:
   * <kbd>Switch</kbd>`✅ Show input menu in menu bar`,
   * <kbd>Switch</kbd>`✅ Use smart quotes and dashes`,
      * For double quotes: <kbd>« abc »</kbd>
      * For single quotes: <kbd>'abc'</kbd>

#### Toggle between (text) input sources
* <kbd>⌃Ctrl</kbd>+<kbd>Space</kbd> : Select the previous text source,
* <kbd>⌃Ctrl</kbd>+<kbd>⌘Command</kbd>+<kbd>Space</kbd> : Select the next in input menu.

### Open With
Add your own custom _Quick Action_ to the Finder contextual menu via the **Automator** app to open a folder **within VS Code's Explorer window**.

> <mark>Important:</mark> Make sure that you have setup the `code` command line (to enable VS Code command from Terminal) BEFORE starting these steps.

1. In **Terminal**, enter this line to validate where your VS Code is installed: `which code`.
1. Launch Automator,
1. Create a new Quick Action,
1. Choose the __****Quick Action****__ type of document,
1. From the LEFT section,
   1. From the list click « __****Run Shell Script****__ » (Library ➥ Utilities ➥ Run Shell Script)
   1. For the option « __Pass input__ » select `as argument`,
   1. Copy/Paste this script `/usr/local/bin/code "$*"` (__This contains the path you got from step 1__)
1. From the TOP section,
   1. For the field « __Workflow receives current__ » select `files or folders`,
   1. For the field « __in__ » select `Finder.app`,
   1. Choose an icon and it's color.
1. If you don't see a SAVE button click <kbd>⌘Command</kbd>+<kbd>S</kbd>,
1. Save as `Open in VS Code`
   > The name you gives here is what will be displayed in the contextual menu.

> The above instructions are a mix from this <mark>outdated</mark> tutorial about how to [_open anything in **VS Code** using a MacOS **Quick Action** via the **Automator** app_](https://jimbobbennett.dev/blogs/open-anything-in-vs-code-using-a-macos-quick-action/) and Claude.ai discussion to fix my VS Code preference with these two lines for `settings.json`:
> ```
>    // "window.newWindowProfile": "Default",
>    "window.openFoldersInNewWindow": "on"
> ```


### Volumes

In the Mac/Linux operating systems we refer to _**Volumes**_ instead of _**Drives**_ as we do on Windows PC.

| Terms | Windows | macOS / Linux |
| :--: | :--- | :--- |
| Hard disk | Drive | Volume |
| Default disk | `C:\` | `/Volumes/Macintosh HD` |

> _How to move files or folders using the_ [Linux `mv` command](https://www.computerhope.com/unix/umv.htm).

#### Symlinks

A « **symbolic link** », aka soft link or symlink, is a special kind of file that points to another file. A shell alias allows a string to be substituted for a word when it is used as the first word of a simple command.

This is useful for storing your apps files on your remote SSD drive without changing the default setup of those (_Hello Adobe!_) apps.

```zsh
ln -s /Original Folder /Destination Folder
```
Example
```zsh
ln -s /Volumes/YourRemoteDriveName/Projects ~/Projects
```


&nbsp;

&nbsp;

# ⚙️ Setup your Mac

In macOS the naming convention cascade:

* Finder : « `{{💻Computer name}} / Macintosh HD / Users / {{🏠Username}}` »,
* Terminal : « `{{⎆Local network name}} … {{🏠Username}}$` » _as prefix to every new line_.

> _Better choose a short database safe name ([PascalCase or chamelCase](https://www.youtube.com/watch?v=MtQoWQForqE&t=38s)) for your `{{⎆Local network name}}` since it will be used for Terminal lines prefix and probably some log reports._

&nbsp;

## External Hard Drive Formats

New Apple Silicon generation of Macs supports « `exFAT` » format but, IF your external hard drives is for Macs only and never connects to Windows, it is a best practice to format your driver in « **`AFPS`** » format.

**_AFPS_** format solves the `._*` file polution problem for good. As a bonus, APFS handles symbolic links, Unix permissions (the executable bit, which Git tracks), and journaling, reducing the risk of corruption if the disk is disconnected without being ejected while _exFAT_ has none of this.

&nbsp;

## ⚙️ Preferences

### Peripherals

> _In Mac wording, keyboard key's language layout refers to keyboard [**input sources**](#keyboard-languages-in-menu-bar)._

* System Settings ➥ **Keyboard** ➥ Keyboard navigation <kbd>Switch ✅</kbd>
* System Settings ➥ **Keyboard** ➥ Keyboard navigation ➥ [Keyboard Shortcuts…]
   1. Scroll down to select <kbd>App Shortcuts</kbd> from the list,
   1. Click the [+] button. This will open a new modal,
   1. Fill the input field « _**Menu title**_ » with this **EXACT** syntaxe : `Paste and Match Style`
   1. Focus in the field « _**Keyboard shortcut**_ » and type your desired chain of characters. On my fr-CA keyboard I choosed <kbd>⌘Command</kbd>+<kbd>Ù</kbd>,
   1. Click [Done] to close this modal,
   1. Toggle open the tree-view [▼] « All Applications » to see validate that it contains your new shortcut.

* System Settings ➥ **Keyboard** ➥ Shortcuts : At the bottom, <kbd>Check</kbd>`✅ Use keyboard navigation to move focus between controls`
* System Settings ➥ **Keyboard** ➥ Shortcuts ➥ Input Sources  : 
   * <kbd>Switch</kbd>`✅ Select the previous input source`,
   * <kbd>Check</kbd>`✅ Select next source in Input menu`,
* System Settings ➥ **Mouse** : <kbd>Check</kbd>`✅ Scroll direction: Natural`.
* System Settings ➥ **Trackpad** ➥ Scroll & Zoom : <kbd>Uncheck</kbd>`⬜ Scroll direction: Natural`.

### System Settings

* System Settings ➥ General ➥ **About** ➥ Computer name : `{{💻Computer name}}` (_used in Finder’s sidebar_).
* System Settings ➥ General ➥ **Date & Time** ➥ `24-hour time ✅`.
* System Settings ➥ General ➥ **Sharing** ➥ Local hostname ➥ Click **<kbd>[Edit]</kbd>** : `{{⎆Local hostname}}`.
* System Settings ➥ General ➥ **Language & Region** ➥ Preferred languages : (1st) **English (Canada) _Primary_** then (2nd) **French (Canada) CSA**.
* System Settings ➥ **Users & Groups** ➥ <kbd>Unlock</kbd>`👆🔓` ➥ Guest User : <kbd>Check</kbd>`✅ Allow guests to log in to this computer`.
* System Settings ➥ **Internet Accounts** ➥ _Set your iCloud, Apple Game Center, Microsoft Exchange and/or Gmail accounts_.


### Finder preferences

1. To display the path of the _CURRENT FOLDER LOCATION_ within the Finder’s header, copy/paste the following command line in **Terminal**:<br>`defaults write com.apple.finder _FXShowPosixPathInTitle -bool YES && killall Finder`
1. Finder Preferences ➥ Sidebar ➥ Show these in sidebar:
   * Favorites ➥ <kbd>Check</kbd>`✅ Applications`
   * Favorites ➥ <kbd>Check</kbd>`✅ Downloads`
   * Favorites ➥ <kbd>Check</kbd>`✅ {{🏠Username}}`
   * Locations ➥ <kbd>Check</kbd>`✅ {{💻Computer name}}`
   * Locations ➥ <kbd>Check</kbd>`✅ Hard disks`
   * Locations ➥ <kbd>Check</kbd>`✅ External disks`
1. Finder Preferences ➥ Advanced:
   * <kbd>Check</kbd>`✅ Show all filename extensions`
1. Finder ➥ View ➥ Show View Options (<kbd>⌘Command</kbd>+<kbd>J</kbd>)
   * In the _Info_ window, <kbd>Check</kbd>`✅ Calculate all sizes` : _This will display the folder’s cumulative contents weight to display in the Finder’s **Sizes** columns._

#### Set Apple media libraries on an external Hard Drive

You're gonna regroup all the three Apple medias, (_iMovie_) **Movies**, **Music** and **Pictures** libraries location on your remote USB 4 Thunderbolt compliant USB-C driver to keep precious space on your Mac's native HD exclusively for your application's files.

1. First create a dedicated « _**Apple Media Libraries files**_ » at the root of your remote driver where all your media libraries will be located,
1. From _Finder Settings_'s _Sidebar_ tab, make sure that all 3 medias are checked to be visible in Sidebar,
1. Drag and Drop each of the following repository file from their original location to their new common folder.

##### Video tutorials

* [_How To Move Your **iMovie Library** to an External Drive_](https://www.youtube.com/watch?v=LQXNCa3wnq4)
* [_How To Move Your **Music Library** to an External Drive on a Mac_](https://www.youtube.com/watch?v=UtU8u-ZYVB4)
* [_How to move **Photos (and Videos) Library** to External Hard Drive on Mac_](https://www.youtube.com/watch?v=-IwYhtEfByU)

### Photo library ➥ Preferences

1. [Move your Photos library to save space on your Mac](https://support.apple.com/en-ca/HT201517)
1. [Designate a System Photo Library in Photos](https://support.apple.com/en-ca/HT204414)

### Safari ➥ Preferences

> _Toggle the « (hover) Status Bar » : Safari App ➥ View ➥ Show/Hide **Status Bar**_ <kbd>⌘Command</kbd>+<kbd>/</kbd>

1. Make the entire URL visible within the _Address Bar_ :<br>&nbsp;&nbsp;Safari  Preferences ➥ Advanced ➥ **Smart Search Field :** <kbd>Check</kbd>`✅ Show full website address`.
1. Show access tools for developing websites :<br>&nbsp;&nbsp;Safari  Preferences ➥ **Advanced :** <kbd>Check</kbd>`✅ Show Develop menu in menu bar`.

### Terminal ➥ Preferences

1. General ➥ New window profile : `Homebrew`.
1. General ➥ Shells open with : Command (complete path) : `/bin/zsh` (_IF you want Bash replace by_ `/bin/bash`).
1. General ➥ <kbd>Check</kbd>`✅  Use ⌘-1 through ⌘-9 to switch tabs`.

#### Terminal shell : Zsh VS Bash

> _Since macOS Catalina, Apple is now using_ **Zsh** _as the default shell. Zsh is only the default shell on newly created user accounts, so any existing accounts you have on an upgraded  Mac will still use_ **Bash** _by default unless you change it. Each user account has its own default shell preference._

Know what shell is active :
```bash
echo $SHELL
```
Toggle Terminal shell from Terminal :
```bash
# Switch to Bash
chsh -s /bin/bash

# Switch to Zsh
chsh -s /bin/zsh
```

[Code Zsh Terminal](https://github.com/martindubenet/wed-dev/wiki/code-%E2%80%A2-Zsh-Terminal) | [Upgrading Bash on macOS](https://itnext.io/upgrading-bash-on-macos-7138bd1066ba)

#### Add custom aliases in Terminal

See this documentation on [how to customize your Zsh Terminal](https://github.com/martindubenet/wed-dev-design/wiki/setup-%E2%80%A2-Zsh-Terminal#customize-your-terminal)

#### Set gitignore for hidden macOS files

Add this block of code to the `/.gitignore` file of any projects that you work on using a macOS computer. Otherwize you will polute the source code with those annoying files generated by Mac Operating Systems to store thumbnails images for the **Finder**.
```
# macOS
._*
.DS_Store
```




### Audio set-up for multiple external microphones

> Using the utility app « **Audio MIDI Setup** » allows us to [connect multiple audio input source at once](https://medium.com/@brandonaaskov/using-multiple-usb-mics-on-a-mac-27f7847a0560) by creating a custom _**Aggregated Device**_ that we then use in the app where needed.<br>
> ![Create Aggregate Device](https://i.imgur.com/1pt8JVP.png)




&nbsp;

## ⚙️ Setup Macs running on Apple Silicon ARM64 processor for development

> _Except for _Rosetta 2_ most of these instructions are for a developer's workstation._



### #1 [**Rosetta 2**](https://support.apple.com/en-ca/HT211861)

To install Rosetta 2 copy/paste the following command within the **Terminal**:

```zsh
softwareupdate --install-rosetta
```


### #2 [**Homebrew**](https://brew.sh)

> _**About brew**_
>
> _Homebrew is a package manager for macOS. It is one of the first tools you'll need to set up a local development environment for programming on a Mac. Use it to install (and remove) software programs for the terminal, or command line. It is like an app store for programming tools (but everything is free)._ Learn more : « [_**Install Homebrew**_](https://mac.install.guide/homebrew/index.html) » by [Daniel Kehoe](https://twitter.com/yaxdotcom).
>
> _For macOS on Apple Silicon ARM64 [the `$PATH` has been changed to /opt/homebrew/](https://docs.brew.sh/FAQ#why-should-i-install-homebrew-in-the-default-location) and since December 1st 2021 the [~~`brew cask`~~ now: `brew`](https://github.com/ansible-collections/community.general/issues/1524#:~:text=brew%20cask%20commands%20were%20deprecated,also%20provides%20the%20appropriate%20replacement.)._

#### Is Homebrew already installed?

1. Check the following folders
   1. `ls /usr/local`
   1. `ls /opt/homebrew`
1. If the following folders exists and contains stuff,
   1. If this is your case that means Homebrew is installed. Just run «`brew update`» to get the latest version.
1. If the folders do NOT exists,
   1. Check your Xcode app local : `xcode-select -p`. IF the path contains «_white spaces_» **update to the latest version** or simply [delete it](https://macpaw.com/how-to/uninstall-xcode-on-macos). Because _white spaces_ will make the Homebrew installation problematic.
   1. Go to next step « _Install Homebrew_ ».

#### [Install Homebrew](https://www.moncefbelyamani.com/how-to-install-xcode-homebrew-git-rvm-ruby-on-mac/#step-1-install-homebrew-and-the-command-line-tools)

> _If your own an **Silicon ARM64 equipped workstations** you should consider [properly **uninstallling Xcode** from your computer](https://macpaw.com/how-to/uninstall-xcode-on-macos) BEFORE installing Homebrew. It seems to be the source of installation problems EVEN if the path of it’s location does not contains «white spaces»._
> 
> _Anyway the Homebrew installer includes the installation of missing «`Xcode Command Line Tool` (CMT)» in it’s script._

Run the following command line (_as proposed on the official website:_ https://brew.sh)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

##### For Silicon ARM64 equipped workstations :
Those 3 hidden files located under «`/Users/{{username}}/`» containing specific path are required since Homebrew version 3 (December 2021).

|Hidden file|Command line to create it  | Should contain this
|:---|:---|:---
| **.bash_profile** | `echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.bash_profile` | <kbd>eval "$(/opt/homebrew/bin/brew shellenv)"</kbd>
| **.zprofile** | `echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile` | <kbd>eval "$(/opt/homebrew/bin/brew shellenv)"</kbd>
| **.zshrc** | `echo 'export PATH="/opt/homebrew/bin:$PATH"' >> ~/.zshrc` | <kbd>export PATH="/opt/homebrew/bin:$PATH"</kbd>


At the end these brew lines should now print something.

1. `brew doctor`should print:
    > `Your system is ready to brew`
1. `brew list` should print the apps you installed via Homebrew,
1. `brew help` should print many paragraphs of info.



### #3 Xcode

You can either install the full **Xcode IDE** available on [developer.apple.com/xcode](https://developer.apple.com/xcode/) or, if you want to save space on your drive, install only the **Xcode CLT**.

#### Install Xcode _Command Line Tool_ (CLT) via this command line in your Terminal
> ```zsh
> xcode-select --install
> ```

#### Update to latest Xcode IDE version
To [update to lastest version of **Xcode Command Line Tools**](https://stackoverflow.com/questions/34617452/how-to-update-xcode-from-command-line#answer-34617930) the easiest way is by first removing the old version of the tools then runing the install command line.

1. Remove the existing `CommandLineTools`
   > ```zsh
   > sudo rm -rf /Library/Developer/CommandLineTools
   > ```
1. Go to <kbd>System Settings</kbd> ➥ <kbd>Software Update</kbd>. Under the <kbd>Updates Available</kbd> section you should see« _Command Line Tools for Xcode_ »
   > Click the button « **Update Now** ».
1. Return to the Terminal and type this command
   > ```zsh
   > xcode-select -p
   > ```
1. After receiving this message « `/Applications/Xcode.app/Contents/Developer` » [[+]](https://developer.apple.com/forums/thread/677124#736198022) type this command
   > ```zsh
   > sudo xcode-select --switch /Library/Developer/CommandLineTools
   > ```

If unsuccessful, get the `.dmg` file from the download link below.
   > [developer.apple.com/download : _Command Line Tools for Xcode_](https://developer.apple.com/download/all/?q=Command%20Line%20Tools%20for%20Xcode)


### #4 Use _Homebrew_ to install these globally

1. **Java** : 
   * _For the latest version:_
      ```
      brew install java
      ```
   * _For specific version the command «`brew install java11`» will install `openjdk@11`._
   * _If you want you can [manage multiple versions by switching Java JDK via alias](https://notiz.dev/blog/how-to-manage-multiple-java-versions-on-mac#switch-java-jdk-via-alias) from your `.zshrc` file._
1. [**NodeJS**](/martindubenet/wed-dev-design/wiki/app-•-NodeJS---npm) :
   ```bash
   brew install node
   ```
1. [**Dart Sass**](/martindubenet/wed-dev-design/wiki/css-•-SASS.scss-preprocessor) :
   ```bash
   brew install sass/sass/sass
   ```
1. [**Git**](/martindubenet/wed-dev-design/wiki/app-•-Git) :
   ```bash
   brew install git
   ```
1. [**ESLint**](https://formulae.brew.sh/formula/eslint)
   ```bash
   brew install eslint
   ```


### #5 Install others

Here is my [list of « **_Useful workstation tools_** »](/martindubenet/wed-dev-design/wiki/Apps-⚙%EF%B8%8F)

### Check your installed global stack:

|globals|local path
|:---|:---
| Homebrew | `/opt/homebrew/`
| _Installed via brew_ | `/usr/local/`
| npm | `/usr/local/lib/node_modules/npm/node_modules/`



&nbsp;

## ⏳ Productivity apps

### Required apps for web developers

1. [Microsoft Visual Studio Code](/martindubenet/wed-dev-design/wiki/app-•-Visual-Studio-Code)

### Recommended apps

1. [Alfred](https://www.alfredapp.com/)
1. [Audacity](https://www.audacityteam.org/) with the [_FFmpeg_ plugin](https://support.audacityteam.org/basics/installing-ffmpeg) (install via Terminal: `brew install ffmpeg`)
1. [Magnet](https://magnet.crowdcafe.com/)
1. [PDFpen](https://pdfpen.com/pdfpen/) **$** : _(available within [SetApp](https://setapp.com/) package)_.
1. [Skitch](https://apps.apple.com/au/app/skitch-snap-mark-up-share/id425955336) : A companion app for **Evernote**. Better then the native _Preview_ app for screenshots. Available on [iOS devices](https://apps.apple.com/ca/app/skitch-prendre-une-photo-marquage-envoyer/id490505997?l=fr).

### Worth mentionning apps

* [Gemini](https://macpaw.com/gemini) **$** : Find and manage file duplicatas on your station.
* [Spark](https://sparkmailapp.com/) **$** : Mail reader that includes TEAM CHATS associated with a "by email" silos.
* **Markdown note taker** :
   * [Obsidian](https://obsidian.md/) on both macOs and [iOS devices](https://apps.apple.com/ca/app/obsidian-connected-notes/id1557175442?l=fr).
   * **MarkText** macOS free version [updated for Apple Silicon by Peter Thomson via github branch](github.com/peterjthomson/marktext).
   * [Tot](https://tot.rocks/) **$** on iOS, Free on macOS : Cloud note taking micro-app accross all Apple devices and support Markdown`.md` format.

### Mac system overview :

* [iStat Menus](https://bjango.com/mac/istatmenus/) **$** : Minimalistic Mac system overview. (_Or see **Sensei** below for a more advance app_)
* [Sensei](https://sensei.app/) **$** : All in one Mac system overview that comes with the included [Trim Enabler](https://cindori.org/trimenabler/) app that allow SSD disc maintenance.