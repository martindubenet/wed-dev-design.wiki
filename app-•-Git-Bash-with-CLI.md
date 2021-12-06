| _Advance Bash terminal knowledge here:_ [Bash Terminal coding tricks](https://github.com/martindubenet/wed-dev/wiki/code-%E2%80%A2-Bash-Terminal) |
| :---: |

# Git Bash

**Git Bash** app is installed by default when you install the [Git app](/martindubenet/wed-dev-design/wiki/app-•-Git) globally on your workstation.

### Git For Windows (MINGW64)

![Git For Windows logo](https://i.imgur.com/uInamlF.png)<br>
> _MinGW-w64 is an open source Linux Terminal (_Bash_) emulator for Windows PC_



It is a free BASH emulator that allow you to run Git from command lines just like the "git" command in LINUX and UNIX environments (Mac OS) Terminal. There for I'll use the term "_Bash Terminal_" when refering to Git Bash. 

* https://mingw-w64.org/

Both of those Git solutions will install *Git Bash* by default:

* https://git-scm.com/download/win
* https://git-for-windows.github.io/

## Git Bash configurations

### Automate rebase to prevent _git merge commits_ mistakes

This force Git to automatically execute a set of « `stash`, `pull` then `stash pop` » everytime you run a `git pull` command. [Read more](https://www.viget.com/articles/only-you-can-prevent-git-merge-commits/).

1. Enter the following command line in your Terminal to edit your local _gitconfig_ file: `git config branch.master.rebase true`
1. Once executed, check to make sure that your local gitconfig contains the following two lines:
```
[branch]
    autosetuprebase = always
```

### Windows Bash Terminal « `LF` » vs « `CRLF` » warning message

The following command line fix the line ending character `¶` issue:

```
git config --global core.autocrlf false
```

> Read more about this issue: _[Resolving Git line ending issues in WSL (resulting in many modified files)](https://code.visualstudio.com/docs/remote/troubleshooting#_resolving-git-line-ending-issues-in-wsl-resulting-in-many-modified-files)_.

### Configure Git user name and email

1. Look for the « **.gitconfig** » file at the root of your Windows Username.
   * `~/.gitconfig`
   * Windows: `/c/Users/<UserName>/.gitconfig`
1. If you have any, create the file
   * `touch .gitconfig`
1. Entrer your new user name and email:
   * `git config --global user.name ` MyName
   * `git config --global user.email ` MyName@exemple.com
1. Enter your **GitHub** profil:
   * `git config --global github.user ` MyUserName
   * `git config --global github.token ` MyUserToken

### Add custom Alias for my Git commands

> _Main reason to create these alias is, by experience, the confusion between_ `git pull` _and_ `git push` _command lines when using the_ [**arrow up**] _button to navigate within your previous command lines._

1. **Via the Terminal** by copy/pasting the lines below (the last two are optional).
   1. `git config --global alias.get pull`
   1. `git config --global alias.chc checkout`
   1. `git config --global alias.ss status`
   1. `git config --global alias.logg "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"`
   1. `git config --global alias.type 'cat-file -t'`
   1. `git config --global alias.dump 'cat-file -p'`

## Useful command lines

### Undo local change

> https://docs.gitlab.com/ee/topics/git/numerous_undo_possibilities_in_git/#undo-local-changes

| command line | description |
| --- | --- |
| `git clone --filter=blob:none`&nbsp;_url..._ | [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)_the initial git clone will download all reachable commits and trees, and only download the blobs for commits when you do a git checkout. This includes the first checkout inside the git clone operation._ [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/) |
| `git stash` | Discard all local changes, but save them for possible re-use later by running `git stash pop` command line. |
| `git checkout -- <file>` | Discarding local changes (permanently) to a specific file. |
| `git reset --hard` | Discard ALL local changes to ALL files permanently. |

### Got a conflict « Merge branch » message!?

> _Message_<br>
> `Please enter a commit message to explain why this merge is necessary`<br>
> `especially if it merges an updated upstream into a topic branch.`

This is not a Git error message, it's the editor as git uses your default editor. To solve this:

1. Press « **i** »
1. Write your merge message
1. Press « **Esc** »
1. Write « `:wq` »
1. Press « **Enter** »


## Customize Git Bash app style

### Windows PC

#### Rename the app window

1. `C:\Program Files\Git\etc\profile.d\`
2. Launch your code editor **_run as administrator_**.
3. Open **git-prompt.sh** with your code editor.
4. Follow this tutorial « [_How To Customize The Git For Windows Bash Shell Prompt_ by Alan Barber](https://alanbarber.com/post/how-to-customize-the-git-for-windows-bash-shell-prompt/) »


***

![ConEmu](https://pbs.twimg.com/profile_images/555161156306751488/Jn2TFnel_400x400.png)

# ConEmu

Group multiple Bash terminal windows as TABs within a single app

* https://conemu.github.io/

### To view multiple GitBash Terminals [within one split-screen](https://conemu.github.io/en/SplitScreen.html):

1. Do the shortcut [WIndows] + [Shift] + [W]
1. Select from the « _New console split_ » dialog options.

![View multiple GitBash Terminals within one split screens view](https://i.imgur.com/z2hVvM6.png)

