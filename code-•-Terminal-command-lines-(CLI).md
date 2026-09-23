&#91;&nbsp; [Git apps](/martindubenet/wed-dev-design/wiki/app-•-Git)  &nbsp;&#93;&#91;&nbsp;  [Git via Terminal (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Git-via-Terminal-CLI) &nbsp;&#93;&#91;&nbsp; _Terminal command lines (CLI)_  &nbsp;&#93;&#91;&nbsp; [Setup Terminal shell](/martindubenet/wed-dev-design/wiki/setup-%E2%80%A2-Terminal-shell-—-Bash-vs-Zsh)  &nbsp;&#93;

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
| macOS | _On Linux OS the term «_ [Volumes](https://github.com/martindubenet/wed-dev/wiki/workstation-setup-%E2%80%A2-macOS#volumes) _» refers to «_ Drives _» for Windows, as a disk on the computer._ | `cd /Volumes/usbT7r/Projects/www/`
| Ubuntu Linux | _Same as on macOS_ | `cd ~/Projects/`
| Windows | _Windows requires to do it in two steps; First declare on what Drive, then where on that Drive._ | `cd c: && cd /c/wamp64/www/`


### Shell command lines

| Command | Description |
| :--- | :--- |
| `echo $SHELL` | Know what shell is active
| `chsh -s /bin/bash` | Switch **to Bash** terminal shell
| `chsh -s /bin/zsh` | Switch **to Zsh** terminal shell
| `which zsh` | Validate that you have **Zsh** intalled


&nbsp;

## Useful sequence of commands

(1) Make a new folder, (2) move to that new folder, (3) create a new file in it.

```
mkdir NewFolder && cd NewFolder && touch NewFile.txt
```

Move to WAMP document root repository on Windows PC
```
cd c: && cd /c/wamp64/www/
```

## Unix mail
When launching a Terminal window (on  macOS) you may have a line that says « `You have mail` ». This is NOT your usual E-mail, this is your Unix server mail system. These mail messages are probably about tested email form submits that did not got delivered.

**mail** is one of many _**cron**_ sequencer. _[**Cron**](https://en.wikipedia.org/wiki/Cron) is a time-based job scheduler. A scheduled job is known as a cron job._

1. Launch the mail app from CLI
   > `mail`
1. View the entire inbox of mail
   > `cat /var/mail/$USER`
1. To delete all mail messages
   > `: > /var/mail/$USER`<br />
   > Or
   > ```
   > d *
   > q
   > ```


&nbsp;

&nbsp;
