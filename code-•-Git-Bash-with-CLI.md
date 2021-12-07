&#91;&nbsp; [Git apps](/martindubenet/wed-dev-design/wiki/app-•-Git)  &nbsp;&#93;&#91;&nbsp; _Git Bash with CLI_  &nbsp;&#93;

# Git Bash with CLI

* «**CLI**» : _Command Line Interface_
* **Git Bash** app is installed by default when you install the [Git app](/martindubenet/wed-dev-design/wiki/app-•-Git) globally on your workstation.


&nbsp;

## Common command lines

| Bash | Description | CLI example
| :--- | :--- | :---
| `pwd` | The full path to your home directory
| `~/` | Root of the active user | `cd ~/Sites/`
| `&&` | « AND » : _Combine two command on one line._ | `cd c: && cd /c/`
| `cd` | « Change Directory&#160;»&#160;: _Moving to a different driver or folder._ | Win: `cd /c/`<br>Mac: `cd /Volumes/Macintosh HD/`
| `echo "String" >> file.txt` | Adds the « _String_ » as content within the file | `echo "# Hello World` >> example.md
| `mkdir`| « Make Directory&#160;»&#160;: _Creating a new folder_. | `mkdir NewFolder`
| `mv` | « [Move](https://www.macworld.com/article/2080814/master-the-command-line-copying-and-moving-files.html)&#160;» one or multiple files or folders. Allowing to rename at the same time. | `mv ~/Desktop/NewFile.txt /Volumes/USB Drive/AnyFolder`
| `touch` | Creating a new file | `touch NewFile.txt`
| `[Ctrl]+[Z]` | Stop the running command. |
| `[Ctrl]+[L]` | Clear the terminal viewport. |

| Git | Description
| :--- | :---
| `git clone --filter=blob:none`&nbsp;_url..._ | [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)_the initial git clone will download all reachable commits and trees, and only download the blobs for commits when you do a git checkout. This includes the first checkout inside the git clone operation._ [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)
| `git stash` | Discard all local changes, but save them for possible re-use later by running `git stash pop` command line.
| `git checkout -- <file>` | Discarding local changes (permanently) to a specific file.
| `git reset --hard` | Discard ALL local changes to ALL files permanently.

> _Many **UNDO** possibilities are available for local changes. [_Read this doc from GitLab to learn them_](https://docs.gitlab.com/ee/topics/git/numerous_undo_possibilities_in_git/#undo-local-changes) in Git._



&nbsp;

## Git flow

![git flow](https://i.imgur.com/U8UrVIM.png)


### Initialise Git in my project
```bash
cd MY_PROJECT
git init
```

### Get the sources
> _Chronological steps to manage files (when everything goes OK)_

```bash
git clone …
git checkout …
```

Edit and save your modifications.
```bash
git stash
git pull -r origin master
git stash pop
git status
git add -f .
git commit -m 'my comment here'
git push -u origin master
git log
```


### [Branch](https://www.atlassian.com/git/tutorials/using-branches)

Fetching retrieve logs from all branches and commits without pulling the files. Just the informations.<br>
**Best practice :** Fetch before manipulating branches. It stops you from creating duplicates.
```bash
git fetch
```

Switch to a new local branch
```bash
git fetch
git switch -c <MY_NEW_BRANCH>
```

Checkout a new local branch
```bash
git fetch
git checkout -b <MY_NEW_BRANCH>
```

#### Pull a remote branch that does NOT exist on local
```bash
git fetch
git checkout -b LOCAL_BRANCH origin/REMOTE_BRANCH
```

#### Merging two branches
The following scenario is merging `otherBranch` **within** my local `checkedOutBranch`:
```bash
git merge checkedOutBranch otherBranch
```

#### Delete a local branch
1. Switch to an other branch,
1. Then delete the branch
   * `--delete`: Soft delete a merged branch
   * `-D`: Hard delete
```bash
git branch --delete <EXISTING_LOCAL_BRANCH>
```
```bash
git branch -D <EXISTING_LOCAL_BRANCH>
```



### Conflicts

#### Conflict within files
Search for those chains of _angle brackets_ characters to find conflict comments:
```html
<<<<<<< HEAD
…
>>>>>>>
```

#### Got a conflict «_Merge branch_» message!?
> _Message_<br>
> `Please enter a commit message to explain why this merge is necessary`<br>
> `especially if it merges an updated upstream into a topic branch.`

This is not a Git error message, it's the editor as git uses your default editor. To solve this:

1. Press « **i** »
1. Write your merge message
1. Press « **Esc** »
1. Write « `:wq` »
1. Press « **Enter** »



&nbsp;

## Tips & Ticks

### How To Write Proper Git Commit Messages

* https://medium.com/@steveamaza/how-to-write-a-proper-git-commit-message-e028865e5791


### Automate rebase to prevent _git merge commits_ mistakes

This force Git to automatically execute a set of « `stash`, `pull` then `stash pop` » everytime you run a `git pull` command. [Read more](https://www.viget.com/articles/only-you-can-prevent-git-merge-commits/).

1. Enter the following command line in your Terminal to edit your local _gitconfig_ file: 
```bash
git config branch.master.rebase true
```
2. Once executed, check to make sure that your local gitconfig contains the following two lines:
```
[branch]
    autosetuprebase = always
```

### Fix Windows «`LF`» vs «`CRLF`» warning message

The following command line fix the line ending character `¶` issue:
```bash
git config --global core.autocrlf false
```
> _Read more about this issue: «[Resolving Git line ending issues in WSL (resulting in many modified files)](https://code.visualstudio.com/docs/remote/troubleshooting#_resolving-git-line-ending-issues-in-wsl-resulting-in-many-modified-files)»_


### Add custom Alias for my Git commands

> _Main reason to create these alias is, by experience, the confusion between_ `git pull` _and_ `git push` _command lines when using the_ [**arrow up**] _button to navigate within your previous command lines._

1. **Via the Terminal** by copy/pasting the lines below (the last two are optional).
   1. `git config --global alias.get pull`
   1. `git config --global alias.chc checkout`
   1. `git config --global alias.ss status`
   1. `git config --global alias.logg "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"`
   1. `git config --global alias.type 'cat-file -t'`
   1. `git config --global alias.dump 'cat-file -p'`