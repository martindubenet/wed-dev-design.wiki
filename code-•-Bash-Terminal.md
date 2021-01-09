## Reminder

| Command | Description | Example |
| --- | --- | --- |
| `cd` | Change Directory&#160;: _Moving to a different driver or folder._ | `cd /c/`|
| `~/` | Root of the active user | `cd ~/Sites/` |
| `&&` | « AND » : _Combine two command on one line._ | `cd c: && cd /c/wamp64/www/` |
| `mkdir`| Make Directory&#160;: _Creating a new folder_. | `mkdir NewFolder` |
| `touch` | Creating a new file | `touch NewFile.txt` |

| Description | Command in macOS | Same command in Windows |
| --- | --- | --- |
| Change disk | `cd /Volumes` |  `cd c:` |

### Useful sequence of commands

(1) Make a new folder, (2) move to that new folder, (3) create a new file in it.

```
mkdir NewFolder && cd NewFolder && touch NewFile.txt
```

Move to WAMP document root repository on Windows PC
```
cd c: && cd /c/wamp64/www/
```

## macOS

> _Newer versions of macOS default to using **zsh** instead of **bash**. To switch back to bash, simply open a Terminal, type the command_ `chsh -s /bin/bash` _then close and re-open the Terminal. Read more [about it here](https://support.apple.com/kb/HT208050)._

Move to my MAMP document root repository on my remote disk
```
cd /Volumes && cd RedT7/Projects/Web
```