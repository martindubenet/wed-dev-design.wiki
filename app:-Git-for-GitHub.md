# Git app set-up for GitHub

**Mac OS users**, first you need to install Appel's **Xcode** on your station. It's weird since you will probably not use it but buy installing this app you enable some king of obscure modification that will allow Git to work properly.
<https://developer.apple.com/xcode/>

### Download and install Git: 

* <https://git-scm.com/downloads>

### Config your Git using Terminal

1. [First time Git set-up](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
2. [Cache your GitHub password in Git](https://help.github.com/articles/caching-your-github-password-in-git/)

### Sync local VS remote repositories

Sync with one of our existing repositories, or go and create a new one (online from the GitHub.com).

* If the project already exist on the server, [clone the GitHub repository using the command line](https://help.github.com/articles/cloning-a-repository/).
* If you created the new project on your station, [add your project (directory) to the server using the command lines](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/).

### Commit to GitHub

Chronological steps to manage files (when everything goes OK)

    $ git pull -r origin master
    $ git stash pop
    $ git status
    $ git add .
    $ git commit -m 'ton commentaire'
    $ git push -u origin master
    $ git log