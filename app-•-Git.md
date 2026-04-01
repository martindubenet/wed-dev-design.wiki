&#91;&nbsp; _Git apps_  &nbsp;&#93;&#91;&nbsp; [[Git via Terminal (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Git-via-Terminal-CLI)  &nbsp;&#93;&#91;&nbsp; [Terminal command lines (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Terminal-command-lines-(CLI))  &nbsp;&#93;&#91;&nbsp; [Setup Terminal shell](/martindubenet/wed-dev-design/wiki/setup-%E2%80%A2-Terminal-shell-—-Bash-vs-Zsh)  &nbsp;&#93;

# [![Git logo](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Git-logo.svg/120px-Git-logo.svg.png)<br />git-scm.com](https://git-scm.com/)

> #### « Bash »
> Depending on the OS the **_Git Bash_** term refers to one of the applications included by default with the [_**GitForWindows**_ installer](/martindubenet/wed-dev-design/wiki/app-%E2%80%A2-Git#git-for-windows-mingw-w64), or the optional **Bash shell** for Linux Terminal used on macOS that was **privously** the default shell. Since macOS Catalina the [default shell is now **Zsh**](/martindubenet/wed-dev-design/wiki/setup-%E2%80%A2-Terminal-shell#zsh-vs-bash).


&nbsp;

##  macOS users

### Brew option

Make sure you have the `brew` IDE installed. If not read [how to install Homebrew](/martindubenet/wed-dev-design/wiki/workstation-⚙%EF%B8%8F-macOS-#3-homebrew).

1. Look for Homebrew version
   > ```zsh
   > brew -v
   > ```
1. Install git via Brew
   > ```zsh
   > brew install git
   > ```

### Xcode option

You can either install the full **Xcode IDE** available on « [developer.apple.com/xcode](https://developer.apple.com/xcode/) » or, if you want to save space on your drive, install only the lighter **Xcode _Command Line Tool_**. Note that Xcode CMT should have been installed by the Homebrew installer script.

Check if you have **Xcode CMT** installed. If not, read this doc to [install (or update) it](/martindubenet/wed-dev-design/wiki/workstation-⚙%EF%B8%8F-macOS-#2-xcode).
> ```zsh
> xcode-select --version
> ```



&nbsp;

## 🪟 Windows OS users

### [Git For Windows (MinGW-w64)](https://gitforwindows.org/)

[**MinGW64** app](https://mingw-w64.org/) is an open source Linux Terminal emulator for Windows PC. It allows you to run Git with Bash command lines (CLI) just like the Terminal from macOS.

Using « _Git for Windows_ » is a bit confusing because from the Windows Start menu the _MinGW64_ application is named **_Git Bash_**.

#### Customize Git Bash (MinGW64)

1. Launch your [Visual Studio Code](/martindubenet/wed-dev-design/wiki/app-•-Visual-Studio-Code) by selecting « **_Run as administrator_** » from the Windows Start menu,
1. **Reformat the application**
   1. VS Code ➥ Open file ➥ Browse to `C:\Program Files\Git\etc\profile.d\` ➥ **`git-prompt.sh`**,
   1. To **rename the app windows** from « _MingGM64_ » to « _Git Bash Prompt — Git for Windows_ » you can edit the line number 12 « `PS1='\[\033]0;$TITLEPREFIX:$PWD\007\]'` » by replacing « ~`$TITLEPREFIX:$PWD\007\]`~ » with « `Git Bash Prompt — Git for Windows\007` »,
   1. To **reduce the green string** displaying your user name and host info, edit line number 15 « PS1="$PS1"'\u@\h ' » by removing « ~`\u`~ ».
   1. To **remove the purple « `MINGW64` »** you need to comment the following two lines numbers 16 and 17:
      > ```bash
      > # PS1="$PS1"'\[\033[35m\]'       # change to purple
      > # PS1="$PS1"'$MSYSTEM '          # show MSYSTEM
      > ```
      ↳ Above tutorial reference: « [_How To Customize The Git For Windows Bash Shell Prompt_](https://alanbarber.com/post/how-to-customize-the-git-for-windows-bash-shell-prompt/) » by Alan Barber.
   1. Save.
1. **Add custom alias to CLI**
   1. Launch your code editor (VS Code) by selecting **_run as administrator_** from the Windows Start menu,
   1. VS Code ➥ Open file ➥ Browse to `C:\Program Files\Git\etc\profile.d\` ➥ **`aliases.sh`**,
   1. Paste this alias example and add as many as you wish.
      > ```bash
      > alias cdp='cd /c/Project/'
      > ```
   1. Save.
1. **Preferences for _Git Bash Prompt_ (_MingGM64_)**
   1. Launch your code editor (VS Code) by selecting **_run as administrator_** from the Windows Start menu,
   1. VS Code ➥ Open file ➥ Browse to `C:\Users\` ➥ Open your own username repository ➥ Look for this hidden file « **`.minttyrc`** »,
   1. Paste the following styles:
      > ```bash
      > Font=Consolas
      > FontHeight=16
      > windowpadding=0,0,0,40
      > ```
1. **Customize your Bash preferences**
   > _User and Host values are displayed as a green string at every new command line within Git Bash. That string can be reformat to please your eyes._
   1. Launch your code editor (VS Code) by selecting **_run as administrator_** from the Windows Start menu,
   1. VS Code ➥ Open file ➥ Browse to `C:\Users\` ➥ Open your own username repository ➥ Look for this hidden file « **`.bashrc`** »,
   1. If you don't have this file, create a blank one using CLI `cd ~/ && touch .bashrc`,
   1. Open it with VS Code and paste the following one line. This will generate a white space after the white dollar sign.
      > ```bash
      > PS1="$PS1 "
      > ```
   1. Save.
1. **Close all** 3 files and VS Code itself.





### [ConEmu](https://conemu.github.io/) _for Windows OS_

Group multiple Bash terminal windows as TABs within a single app

#### To view multiple GitBash Terminals [within one split-screen](https://conemu.github.io/en/SplitScreen.html):

1. Do the shortcut [WIndows] + [Shift] + [W]
1. Select from the « _New console split_ » dialog options.

![View multiple GitBash Terminals within one split screens view](https://i.imgur.com/z2hVvM6.png)


&nbsp;

## Set default merge and diff toll for Git

Using git config file we can [set Visual Studio Code (VSCode) as the default tool](https://code.visualstudio.com/docs/getstarted/tips-and-tricks#_set-vs-code-as-default-merge-tool)

&nbsp;

## SSH key
> _Read my document regarding [setting up my SSH key](/martindubenet/wed-dev-design/wiki/setup-•-SSH-key-via-CLI-in-Terminal)._



&nbsp;

## Git server providers

| provider | pros/cons
| --- | ---
| [**BitBucket.org**](https://bitbucket.org/) | Part of the Atlassian ecosy$tem.
| [**GitLab.com**](https://gitlab.com/) | the only one listed here with a **_FREE_ PRIVATE** git repository.
| [**GitHub.com**](https://github.com/) | Now own by Microsoft. **_Free_ only public git repositories**. ~You have to pay 7$/month for~ (_now free_) access to private repositories.
| [**Azure DevOps**](https://azure.microsoft.com/en-us/services/devops/) | Microsoft cloud

> _Need to set-up an **SSH key**!? [Follow my tutorial](https://github.com/martindubenet/wed-dev/wiki/setup-%E2%80%A2-SSH-key)_


&nbsp;

## Git configurations 

### `~/.gitconfig` file

* Windows: `/c/Users/<UserName>/.gitconfig`
* macOS: `/Volumes/Macintosh HD/Users/<UserName>/.gitconfig`

1. Look for the « **.gitconfig** » file at the root of your OS <UserName>
   * `cd ~/ && find .gitconfig`
1. If you have any, create the file
   * `touch .gitconfig`

#### 📄 _Where is located my Git.exe on my computer?_

To know where your `git.exe` is located on your workstation type this in your **Bash terminal**:

> _Launching a file in [VS Code](/martindubenet/wed-dev-design/wiki/app-•-Visual-Studio-Code) from the command line requires Linux terminal (Mac) users to first [install the `code` CLI](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line)._

* Look for it:
   * Linux terminal ( macOS)
      * `cd ~/ && ls -la`
   * 🪟 Windows OS
      * `explorer .`
* Edit it in VS Code from command line:
   * `cd ~/ && code .gitconfig`

> **If you get `command not found: code`**<br />_[From VS Code](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line), open the Command Palette (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>) and find and select «`Shell Command: Install 'code' command in PATH command`»._

#### 👤 User name and email

Get the git config info:
```bash
git config user.name
git config user.email
```

Set-up your new user name and email:
```bash
git config --global user.name {{MyName}}
git config --global user.email {{MyName@exemple.com}}
```

Set-up your **GitHub** user and token:
```bash
git config --global github.user {{MyUserName}}
git config --global github.token {{MyUserToken}}
```


&nbsp;

### Automate rebase to prevent _git merge commits_ mistakes

This force Git to automatically execute a set of « `stash`, `pull` then `stash pop` » everytime you run a `git pull` command. [[+]](https://www.viget.com/articles/only-you-can-prevent-git-merge-commits/).

1. Enter the following command line in your Terminal to edit your local _gitconfig_ file:
   1. Globally on your workstation
      ```zsh
      git config --global branch.master.rebase true
      ```
   1. In your project directory
      ```zsh
      git checkout 
      git config branch.master.rebase true
      ```
2. Once executed, check to make sure that both your local and project `.gitconfig` contains the following two lines:
   ```
   [branch]
       autosetuprebase = always
   ```

&nbsp;

### Fix Windows «`LF`» vs «`CRLF`» warning message

The following command line fix the line ending character `¶` issue:
```bash
git config --global core.autocrlf false
```
> _Read more about this issue: «[Resolving Git line ending issues in WSL (resulting in many modified files)](https://code.visualstudio.com/docs/remote/troubleshooting#_resolving-git-line-ending-issues-in-wsl-resulting-in-many-modified-files)»_


&nbsp;

### Custom macOS terminal aliases



### Custom Git `global alias`

Very useful for repetitive Git command lines.

**Via the Terminal**, copy/pasting the code lines below (_the last two are optional_).

1. git **br**
   > `git config --global alias.br branch`
1. git **get**
   > _By experience it gets very confusing between_ `git pull` _and_ `git push` _command lines when using the_ [**arrow up**] _button to navigate within your previous command lines._<br/>
   > `git config --global alias.get pull`
1. git **ss**
   > `git config --global alias.ss status`
1. git **logg**
   > _Display logs as graph for a visual and faster comprehension._<br/>
   > `git config --global alias.logg "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"`
1. git **swb**
   > `git config --global alias.sw switch`


Check if everything is properly saved
```
cd ~/ && code .gitconfig
```

> _See how to [customize Zsh Terminal prompt](/martindubenet/wed-dev-design/wiki/setup-%E2%80%A2-Zsh-Terminal#customize-your-terminal)_


&nbsp;

## Git ignore (`.gitignore`)

### Prevent conflicts in CSS files

> _Projects that rely on Sass (`.scss`) stylesheets should NOT track the compiled CSS files in the projects sources on DEV servers. Otherwise you get conflicts overtime a developer edit a stylesheet. Instead a script should be execute on the server when running the «Build» to compile the latest `.scss` files to `.css`._

```bash
# Sass will get compiled to CSS on the server
*.css
```

### For  macOS

> _Based on [gitignore by _Sourabh Bajaj_](https://sourabhbajaj.com/mac-setup/Git/gitignore.html)_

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

### Clone the repository : Sync local VS remote

You can sync an existing local repository to GitHub server or vice-versa but in any case GitHub recommend to first create the new repository online from the GitHub.com.

> #### ⚠ `Warning : REMOTE HOST IDENTIFICATION HAS CHANGED!`
> If you get a warning message that reads like « _remote host identification has changed_ » it is because GitHub updated his host keys. To avoid manually verifying GitHub hosts update the file « `~/.ssh/known_hosts` » on your workstation by adding the latest key entries listed as a code block in [GitHub's SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) documentation. 
>
> 1. Update  your **known SSH hosts**,
>    * Open within Terminal via Nano/Pico : `nano ~/.ssh/known_hosts`
>    * Open in VS CODE : `code ~/.ssh/known_hosts`
> 1. You may already have key lines from other git repository providers then github.com, that is fine. <kbd>Search</kbd> for listed key lines that **starts with** « `github.com ssh-` » or « `github.com ecdsa-` ».
>    1. If you find some, <kbd>Cut</kbd> and <kbd>Paste</kbd> those lines (and only them) in a side note as back-up.
> 1. <kbd>Copy</kbd> latest ssh host key entries listed as a _code block_ in « [_GitHub's SSH key fingerprints_](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) » documentation,
> 1. Back to your « `known_hosts` » file editer, <kbd>paste</kbd> the content from GitHub's _code block_ as new lines below the ones you want to keep,
>    * If editing via Nano/Pico, _Exit_ (<kbd>Ctrl</kbd>+<kbd>X</kbd>) then choose _Save_ (<kbd>Y</kbd>).
>    * If editing from VS CODE, <kbd>Save</kbd>.
> 1. Back to your Terminal repeat the last git command line that you were trying to do (`clone` or `fetch`) when you first got the warning message.
>
> It should now execute as expected, without warning abour remote host identification.

#### From _Github server_ to PC

If the directory already exist on the server, [clone the GitHub repository using the command line](https://help.github.com/articles/cloning-a-repository/).

1. Copy the line «`git remote add origin ….git`» within your Terminal.
1. `git push -u origin master`

#### From PC to _Github server_

If you already created the (_new_) directory on your station, [add your existing project (_directory_) to GitHub using the command line](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/).

1. Open Terminal from within your project’s repository.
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
3. [Migrating to Git](https://www.atlassian.com/git/tutorials/migrating-overview)
4. Advanced Tips : [merge/rebase](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)  —  [reset/checkout/revert](https://www.atlassian.com/git/tutorials/resetting-checking-out-and-reverting)  —  [log](https://www.atlassian.com/git/tutorials/git-log)  —  [hooks](https://www.atlassian.com/git/tutorials/git-hooks)  —  [refs/reflog](https://www.atlassian.com/git/tutorials/refs-and-the-reflog)  —  [lfs](https://www.atlassian.com/git/tutorials/git-lfs)  —  [gc](https://www.atlassian.com/git/tutorials/git-gc)  —  [prune](https://www.atlassian.com/git/tutorials/git-prune)  —  [bash](https://www.atlassian.com/git/tutorials/git-bash)  —  [dotfiles](https://www.atlassian.com/git/tutorials/dotfiles)  —  [cherry pick](https://www.atlassian.com/git/tutorials/cherry-pick)