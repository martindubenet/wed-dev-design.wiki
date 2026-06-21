# Download

### <https://code.visualstudio.com/>

> _[How to install and Sign In](https://docs.microsoft.com/en-ca/visualstudio/liveshare/use/install-live-share-visual-studio-code) the [**Live Share Extension Pack**](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare-pack)_.

<p>&nbsp;</p>

## Shortcuts

[Keyboard Shortcuts Reference](https://code.visualstudio.com/docs/customization/keybindings#_keyboard-shortcuts-reference)

1. ⊞ Windows OS : <https://go.microsoft.com/fwlink/?linkid=832145>
1.  macOS : <https://go.microsoft.com/fwlink/?linkid=832143>
1. 🐧 Linux OS : <https://go.microsoft.com/fwlink/?linkid=832144>

> _Keys reference are all (**en-US**)_

| Comments |  macOS keys (en-CA) | Windows keys (en-CA) | fr-CA Logitech K800
| --- | --- | --- | ---
| Add Line | [<kbd>⌘Command</kbd>+<kbd>K</kbd>] ➥ [<kbd>⌘Command</kbd>+<kbd>C</kbd>] | [<kbd>Ctrl</kbd>+<kbd>K</kbd>] ➥ [<kbd>Ctrl</kbd>+<kbd>C</kbd>]
| Remove Line | [<kbd>⌘Command</kbd>+<kbd>K</kbd>] ➥ [<kbd>⌘Command</kbd>+<kbd>U</kbd>] | [<kbd>Ctrl</kbd>+<kbd>K</kbd>] ➥ [<kbd>Ctrl</kbd>+<kbd>U</kbd>]
| Toggle Line | <kbd>⌘Command</kbd>+<kbd>&sol;</kbd> | <kbd>Ctrl</kbd>+<kbd>&sol;</kbd> | <kbd>Ctrl</kbd>+<kbd>É</kbd>
| Toggle Block | <kbd>ꜛSHIFT</kbd>+<kbd>⌥Option</kbd>+<kbd>A</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>Alt</kbd>+<kbd>A</kbd> | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>É</kbd>

| Actions |  macOS keys (en-CA) | Windows keys (en-CA) | fr-CA Logitech K800
| --- | --- | --- | ---
| Open file | <kbd>⌘Command</kbd>+<kbd>P</kbd> ➥ … | <kbd>Ctrl</kbd>+<kbd>P</kbd> ➥ …
| Jump to line number | <kbd>↑</kbd>+<kbd>G</kbd> | <kbd>Ctrl</kbd>+<kbd>G</kbd>
| Jump to matching bracket | <kbd>⌘Command</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>&bsol;</kbd> | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>&bsol;</kbd> | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>&lt;</kbd>
| Insert cursor Above _-or-_ Below | <kbd>⌘Command</kbd>+<kbd>⌥Option</kbd>+[<kbd>↓</kbd>_-or-_<kbd>↑</kbd>] | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+[<kbd>↓</kbd>_-or-_<kbd>↑</kbd>]
| Move line Up _-or-_ Down | <kbd>⌥Option</kbd>+[<kbd>↓</kbd>_-or-_<kbd>↑</kbd>] | <kbd>Alt</kbd>+[<kbd>↓</kbd>_-or-_<kbd>↑</kbd>]
| Copy line Up _-or-_ Down | <kbd>ꜛSHIFT</kbd>+<kbd>⌥Option</kbd>+[<kbd>↓</kbd>_-or-_<kbd>↑</kbd>] | <kbd>ꜛSHIFT</kbd>+<kbd>Alt</kbd>+[<kbd>↓</kbd>_-or-_<kbd>↑</kbd>]
| EsLint Error & Warning messages eazy fixing via Intellisense | (1) <kbd>Mouse hover</kbd>, (2) <kbd>⌘Command</kbd>+<kbd>.</kbd> | (1) <kbd>Mouse hover</kbd>, (2) <kbd>⌃Ctrl</kbd>+<kbd>.</kbd>

## Dev tricks

* When you get errors in VS Code Editor view:
   1. position your cursor hover that (red underlined) error and click <kbd>⌃Ctrl</kbd>+<kbd>.</kbd>,
   2. The pop-up will appear with a list of proposed actions to click to fix this error.

| View (_toggle panels_) |  macOS keys (en-CA) | Windows keys (en-CA) | (fr-CA Win) Logitech K800
| --- | --- | --- | ---
| Terminal | <kbd>Ctrl</kbd>+<kbd>`</kbd> || ∅

### [**Detecting keybinding conflicts**](https://code.visualstudio.com/docs/getstarted/keybindings#_detecting-keybinding-conflicts)

The _Keyboard Shortcuts_ editor has a context menu command _**Show Same Keybindings**_, which will filter the keybindings based on a keyboard shortcut to display conflicts.

### Emmet abbreviations

* **VS Code plugin**
   * <a href="https://marketplace.visualstudio.com/items?itemName=ysemeniuk.emmet-live" target="plugin">Emmet Live</a>
* **Emmet shortcut**
   * <mark>[<kbd>!</kbd>+<kbd>⎆ENTER</kbd>]</mark> = Creates and HTML document template including « <code>&lt;!DOCTYPE html>, &lt;html>&lt;head />&lt;body />&lt;/html></code> » tags all at one.
* **CheatSheet**
   * https://docs.emmet.io/cheat-sheet/



&nbsp;

## Enable VS Code CLI (_Command Line Interface_)

Linux terminal ( macOS) users can run _VS Code_ from the terminal. This is very useful for users that rely [Git app](/martindubenet/wed-dev-design/wiki/app-%E2%80%A2-Git) to manage their sources.

1. Launch _VS Code_,
1. Open the _Command Palette_ (<kbd>⌘Command</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>P</kbd>)
1. Fill in «`Shell Command:`», then select «`Shell Command: Install 'code' command in PATH`».

![shell command](https://code.visualstudio.com/assets/docs/setup/mac/shell-command.png)

User CLI to launch VS Code in a preset local repository

1. Edit your (hidden) shell file : `~/.zshrc`,
1. Add an alias to use in your CLI (Terminal) app : `alias vsc99='code ~/Projects/Example99'`

&nbsp;

## Settings.json

* Keyboard shortcut: <kbd>⌘Command</kbd>+<kbd>,</kbd>
* From app menu, navigate to: <kbd>File</kbd> > <kbd>Preferences</kbd> > <kbd>Settings</kbd>
* From top Search bar, type: `>preferences: Open Settings (UI)`

> _Also available is `defaultSettings.json` via Search bar :_ `>preferences: Open Default Settings (JSON)`

### Workspace Settings

* From Explorer window, open: `projectRoot` > `.vscode` > `settings.json`

We customize settings to [identifying VS Code window](https://gparlakov.medium.com/identifying-vs-code-window-c7bed57100fc) and even differentiate it with this [Window Colors](https://marketplace.visualstudio.com/items?itemName=stuart.unique-window-colors) plugin.

### User Settings

* From top Search bar, type: `>preferences: Open User Settings (JSON)`

It is useful to refer to the [**VS Code default `settings.json`**](https://code.visualstudio.com/docs/getstarted/settings#_default-settings) to better understand the following parameters.

| OS | Menu navigation | jSon file
| --- | --- | ---
|  macOS | _Code_ > _Preferences_ > _Settings_<br><kbd>⌘Command</kbd>+<kbd>,</kbd> | `~/Library/Application Support/Code/User/settings.json`
| Windows | _File_ > _Preferences_ > _Settings_ | `%APPDATA%\Code\User\settings.json`


> _My following personnal `settings.json` includes the [_Prettier_](#Prettier) extension_

```
// USER SETTINGS
  "css.lint.ieHack": "warning",
  "editor.autoClosingBrackets": "always",
  "editor.codeLens": false,
  "editor.colorDecorators": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.fontSize": 16,
  "editor.formatOnSave": true,
  "editor.hover.delay": 1500,
  "editor.insertSpaces": false, // false =tabs, true =spaces
  "editor.parameterHints.enabled": true,
  "editor.quickSuggestions": true,
  "editor.renderControlCharacters": true,
  "editor.renderIndentGuides": true,
  "editor.semanticHighlighting.enabled": true,
  "editor.suggest.preview": true,
  "editor.tabCompletion": "onlySnippets",
  "editor.tabSize": 2,
  "editor.renderWhitespace": "boundary",
  "editor.wordWrap": "on",
  "editor.wordWrapColumn": 40,
  "editor.wrappingIndent": "deepIndent",
  "emmet.excludeLanguages": [
    "markdown"
  ],
  "emmet.includeLanguages": {
    "twig": "html",
    "vue": "html",
    "vue-html": "html"
  },
  "emmet.showSuggestionsAsSnippets": true,
  "emmet.triggerExpansionOnTab": true,
  "explorer.confirmDragAndDrop": true,
  "files.defaultLanguage": "activeEditorLanguage",
  "files.saveConflictResolution": "askUser",
  "git.autofetch": true,
  "git.fetchOnPull": true,
  "html.format.wrapLineLength": 4,
  "html.autoClosingTags": true,
  "js/ts.autoClosingTags": true,
  "svgPreview.autoOpen": false,
  "window.zoomLevel": 1,
  "workbench.colorTheme": "Visual Studio Dark",
  "workbench.editorAssociations": {
    "*.svg": "default"
  },
  "workbench.startupEditor": "newUntitledFile",
  "workbench.tree.indent": 30,
  "[css]": {
    "editor.codeLens": false
  },
  "[json]": {
    "editor.quickSuggestions": {
      "strings": true
    },
    "editor.suggest.insertMode": "replace"
  },
}
```

### Extension Settings

#### [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
```bash
{
    // If `Auto Close Tag` extension
    "auto-close-tag.SublimeText3Mode": true
}
```

#### [ESLint by Microsoft](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

This setting (implemented in [v2.0.4](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint#version-2.0.4)) below turns on « _**Auto Fix on Save**_ » for ESLint only.
```bash
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": "explicit"
    }
```
There is also these 2 « Time Budget » boolean settings available since version [2.4.0](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint#version-2.4.0-same-as-2.3.5-pre-release):
1. `eslint.timeBudget.onValidation` : _The time budget in milliseconds to spend on validation before showing an error_,
1. `eslint.timeBudget.onFixes` : _The time budget in milliseconds to spend on computing fixes before showing a warning_.



#### [Live Sass Compiler](https://github.com/ritwickdey/vscode-live-sass-compiler/blob/master/docs/settings.md)

The following setup, recommanded for WORKSPACE SETTINGS of a Wordpress Theme development, expect the SASS files to be within a dedicated folder (ex: `/css-sources`) located at the same level as the `/css` folder.
```
{
    // If `Live Sass Compiler` extension
    "liveSassCompile.settings.formats": [
        {
            "format": "expanded",
            "extensionName": ".css",
            "savePath": "~/../css/"
        },
        {
            "format": "compressed",
            "extensionName": ".min.css",
            "savePath": "~/../css/"
        }
    ],
    "liveSassCompile.settings.includeItems": [
        "**/wp-content/themes/**"
    ],
    "liveSassCompile.settings.excludeList": [ 
        "**/node_modules/**",
        "**/wp-admin/**",
        "**/wp-content/plugins/**",
        "**/wp-content/themes/twenty**/**",
        "**/wp-content/themes/**/style.css",
        "**/wp-includes/**",
        ".vscode/**",
        "._**"
    ]
}
```

#### Theme [Nu Disco](https://marketplace.visualstudio.com/items?itemName=dbanksdesign.nu-disco)
```bash
{
    "workbench.colorTheme": "Nu Disco Dark",
    "workbench.preferredDarkColorTheme": "Nu Disco Dark",
    "workbench.preferredLightColorTheme": "Nu Disco Dark",
}
```

#### [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

```zsh
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "SimonSiefke.prettier-vscode",
```

#### PHP project
If you are in a **PHP project** (this MAMP path is personnal):

```bash
    // PHP in vs code (native)
    "php.validate.enable": true,
    "php.suggest.basic": true, //wampserver64 v.3.2.2.2
    "php.executablePath": "/Applications/MAMP/bin/php/php7.0.12/bin/php",
```


### Set your Terminal shell profile

![Set Default Terminal Profile - dropdowm menu](https://i.imgur.com/QgJzNMS.png)

1. Menu ➥ View ➥ **Terminal**,
1. Click the **`+` dropdown**,
1. Choose **Select Default Profile**.

> _Only on Windows the default profile is **PowerShell**. On macOS the default used to be **Bash** now is **Zsh**._

1. Know what shell is active in your Terminal
   ```
   echo $SHELL
   ```
1. Toggle your shell
   ```
   # Switch to Bash
   chsh -s /bin/bash

   # Switch to Zsh
   chsh -s /bin/zsh
   ```


&nbsp;

## Extensions for front-end development

> ### JavaScript Debugger
> This extension in included by default
> * https://github.com/microsoft/vscode-js-debug
> ### Others
> _To install an extension use the shortcut_ **Ctrl**+**Shift**+**P**.

1. [Alphabetical Sorter](https://marketplace.visualstudio.com/items?itemName=ue.alphabetical-sorter)
1. [Auto Rename Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-rename-tag)
1. [AutoFileName](https://marketplace.visualstudio.com/items?itemName=JerryHong.autofilename)
1. [Bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks)
1. [Bootstrap 3 Snippets](https://marketplace.visualstudio.com/items?itemName=wcwhitehead.bootstrap-3-snippets)
1. [browserSync plugin](https://marketplace.visualstudio.com/items?itemName=jeremyrajan.browsersync) requires [BrowserSync script](https://www.browsersync.io) installed globally.
1. [Class autocomplete for HTML](https://marketplace.visualstudio.com/items?itemName=AESSoft.aessoft-class-autocomplete)
1. [Change-case](https://marketplace.visualstudio.com/items?itemName=wmaurer.change-case) : Switch to/from Lowercase, Uppercase, Chamelcase, etc.
1. [Color Info](https://marketplace.visualstudio.com/items?itemName=bierner.color-info)
1. [CSS in JS](https://marketplace.visualstudio.com/items?itemName=paulmolluzzo.convert-css-in-js)
1. [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) : Debug your JavaScript code in the Google Chrome browser.
1. [Emmet Live](https://marketplace.visualstudio.com/items?itemName=ysemeniuk.emmet-live) : Expand your [_Emmet abbreviation_](https://docs.emmet.io/abbreviations/) dynamically while typing. Trigger it using `[F1]` > `Emmet Live`.
1. [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) uses the [ESLint](https://eslint.org/) library installed in the opened workspace folder to find and fix JavaScript problems.
1. [Figma for VS Code](https://marketplace.visualstudio.com/items?itemName=figma.figma-vscode-extension)
1. [Formatting Toggle](https://marketplace.visualstudio.com/items?itemName=tombonnike.vscode-status-bar-format-toggle)
1. [FTP Simple](https://marketplace.visualstudio.com/items?itemName=humy2833.ftp-simple) : Directly _Open_, _Edit_ and _Save_ files live on the server. See this [YouTube tutorial](https://www.youtube.com/watch?v=3jB2vdZb-_s).
1. [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) : Launch a development local Server with live reload feature for static & dynamic pages.
1. [Live Share Extension Pack](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare-pack) plugin for pair programming. Read instructions on [_how to install and sign in_](https://docs.microsoft.com/en-ca/visualstudio/liveshare/use/install-live-share-visual-studio-code).
1. [Remote SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) by Microsoft : Open any folder on a remote machine using SSH and take advantage of VS Code's full feature set.
1. [gettext](https://marketplace.visualstudio.com/items?itemName=mrorz.language-gettext) : Adds syntax highlight to `.po`, `.pot` and `.potx` files.
1. [HEX-to-RGBA](https://marketplace.visualstudio.com/items?itemName=dakshmiglani.hex-to-rgba) : Allows designers to easily convert selected Hex Code to RGBA on VSCode.
1. [Highlight Matching Tag](https://marketplace.visualstudio.com/items?itemName=vincaslt.highlight-matching-tag)
1. [HTML Boilerplate](https://marketplace.visualstudio.com/items?itemName=sidthesloth.html5-boilerplate)
1. [HTML CSS Support](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css)
1. [HTMLHint](https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint)
1. [jQuery Code Snippets](https://marketplace.visualstudio.com/items?itemName=donjayamanne.jquerysnippets)
1. [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)
1. [Npm Dependency](https://marketplace.visualstudio.com/items?itemName=howardzuo.vscode-npm-dependency) to easily update dependencies to latest versions via contextual menu.
1. [Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)
1. [Placeholder Images](https://marketplace.visualstudio.com/items?itemName=JakeWilson.vscode-placeholder-images)
1. [Preview on Web Server](https://marketplace.visualstudio.com/items?itemName=yuichinukiyama.vscode-preview-server)
1. [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
1. [Remote - WSL](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) by Microsoft (_Windows Subsystem for Linux_)
1. [SVG Preview](https://marketplace.visualstudio.com/items?itemName=SimonSiefke.svg-preview)
1. [Snyk Security](https://marketplace.visualstudio.com/items?itemName=snyk-security.snyk-vulnerability-scanner) Easily find and fix issues in your code, open source dependencies.
1. [Tailwind CSS Intellisense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) by Tailwind Labs.
1. [TODO Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight)
1. [Volar - Vue Language Features](https://marketplace.visualstudio.com/items?itemName=Vue.volar) language support extension built for <kbd>Vue</kbd>, <kbd>Vitepress</kbd> and <kbd>petite-vue</kbd>.
1. [Vue VSCode Snippets](https://marketplace.visualstudio.com/items?itemName=sdras.vue-vscode-snippets#snippets) ads common Vue tags as shortcuts.
1. [Wordpress Snippets](https://marketplace.visualstudio.com/items?itemName=wordpresstoolbox.wordpress-toolbox)
1. [XML Tools](https://marketplace.visualstudio.com/items?itemName=DotJoshJohnson.xml)

### Themes

1. [Atom One Dark Theme](https://marketplace.visualstudio.com/items?itemName=akamud.vscode-theme-onedark)
1. [Nu Disco Theme](https://marketplace.visualstudio.com/items?itemName=dbanksdesign.nu-disco)


### CSS preprocessors

Visual Studio Code has built-in support for editing style sheets in CSS `.css`, SCSS `.scss` and Less `.less`. In addition, you can install an extension for greater functionality and/or [transpiling Sass and Less into CSS](https://code.visualstudio.com/docs/languages/css#_transpiling-sass-and-less-into-css).

1. [Live SASS Compiler](https://marketplace.visualstudio.com/items?itemName=ritwickdey.live-sass) — _See the **Workspace Settings** above_.
1. [Sass Variables Helper](https://marketplace.visualstudio.com/items?itemName=Nkzq.sass-variables-helper)

### Design system

1. [Adobe XD for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=Adobe.xd&ssr=false#overview)
   * [**Design System Package (_DSP_)**](https://github.com/AdobeXD/design-system-package-dsp) on GitHub
      * [Bootstrap 5 DSP for the Adobe XD Extension for VS Code](https://foxbox.com/blog/adobe-xd-vs-code-bootstrap-dsp/)

### Text editing

1. [change-case](https://marketplace.visualstudio.com/items?itemName=wmaurer.change-case) : <kbd>[F1]</kbd> ➥ `Change case`
   1. `lower` (minuscules) _or_ `upper` (majuscules).
   1. `pascal` _or_ `chamel`
   1. `kebab` _or_ `param` (_Both converts to a lower case, dash separated string_)
   1. `snake` (_Convert to a lower case, underscore separated string_)
   1. `sentence` (default : _Only first letter is Upper case, keeps white spaces_)
   1. `title` (_Convert to a space separated string with the first character of every word upper cased_)

### Source control

#### Git

1. [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)
1. [Git Project Manager](https://marketplace.visualstudio.com/items?itemName=felipecaputo.git-project-manager)
1. [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

#### TFS

1. [Visual Studio Team Services](https://marketplace.visualstudio.com/items?itemName=ms-vsts.team)

### Programming languages

#### Java

1. [Language Support for Java™ by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java)

#### PHP

1. [PHP Intellisense](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense)
1. [Twig Language 2](https://marketplace.visualstudio.com/items?itemName=mblode.twig-language-2)


### To develop on local server

#### Simple HTML pages

1. [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

#### PHP
```
{
    // If native php in VScode
    "php.validate.enable": true,
    "php.suggest.basic": true,
    "php.validate.executablePath": "C:/wamp64/bin/php/php7.4.0/php.exe", //wampserver64 v.3.2.2.2
}
```

1. [PHP Server](https://marketplace.visualstudio.com/items?itemName=brapifra.phpserver)
1. [PHP Intellisense](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense)

```
{
   // If `PHP Intellisense` extension
   "php.suggest.basic": false // to prevent conflict with VScode's native php linter
}
```


#### ASP.NET

1. [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
1. [IIS Express](https://marketplace.visualstudio.com/items?itemName=warren-buckley.iis-express)



&nbsp;

## Developing tools for VS Code

### Language configuration guide

[Configuring auto closing tags](https://code.visualstudio.com/api/language-extensions/language-configuration-guide#autoclosing)
This is set at a [LanguageConfiguration level for a specific language](https://github.com/Microsoft/vscode/issues/2871#issuecomment-338364014).

```bash
{
    "autoClosingPairs": [
        { "open": "<!--", "close": "-->", "notIn": ["comment"] }
    ],
}
```