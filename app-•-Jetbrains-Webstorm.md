# Webstorms's useful shorcuts

| Description | Key combination |
| --- | --- |
| Comment the line | `[Ctrl]`+`[/]` |
| Comment the (multi-line) selection | `[Ctrl]`+`[/]`+`[Shift]` |
| Settings _(preferences)_ | `[Ctrl]`+`[Alt]`+`[S]` |
| Terminal window | `[Alt]`+`[F12]` |
| VCS: git Pull | `[Ctrl]`+`[T]` |
| VCS: git Commit | `[Ctrl]`+`[K]` |
| VCS: git Compare | `[Ctrl]`+`[D]` |

## Customized shortcuts

1. Open the Settings window `[Ctrl]+[Alt]+[S]` and go to `Keymap` (2nd from the left meanu).
2. Search for an available action from the list.
3. Click it and chose `Edit` from the contextual menu.
4. Then do your desired _key combination_ on the keyboard.
4. Click `Apply`and `Save`.

| Keymap | Key combination | Description |
| --- | --- | --- |
| Select in Project View | `[Alt]+[V]` | Show the active file in the _Project_ view |

***

# Plugins

* [Autoscroll Save](https://plugins.jetbrains.com/plugin/7575-autoscroll-save)
* [Prettier]() :
   * [Run _Prettier_ on Save](https://www.jetbrains.com/help/webstorm/prettier.html#ws_prettier_run_automatically_in_current_project)
* [Markdown](https://plugins.jetbrains.com/plugin/7896-markdown-navigator)

# Webstorms's required settings for projects

The following settings for _Webstorm 2017.1.4_ are based on workstation requirements by Videotron.com TI Web front-end dev team.

## [_Specifying path to ESLint package correctly_](https://www.jetbrains.com/help/webstorm/eslint.html)

1. Open Webstorms's **Terminal window** `[Alt]+[F12]`.
> *No need to change directory, it should open within you project's root directory.*
2. Type command line `npm install eslint --save-dev`
3. Open the **Settings window** `[Ctrl]+[Alt]+[S]`.
4. Go to **Languages and Frameworks ➥ JavaScript ➥ Code Quality ➥ ESLint**.
> *From the ESLint setting window*
5. Check the **_Enable_** option.
6. Specify the path to the `../node_modules/eslint` that you just installed in the project with the command line (step 2 above).
