&#91;&nbsp; [Git apps](/martindubenet/wed-dev-design/wiki/app-•-Git)  &nbsp;&#93;&#91;&nbsp;  [Git Bash with CLI](/martindubenet/wed-dev-design/wiki/code-•-Git-Bash-with-CLI) &nbsp;&#93;&#91;&nbsp; _Terminal command lines (CLI)_  &nbsp;&#93;&#91;&nbsp; [Setup Zsh Terminal](/martindubenet/wed-dev-design/wiki/code-%E2%80%A2-Zsh-Terminal)  &nbsp;&#93;

# Terminal command lines

| Command | Description | CLI example
| :---: | --- | ---
| `pwd` | The full path to your home directory
| `ls -la` | List all files from the repository (including hidden files) sorted by name
| `ls -d */` | List all (sub)directories within the current path
| `&&` | « AND » : _Combine two command on one line._ | `pwd && ls -la`
| `touch` | Creating a new file. _This command has its own [subset of commands to edit a file](https://phoenixnap.com/kb/touch-command-in-linux)_ | `touch NewFile.txt`
| `mkdir`| « Make Directory&#160;»&#160;: _Creating a new folder_. | `mkdir NewFolder`
| `mv` | « [Move](https://www.macworld.com/article/2080814/master-the-command-line-copying-and-moving-files.html)&#160;» one or multiple files or folders. Allowing to rename at the same time. | `mv ~/Desktop/NewFile.txt /Volumes/USB Drive/AnyFolder`
| `~/` | Root of the active user | `cd ~/Sites/`
| `cd` | « Change Directory&#160;»&#160;: _Moving to a different driver or folder._ | Win: `cd /c/`<br>Mac: `cd /Volumes/Macintosh HD/`
| `echo "String" >> file.txt` | Adds the « _String_ » as content within the file | `echo "# Hello World >> example.md`
| <kbd>⌃Ctrl</kbd>+<kbd>L</kbd> | Clear the terminal viewport.
| <kbd>⌃Ctrl</kbd>+<kbd>Z</kbd> | Stops the running command.
| <kbd>⌃Ctrl</kbd>+<kbd>X</kbd> | Stops the running command.
| <kbd>⌃Ctrl</kbd>+<kbd>C</kbd> | () Stops the running `.sh` command.

### Change directory to another disk

| OS | Description | CLI example |
| --- | --- | -- |
| macOS | _On Linux OS the term «_ [Volumes](https://github.com/martindubenet/wed-dev/wiki/workstation-setup-%E2%80%A2-macOS#volumes) _» refers to «_ Drives _» for Windows, as a disk on the computer._ | `cd /Volumes/usbT7r/Projects/www/` |
| Windows | _Windows requires to do it in two steps; First declare on what Drive, then where on that Drive._ | `cd c: && cd /c/wamp64/www/` |


### Useful sequence of commands

(1) Make a new folder, (2) move to that new folder, (3) create a new file in it.

```
mkdir NewFolder && cd NewFolder && touch NewFile.txt
```

Move to WAMP document root repository on Windows PC
```
cd c: && cd /c/wamp64/www/
```

##  macOS

> _Newer versions of macOS default to using **zsh** instead of **bash**. To switch back to bash, simply open a Terminal, type the command_ `chsh -s /bin/bash` _then close and re-open the Terminal. Read more [about it here](https://support.apple.com/kb/HT208050)._

Move to my MAMP document root repository on my remote disk
```
cd /Volumes/usbT7r/Projects/www/
```

### Change the displayed command line prefix

By default Linux terminals display «`$USERNAME@hostname ~ % `» (<kbd>%n@%m %c %# </kbd>) which can get quite long. As explained in this [unix.stackexchange comment](https://unix.stackexchange.com/questions/645156/how-to-change-the-terminal-user-name-on-macos#answer-645174) we can edit the « `~/.zshrc` » file to add a customized **prompt** line by choosing from these available Prompt [login info](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html#Login-information) followed by different [shell states](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html#Shell-state).

The following prompt example will print a shorter «`HostName ~ % `» whithout your your macOs’s ~~`$USERNAME`~~.
```
PROMPT="%m %c %# "
```

### [Terminal text editors on macOS](https://support.apple.com/en-ca/guide/terminal/apdb02f1133-25af-4c65-8976-159609f99817/mac)

1. **Nano**, now replaced by **Pico**, a simple command-line editor. It’s a good introduction to using a command-line editor because it includes easy-to-follow on-screen help.<br/>Paste this line in your browser to launch `pico` (or `nino` on older version) _General Commands Manual_ in your Terminal app:
   * [`x-man-page://nano`](x-man-page://nano)
1. **Vim** is a vi-compatible text editor. It has many powerful enhancements for moving around, searching, and editing documents. Basic editing is simple to learn, and there’s additional functionality to explore. You can access most of the functionality by using keystroke combinations that trigger certain behavior. vim, or the editor it’s modeled after, vi, is found in most UNIX-based operating systems.<br/>Paste this line in your browser to launch `vim` _General Commands Manual_ in your Terminal app:
   * [`x-man-page://vim`](x-man-page://vim)
