![Git For Windows logo](https://gitforwindows.org/img/gwindows_logo.png)

# Git Bash (MINGW64) : Linux Terminal on Windows PC

> _**Git Bash** app is installed by default when you install Git globally on your workstation.

It is a free BASH emulator that allow you to run Git from command lines just like the "git" command in LINUX and UNIX environments (Mac OS) Terminal. There for I'll use the term "_Bash Terminal_" when refering to Git Bash. 

* https://mingw-w64.org/

Both of those Git solutions will install *Git Bash* by default:

* https://git-scm.com/download/win
* https://git-for-windows.github.io/

## Git Bash configurations

### « `LF` » vs « `CRLF` » message: Fix the line ending character `¶` on Windows OS

    $ git config --global core.autocrlf false

### Add custom Alias for my Git commands

Look for the .gitconfig file at the root of your Windows Username

* `~/.gitconfig`
* Windows: `/c/Users/<UserName>/.gitconfig`

If you have any, create the file

    touch .gitconfig

**Via the Terminal**

    git config --global alias.chc checkout
    git config --global alias.get pull
    git config --global alias.ss status
    git config --global alias.save stash
    git config --global alias.saved stash pop
    git config --global alias.csaved stash clear
    git config --global alias.logg "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"
    git config --global alias.type 'cat-file -t'
    git config --global alias.dump 'cat-file -p'

**-OR- by editing the global _git config_ file on workstation located at the root of my User profil**



***

![ConEmu](https://pbs.twimg.com/profile_images/555161156306751488/Jn2TFnel_400x400.png)

# ConEmu

Group multiple Bash terminal windows as TABs within a single app

* https://conemu.github.io/
  * [SplitScreen options in « _Create new console_ » dialog](https://conemu.github.io/en/SplitScreen.html)

