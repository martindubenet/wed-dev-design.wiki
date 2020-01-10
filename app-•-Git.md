# Download and install Git: 

* https://git-scm.com/downloads (this includes the _Git Bash_ app)

> _**Mac OS users**, first you need to install Appel's **Xcode** on your station. It's weird since you will probably not use it but buy installing this app you enable some kind of obscure modification that will allow Git to work properly._
<https://developer.apple.com/xcode/>

## Git flow (_reminder_)

Chronological steps to manage files (_when everything goes OK_)

    $ git stash
    $ git pull -r origin master
    $ git stash pop
    $ git status
    $ git add .
    $ git commit -m 'my comment here'
    $ git push -u origin master
    $ git log

## Git configurations

### Add custom Alias for my Git commands

**Via [Bash Terminal](/martindubenet/wed-dev/wiki/app-•-Git-Bash)**

    $ git config --global alias.chc checkout
    $ git config --global alias.get pull
    $ git config --global alias.ss status
    $ git config --global alias.save stash
    $ git config --global alias.saved stash pop
    $ git config --global alias.csaved stash clear
    $ git config --global alias.logg "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"
    $ git config --global alias.type 'cat-file -t'
    $ git config --global alias.dump 'cat-file -p'

**-OR- by editing the global _git config_ file on workstation located at the root of my User profil**

* `~/.gitconfig`
* Windows: `/c/Users/<UserName>/.gitconfig`

### Where is located my Git.exe on my computer?

To know where your `git.exe` is located on your workstation type this:

    cd / && pwd -W

***

![Git logo](https://gitforwindows.org/img/git_logo.png)

## Git set-up (_by GitHub_)

### Config your Git using [Terminal](/martindubenet/wed-dev/wiki/app-•-Git-Bash)

1. [First time Git set-up](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
2. [Cache your GitHub password in Git](https://help.github.com/articles/caching-your-github-password-in-git/)

### Sync local VS remote repositories

Sync with one of our existing repositories, or go and create a new one (online from the GitHub.com).

* If the project already exist on the server, [clone the GitHub repository using the command line](https://help.github.com/articles/cloning-a-repository/).
* If you created the new project on your station, [add your project (directory) to the server using the command lines](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/).

## Git tutorials (_by Atlassian_)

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

***

# Tips & Ticks

* [How To Write Proper Git Commit Messages](https://medium.com/@steveamaza/how-to-write-a-proper-git-commit-message-e028865e5791)