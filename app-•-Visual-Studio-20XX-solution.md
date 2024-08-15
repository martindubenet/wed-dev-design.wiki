# VS 20XX

## Instalation guide

1. Download [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) edition ($ Free).
1. When asked what task you plan to do, select the basic « ✅ _**Web and ASP.NET Development**_ » option if you don't know what to chose.

> _It is normal if you see multiple versions installed on your workstation. Deleting the obsolete ones is a good practice._

### Change the GUI language

> _Choose in **which language** you want your GUI before downloading, it is easier then [switching after since it requires to install languages packages](https://www.youtube.com/watch?v=gJYGErPDbzw). These instructions are for English version._

By default VS20XX will be installed according to your Windows OS language. IF you want to have VS20XX displayed in English language (_and you probably should_) then you need to:

1. First Exit the application,
1. Launch « **_Visual Studio Installer_** » application,
1. You may see multiple versions installed. Choose the one you want to switch to English and click on the « **_Modify_** » button available on the options on the right of this version,
1. From the _Modify_ window, go to the 3rd tab « _**Language Packs**_ »,
1. Check the (English) missing language that you want then click the « **_Modify_** » button in the bottom-right of the window.
1. Launch the application,
1. Go to Tools > Options. Then go to Environment > International Settings,
1. Look for the « _**Language**_ » dropdown. Your installed language pack should appear as an option in that dropdown list.
1. Choose your prefered language then click _**OK**_.


### Adding **Bash** to the list of available shells within new Terminal:
1. Tools ➥ Options
1. Options window ➥ Environment ➥ Terminal ➥ **Add**
   1. Name: `Bash`
   1. Shell location: `C:\Program Files\Git\bin\bash.exe`
   1. Arguments: `--login -1`

### More about new features:

* [How can I use a git bash terminal profile in Visual Studio 2019?](https://stackoverflow.com/questions/62109412/how-can-i-use-a-git-bash-terminal-profile-in-visual-studio-2019)
* [_Say hello to the new Visual Studio **terminal**!_](https://devblogs.microsoft.com/visualstudio/say-hello-to-the-new-visual-studio-terminal/)
* [_The **PowerShell** you know and love now with a side of Visual Studio_](https://devblogs.microsoft.com/visualstudio/the-powershell-you-know-and-love-now-with-a-side-of-visual-studio/)

<p>&nbsp;</p>

# CODING TIPS

## Using Web Compiler

For an obscure reason one of the project that I'm working on requires to **run Visual Studio As Administrator** for the extension to be enable.

BUILD short cut is `shift` + `alt` + `Y`

![Build menu](https://raw.githubusercontent.com/madskristensen/WebCompiler/master/art/build-menu.png)

## SHORTCUTS

> Cheatsheet of ALL shorcuts http://visualstudioshortcuts.com/2017/

Tab navigation within Main Menu Bar

1. `alt` : Turn hotkeys visible for easy navigation,
2. then press `whatever letter` : Opens the contextual window.

Box Selection & Multiline Text Editing

* `shift` + `alt` = Box selection
* `shift`+ `alt` + `arrow down/up` = multi-line box selection

Uppercase to Lowercase (majuscules VS minuscules)

* `Ctrl` + `U`
* `Ctrl` + `shift` + `U`

Formating and/or Tab indexing files automatically

* Combination of `Ctrl` + `K` then `D`.

Search & Replace

* `Ctrl` + `,` = Quick search
* `Ctrl` + `F` = Search within file,
* `Ctrl` + `shift` + `F` = Search in the entire solution.

# OPTIONS (Preferences)

## Launch PoEdit app when opening a `.po` file

To force Visual Studio 2015 to launch PoEdit when clicking on a “.po” files it first needs to exist as a tool within Visual Studio echosystem. Then it is just a matter of setting it as the default editor of `.po` files.

1) Set PoEdit as an External Tool

![Set PoEdit as External Tools within Visual Studio 2015](http://i.imgur.com/Qo9ohCj.png)

2) Set PoEdit as default editor for .po files within Visual Studio 2015

![Set PoEdit app as default editor for po files within Visual Studio 2015](http://i.imgur.com/FHpxArK.jpg)


<p>&nbsp;</p>

# Installation

## TOOLS OPTIONS

### Font size for code lines

1. Main menu > `Tools` > `Options`. From `Options` window:
2. `Environment`
3. `Fonts and Colors`
4. Look for the `Size` dropdown options.
5. I prefer **size 12**.

### Changing _foreground_ and _background_ colors for Search results

1. Main menu > `Tools` > `Options`. From `Options` window:
2. `Environment`
3. `Fonts and Colors`
4. Sroll down the `Display items`list to **Find Match Highlight**
5. Choose a very **flashy color that contrast** with whitesmoke text color. Like _Jaunâtre_ or pure _Yellow_.

### View Whitespace

1. Main menu > `Edit` > `Advanced` > **`View White Space`**

### Word wrap code lines

1. Main menu > `Tools` > `Options`. From `Options` window:
2. `Text Editor`
3. `All Languages`
4. Under _`Setting`_, check **`Word wrap`** + **`Show visual glyphs for word wrap`**.

> _Reference: [How to set WORD WRAP in preferences](https://docs.microsoft.com/en-us/visualstudio/ide/reference/how-to-manage-word-wrap-in-the-editor?view=vs-2019#to-set-word-wrap-preferences)_

### Track active item

Track active file in Solution Explorer Window

1. Main menu > `Tools` > `Options`. From `Options` window:
2. `Projects and Solutions`
3. Check **`Track Active Item…`**

## LANGUAGE

1. Use the app **Visual Studio Installer**
2. Look for the `More▼` dropdown menu on the right of your _Installed_ product.
3. Click on `Modify` from that `More▼` dropdown.
4. Go to the 3rd tab: **Language packs**.
5. Check the language you wish to add.
6. **DO NOT finish there!** Before cclicking on the ``Modify`` button, select « ``Download all, then install`` » option from the dropdown menu next to the button.
7. Now click on the ``Modify`` button.

## EXTENSIONS for Front-end development

An excellent source of reference is the obsolete plugin [Web Essentials 2017](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.WebExtensionPack2017) that as been broken down to smaller child plugins.

* [Bundler & Minifier](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.BundlerMinifier)
* [Browser Reload on Save](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.BrowserReloadonSave)
* [Browser Sync](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.BrowserSync)
* [Code Compare](https://marketplace.visualstudio.com/items?itemName=DevartSoftware.CodeCompare) works both as stand alone app OR VS extension.
* [Color Picker](https://marketplace.visualstudio.com/items?itemName=ShemeerNS.ColorPicker)
* [Git Diff Margin](https://marketplace.visualstudio.com/items?itemName=LaurentKempe.GitDiffMargin)
* [Git Web Links](https://marketplace.visualstudio.com/items?itemName=reduckted.GitWebLinks)
* [HTML Tools](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.HtmlTools)
* [Open Command Line](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.OpenCommandLine) --or-- [Whack Whack Terminal](https://marketplace.visualstudio.com/items?itemName=DanielGriffen.WhackWhackTerminalerminal)
* [Productivity Power Tools](https://marketplace.visualstudio.com/items?itemName=VisualStudioPlatformTeam.ProductivityPowerPack2017)
* [Multiline Search and Replace](https://marketplace.visualstudio.com/items?itemName=PeterMacej.MultilineSearchandReplace)
* [Web Compiler](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.WebCompiler)

