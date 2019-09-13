# Download and install Git: 

* https://git-scm.com/downloads (this includes the _Git Bash_ app)

## Git configurations

### « `LF` » vs « `CRLF` » message: Fix the line ending character `¶` on Windows OS

    $ git config --global core.autocrlf false

### Add custom Alias for my Git commands

**Via Bash Terminal**

    $ git config --global alias.chc checkout
    $ git config --global alias.get pull
    $ git config --global alias.ss status
    $ git config --global alias.save stash
    $ git config --global alias.saved stash pop
    $ git config --global alias.csaved stash clear
    $ git config --global alias.logg "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"
    $ git config --global alias.type 'cat-file -t'
    $ git config --global alias.dump 'cat-file -p'

**Or by editing the global _git config_ file on workstation located at the root of my User profil**

* `~/.gitconfig`
* Windows: `/c/Users/<UserName>/.gitconfig`

![Git For Windows logo](https://gitforwindows.org/img/gwindows_logo.png)

# Git Bash (MINGW64) : Linux Terminal on Windows PC

_**Git Bash**_ is a free application developped by GitHub as part of the [Git For Windows application](https://git-for-windows.github.io/). It is a BASH emulator that allow you to run Git from command lines just like the "git" command in LINUX and UNIX environments (Mac OS) Terminal. There for I'll use the term "_Bash Terminal_" when refering to Git Bash.

* https://mingw-w64.org/

Both of those Git solutions will install *Git Bash* by default:
* https://git-scm.com/download/win
* https://git-for-windows.github.io/

### Group multiple terminal windows as TABs within a single app

![ConEmu](https://pbs.twimg.com/profile_images/555161156306751488/Jn2TFnel_400x400.png)

* https://conemu.github.io/
  * [SplitScreen options in « _Create new console_ » dialog](https://conemu.github.io/en/SplitScreen.html)

## Where is my Git

To know where your `git.exe` is located on your workstation type this:

    cd / && pwd -W


***

![Git logo](https://gitforwindows.org/img/git_logo.png)

# Git app set-up for GitHub

**Mac OS users**, first you need to install Appel's **Xcode** on your station. It's weird since you will probably not use it but buy installing this app you enable some king of obscure modification that will allow Git to work properly.
<https://developer.apple.com/xcode/>

### Config your Git using Terminal

1. [First time Git set-up](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
2. [Cache your GitHub password in Git](https://help.github.com/articles/caching-your-github-password-in-git/)

### Sync local VS remote repositories

Sync with one of our existing repositories, or go and create a new one (online from the GitHub.com).

* If the project already exist on the server, [clone the GitHub repository using the command line](https://help.github.com/articles/cloning-a-repository/).
* If you created the new project on your station, [add your project (directory) to the server using the command lines](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/).

### Commit to GitHub

Chronological steps to manage files (when everything goes OK)

    $ git stash
    $ git pull -r origin master
    $ git stash pop
    $ git status
    $ git add .
    $ git commit -m 'ton commentaire'
    $ git push -u origin master
    $ git log

# Git tutorials

1. Getting started
    1. https://www.atlassian.com/git/tutorials/setting-up-a-repository
    2. https://www.atlassian.com/git/tutorials/saving-changes
    3. https://www.atlassian.com/git/tutorials/inspecting-a-repository
    4. https://www.atlassian.com/git/tutorials/undoing-changes
    5. https://www.atlassian.com/git/tutorials/rewriting-history
2. Collaborating
    1. https://www.atlassian.com/git/tutorials/syncing
    2. https://www.atlassian.com/git/tutorials/making-a-pull-request
    3. https://www.atlassian.com/git/tutorials/using-branches
    4. https://www.atlassian.com/git/tutorials/comparing-workflows
3. Migrating to Git
4. Advanced Tips
    1. https://www.atlassian.com/git/tutorials/merging-vs-rebasing
    2. https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting
    3. https://www.atlassian.com/git/tutorials/git-log
    4. https://www.atlassian.com/git/tutorials/git-hooks
    5. https://www.atlassian.com/git/tutorials/refs-and-the-reflog
    6. https://www.atlassian.com/git/tutorials/git-lfs
    7. https://www.atlassian.com/git/tutorials/git-gc
    8. https://www.atlassian.com/git/tutorials/git-prune
    9. https://www.atlassian.com/git/tutorials/git-bash
    10. https://www.atlassian.com/git/tutorials/dotfiles
    11. https://www.atlassian.com/git/tutorials/cherry-pick
