![Git logo](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Git-logo.svg/320px-Git-logo.svg.png)

## Download and install Git: 

* https://git-scm.com/downloads (this includes the _Git Bash_ app)

#### 🍎 macOS users
> _First you need to install Appel's **Xcode** on your station. It's weird since you will probably not use it but buy installing this app you enable some kind of obscure modification that will allow Git to work properly:_ <https://developer.apple.com/xcode/>
>
> _Then copy/paste the following command line within the Terminal:_ `git --version`.<br>_**IF**, after installing Xcode, your git version ends with `(Apple Git-128)` then you'll need the following command line to manually set our path to the local git distro instead of the Apple one:_ `export PATH=/usr/local/bin:$PATH`.

#### SSH key
> _Read my document regarding [setting up my SSH key](/martindubenet/wed-dev/wiki/setup-•-SSH-key)._

## Git flow

![git flow](https://i.imgur.com/U8UrVIM.png)

### Git configurations
Ci-joint* `~/.gitconfig`
* Windows: `/c/Users/<UserName>/.gitconfig`
* macOS: `/Volumes/Macintosh HD/Users/<UserName>/.gitconfig`

#### _Where is located my Git.exe on my computer?_
To know where your `git.exe` is located on your workstation type this in your **Bash terminal**:
* Windows: `explorer .`
* macOS: `cd / && pwd -W`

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

#### Delete a local branch
1. Switch to an other branch,
1. Then delete the branch
```bash
// soft delete (for merged branch)
git branch --delete <EXISTING_LOCAL_BRANCH>
// hard delete
git branch -D <EXISTING_LOCAL_BRANCH>
```

### Git merge

The following scenario is merging `otherBranch` **within** my local `checkedOutBranch`:
```bash
git merge checkedOutBranch otherBranch
```

### Conflicts
Search for those chains of characters to find conflicts within files.
```html
<<<<<<< HEAD
…
>>>>>>>
```


&nbsp;

## Git server providers

provider | pros/cons
--- | ---
[**BitBucket.org**](https://bitbucket.org/) | Part of the Atlassian ecosy$tem.
[**GitLab.com**](https://gitlab.com/) | the only one listed here with a **_FREE_ PRIVATE** git repository.
[**GitHub.com**](https://github.com/) | Now own by Microsoft. **_Free_ only public git repositories**. ~You have to pay 7$/month for~ (_now free_) access to private repositories.
[**Azure DevOps**](https://azure.microsoft.com/en-us/services/devops/) | Microsoft cloud

> _Need to set-up an **SSH key**!? [Follow my tutorial](https://github.com/martindubenet/wed-dev/wiki/setup-%E2%80%A2-SSH-key)_


&nbsp;

## Tips & Ticks

* [How To Write Proper Git Commit Messages](https://medium.com/@steveamaza/how-to-write-a-proper-git-commit-message-e028865e5791)



&nbsp;

## Git ignore

### [.gitignore for macOS](https://sourabhbajaj.com/mac-setup/Git/gitignore.html)

```bash
# Folder view configuration files
.DS_Store
Desktop.ini

# Thumbnail cache files from macOS
._*
Thumbs.db

# Files that might appear on external disks
.Spotlight-V100
.Trashes

# Compiled Python files
*.pyc

# Compiled C++ files
*.out

# Application specific files
node_modules
.sass-cache

# Files that might appear in the root of a volume
.DocumentRevisions-V100
.fseventsd
.Spotlight-V100
.TemporaryItems
.Trashes
.VolumeIcon.icns
.com.apple.timemachine.donotpresent

# Directories potentially created on remote AFP share
.AppleDB
.AppleDesktop
Network Trash Folder
Temporary Items
.apdisk
```



&nbsp;

## GitHub set-up

### Config your Git using [Terminal](/martindubenet/wed-dev/wiki/app-•-Git-Bash)

1. [First time Git set-up](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
1. [Cache your GitHub password in Git](https://help.github.com/articles/caching-your-github-password-in-git/)

### Set the repository : Sync local VS remote

> _You can sync an existing repository to GitHub server or vice-versa but in any case GitHub recommend to first create the new repository online from the GitHub.com._
> 
> ![Create New Repository from Github menu](https://help.github.com/assets/images/help/repository/repo-create.png)

#### From _Github server_ to PC

If the directory already exist on the server, [clone the GitHub repository using the command line](https://help.github.com/articles/cloning-a-repository/).

1. Copy the line «`git remote add origin ….git`» within your Terminal.
1. `git push -u origin master`

#### From PC to _Github server_

If you already created the (_new_) directory on your station, [add your existing project (_directory_) to GitHub using the command line](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/).

1. Open Terminal from within your project's repository.
1. `git init`
1. Create a new `.gitignore` file at the root of the project.
1. `git commit -am 'start'`
1. `git add .`
1. `git commit -m 'initiate project'`
1. Go to your GitHub account : https://github.com/
1. Create your new repository **named EXACTLY according to your local repository**.
1. Once the repository is generated Github will give you a step-by-step instruction. Just copy the command line «`git remote add origin ….git`» and paste it in your Terminal.
1. `git push -u origin master`
1. _Done!_



&nbsp;

## Atlassian tutorial

Atlassian offers a very well documented complete tutorial :

1. [Getting started](https://www.atlassian.com/git/tutorials/setting-up-a-repository)
2. [Collaborating](https://www.atlassian.com/git/tutorials/syncing)
3. Migrating to Git
4. Advanced Tips
    * [merge — rebase](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
    * [reset — checkout — revert](https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting)
    * [log](https://www.atlassian.com/git/tutorials/git-log)
    * [hooks](https://www.atlassian.com/git/tutorials/git-hooks)
    * [refs — reflog](https://www.atlassian.com/git/tutorials/refs-and-the-reflog)
    * [lfs](https://www.atlassian.com/git/tutorials/git-lfs)
    * [gc](https://www.atlassian.com/git/tutorials/git-gc)
    * [prune](https://www.atlassian.com/git/tutorials/git-prune)
    * [bash](https://www.atlassian.com/git/tutorials/git-bash)
    * [dotfiles](https://www.atlassian.com/git/tutorials/dotfiles)
    * [cherry pick](https://www.atlassian.com/git/tutorials/cherry-pick)