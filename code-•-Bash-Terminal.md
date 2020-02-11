## Reminder

| Command | Description | Example |
| --- | --- | --- |
| `&&` | « AND » : _Combine two command on one line._ | `cd c: && cd /c/wamp64/www/` |
| `cd` | Change Directory&#160;: _Moving to a different driver or folder._ | `cd c:`|
| `mkdir`| Make Directory&#160;: _Creating a new folder_. | `mkdir NewFolder` |
| `touch` | Creating a new file | `touch NewFile.txt` |

### Useful sequence of commands

(1) Make a new folder, (2) move to that new folder, (3) create a new file in it.

```
mkdir NewFolder && cd NewFolder && touch NewFile.txt
```