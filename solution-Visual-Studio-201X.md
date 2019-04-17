# Installation

## TOOLS OPTIONS

### Word wrap code lines

1. Main menu > `Tools` > `Options`
2. From `Options` window<
3. `Text Editor`
4. `All Languages`
5. Under _`Setting`_, check `**Word wrap**` + `**Show visual glyphs for word wrap**`.

> _Reference: [How to set WORD WRAP in preferences](https://docs.microsoft.com/en-us/visualstudio/ide/reference/how-to-manage-word-wrap-in-the-editor?view=vs-2019#to-set-word-wrap-preferences)_

### Track active item

Track active file in Solution Explorer Window

1. Main menu > `Tools` > `Options`
2. From `Options` window > `Projects and Solutions`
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
* [Color Picker](https://marketplace.visualstudio.com/items?itemName=ShemeerNS.ColorPicker)
* [HTML Tools](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.HtmlTools)
* [Open Command Line](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.OpenCommandLine) --or-- [Whack Whack Terminal](https://marketplace.visualstudio.com/items?itemName=DanielGriffen.WhackWhackTerminalerminal)
* [Web Compiler](https://marketplace.visualstudio.com/items?itemName=MadsKristensen.WebCompiler)

# CODING TIPS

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
