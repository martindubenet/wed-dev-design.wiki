# Download

### <https://code.visualstudio.com/>

## Shortcuts

[Keyboard Shortcuts Reference](https://code.visualstudio.com/docs/customization/keybindings#_keyboard-shortcuts-reference)

* Windows: <https://go.microsoft.com/fwlink/?linkid=832145>
* Mac OS : <https://go.microsoft.com/fwlink/?linkid=832143>
* Linux: <https://go.microsoft.com/fwlink/?linkid=832144>


| (en-US) key combination | Comments | Logitech K800 fr-CA |
| --- | --- | --- |
| `Ctrl`+`K` + `Ctrl`+`C` | Comment line: Add|
| `Ctrl`+`K` + `Ctrl`+`U` | Comment line: Remove |
| `Ctrl`+`/` | Comment line: Toggle | `Ctrl`+`é` |
| `Shift`+`Alt`+`A` | Comment block: Toggle | `Ctrl`+`é`

| Key combination | Jumping/Moving code lines | Logitech K800 fr-CA |
| --- | --- | --- |
| `Ctrl`+`Shift`+`\` | Jump to matching bracket | `Ctrl`+`Shift`+`<` |
| `Ctrl`+`Alt`+`↓` _-or-_ `↑` | Insert cursor Above _-or-_ Below |
| `Alt`+`↓` _-or-_ `↑` | Move line Up _-or-_ Down |
| `Shift`+`Alt`+`↓` _-or-_ `↑` | Copy line Up _-or-_ Down |

## Settings.json

From top menu bar: File > Preferences > Settings

### User Settings
```
{
    "editor.autoClosingBrackets": "always",
    "editor.codeLens": false,
    "editor.fontSize": 16,
    "editor.insertSpaces": true,
    "editor.renderControlCharacters": true,
    "editor.renderIndentGuides": true,
    "editor.renderWhitespace": "boundary",
    "editor.wordWrap": "on",
    "editor.wordWrapColumn": 40,
    "editor.wrappingIndent": "deepIndent",
    "emmet.triggerExpansionOnTab": true,
    "explorer.confirmDragAndDrop": true,
    "files.defaultLanguage": "activeEditorLanguage",
    "files.saveConflictResolution": "askUser",
    "git.autofetch": true,
    "git.fetchOnPull": true,
    "html.format.wrapLineLength": 4,
    "terminal.integrated.shell.windows": "C:\\Program Files\\Git\\bin\\bash.exe",
    "window.zoomLevel": 1,
    "workbench.preferredDarkColorTheme": "Default Dark+",
    "workbench.startupEditor": "newUntitledFile",
    "workbench.tree.indent": 30,
    "[css]": {
        "editor.codeLens": false
    },
}
```

## Extensions for front-end development

> _To install an extension use the shortcut_ **Ctrl**+**Shift**+**P**.

* [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
* [AutoFileName](https://marketplace.visualstudio.com/items?itemName=JerryHong.autofilename)
* [beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify)
* [Bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks)
* [Bootstrap 3 Snippets](https://marketplace.visualstudio.com/items?itemName=wcwhitehead.bootstrap-3-snippets)
* [browserSync plugin](https://marketplace.visualstudio.com/items?itemName=jeremyrajan.browsersync) requires [BrowserSync script](https://www.browsersync.io) installed globally.
* [Class autocomplete for HTML](https://marketplace.visualstudio.com/items?itemName=AESSoft.aessoft-class-autocomplete)
* [Change-case](https://marketplace.visualstudio.com/items?itemName=wmaurer.change-case) : Switch to/from Lowercase, Uppercase, Chamelcase, etc.
* [Color Info](https://marketplace.visualstudio.com/items?itemName=bierner.color-info)
* [CSS in JS](https://marketplace.visualstudio.com/items?itemName=paulmolluzzo.convert-css-in-js)
* [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) : Debug your JavaScript code in the Google Chrome browser.
* [FTP Simple](https://marketplace.visualstudio.com/items?itemName=humy2833.ftp-simple) : Directly _Open_, _Edit_ and _Save_ files live on the server.
* [gettext](https://marketplace.visualstudio.com/items?itemName=mrorz.language-gettext) : Adds syntax highlight to `.po`, `.pot` and `.potx` files.
* [HEX-to-RGBA](https://marketplace.visualstudio.com/items?itemName=dakshmiglani.hex-to-rgba) : Allows designers to easily convert selected Hex Code to RGBA on VSCode.
* [Highlight Matching Tag](https://marketplace.visualstudio.com/items?itemName=vincaslt.highlight-matching-tag)
* [HTML Boilerplate](https://marketplace.visualstudio.com/items?itemName=sidthesloth.html5-boilerplate)
* [HTML CSS Support](https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css)
* [HTMLHint](https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint)
* [jQUery Code Snippets](https://marketplace.visualstudio.com/items?itemName=donjayamanne.jquerysnippets)
* [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)
* [npm Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.npm-intellisense)
* [Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)
* [Placeholder Images](https://marketplace.visualstudio.com/items?itemName=JakeWilson.vscode-placeholder-images)
* [Preview on Web Server](https://marketplace.visualstudio.com/items?itemName=yuichinukiyama.vscode-preview-server)
* [TODO Highlight](https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight)
* [XML Tools](https://marketplace.visualstudio.com/items?itemName=DotJoshJohnson.xml)

### CSS preprocessors

Visual Studio Code has built-in support for editing style sheets in CSS `.css`, SCSS `.scss` and Less `.less`. In addition, you can install an extension for greater functionality and/or [transpiling Sass and Less into CSS](https://code.visualstudio.com/docs/languages/css#_transpiling-sass-and-less-into-css).

* [Less IntelliSense](https://marketplace.visualstudio.com/items?itemName=mrmlnc.vscode-less)
* [Live SASS Compiler](https://marketplace.visualstudio.com/items?itemName=ritwickdey.live-sass) — _See the **Workspace Settings** above_.
* [Sass Variables Helper](https://marketplace.visualstudio.com/items?itemName=Nkzq.sass-variables-helper)

### Text editing

* [change-case](https://marketplace.visualstudio.com/items?itemName=wmaurer.change-case) : `[F1]` > `Change case` ... `Lower` (minuscules) _or_ `Upper` (majuscules).

### Source control

#### Git

* [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)
* [Git Project Manager](https://marketplace.visualstudio.com/items?itemName=felipecaputo.git-project-manager)
* [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

#### TFS

* [Visual Studio Team Services](https://marketplace.visualstudio.com/items?itemName=ms-vsts.team)

### Programming languages

#### Java

* [Language Support for Java™ by Red Hat](https://marketplace.visualstudio.com/items?itemName=redhat.java)

#### PHP

* [PHP Intellisense](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense)
* [Twig](https://marketplace.visualstudio.com/items?itemName=whatwedo.twig)


### To develop on local server

#### Simple HTML pages

* [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

#### PHP
```
{
    // native php in VScode
    "php.validate.enable": true,
    "php.suggest.basic": true,
    "php.validate.executablePath": "C:/wamp64/bin/php/php7.4.0/php.exe", //wampserver64 v.3.2.2.2
}
```

* [PHP Server](https://marketplace.visualstudio.com/items?itemName=brapifra.phpserver)
* [PHP Intellisense](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense)

```
{
   // extension `PHP Intellisense`
   "php.suggest.basic": false // to prevent conflict with VScode's native php linter
}
```

* [Wordpress Snippet](https://marketplace.visualstudio.com/items?itemName=tungvn.wordpress-snippet)



#### ASP.NET

* [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
* [IIS Express](https://marketplace.visualstudio.com/items?itemName=warren-buckley.iis-express)

## Extension Settings

### [Auto Close Tag](https://marketplace.visualstudio.com/items?itemName=formulahendry.auto-close-tag)
```
{
    // extension name: `Auto Close Tag`
    "auto-close-tag.SublimeText3Mode": true
}
```

### [Beautify]((https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify))
```
{
    // extension name: `Beautify`
    "beautify.language": {
        "css": ["css", "scss"]
    }
}
```

### [Live Sass Compiler](https://github.com/ritwickdey/vscode-live-sass-compiler/blob/master/docs/settings.md)

The following setup, recommanded for WORKSPACE SETTINGS of a Wordpress Theme development, expect the SASS files to be within a dedicated folder (ex: `/css-sources`) located at the same level as the `/css` folder.
```
{
    // extension name: `Live Sass Compiler`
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
        ".vscode/**",
        "**/wp-admin/**",
        "**/wp-includes/**",
        "**/wp-content/themes/twenty**/**",
        "**/wp-content/themes/**/style.css"
    ]
}
```