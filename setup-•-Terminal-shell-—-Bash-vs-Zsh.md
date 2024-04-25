&#91;&nbsp; [Git apps](/martindubenet/wed-dev-design/wiki/app-•-Git)  &nbsp;&#93;&#91;&nbsp;  [Git via Terminal (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Git-via-Terminal-CLI) &nbsp;&#93;&#91;&nbsp; [Terminal command lines (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Terminal-command-lines-(CLI))  &nbsp;&#93;&#91;&nbsp; _Setup Terminal shell_  &nbsp;&#93;

# Setup Terminal shell

> #### _Zsh VS Bash Mac_
> _Since **macOS Catalina**, Apple is now using **Zsh** as the default shell. Zsh is only the default shell on newly created user accounts, so any existing accounts you have on an upgraded Mac will still use Bash by default unless you change it. Each user account has its own default shell preference._
>
> _Note that Zsh shell is **not on Windows!**_
>
> _Read about [Bash VS Zsh shell](https://sunlightmedia.org/bash-vs-zsh/) or here from [Apple Support](https://support.apple.com/kb/HT208050)_

#### Shell command lines

| Command | Description |
| :--- | :--- |
| `echo $SHELL` | Know what shell is active
| `chsh -s /bin/bash` | Switch **to Bash** terminal shell
| `chsh -s /bin/zsh` | Switch **to Zsh** terminal shell
| `which zsh` | Validate that you have **Zsh** intalled

Follow this link to know [more Terminal common command lines]().

&nbsp;

## Customize your Terminal

### [Customize MacOS Terminal](https://www.maketecheasier.com/customize-mac-terminal/)

By default Terminal displays «`$USERNAME@hostname ~ % `» (<kbd>%n@%m %c %# </kbd>) as a prefix to every command line. This repetitive string can get quite long and create noise when reading the Terminal.

As explained in this [unix.stackexchange comment](https://unix.stackexchange.com/questions/645156/how-to-change-the-terminal-user-name-on-macos#answer-645174) we can edit the « `~/.zshrc` » file to add a customized **prompt** line by choosing from available [Prompt expansions](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html).

#### Customize your **Zsh** config file

These 3 command lines will redirects to your Username's root directory and creates the config file.
> ```zsh
> cd ~/ && touch .zshrc
> ```
Open that config file in your _VS Code_ editor.
> ```zsh
> code ~/.zshrc
> ```  

#### Change the displayed command line prefix
The following prompt [login info](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html#Login-information) followed by 2 different [shell states](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html#Shell-state) will print a shorter «`$USERNAME ~ % `» whithout your your macOs’s ~~`HostName`~~.
> ```zsh
> PROMPT="%n %c %# "
> ```

#### Add color to the command line prefix
Edit the the above prompt expansions by wrapping it within a [visual effect](https://zsh.sourceforge.io/Doc/Release/Prompt-Expansion.html#Visual-effects): (1) uppercase `%F` to **_Start_** a foreground (text) color declaration, (2) **_Apply_** the `{cyan}` color then (3) lowercase `%f` to **_Close_** the color declaration.
> ```zsh
> PROMPT="%F{cyan}%n %c %# %f"
> ```

> _See how to [configurate Git shortcuts with alias](/martindubenet/wed-dev-design/wiki/app-%E2%80%A2-Git#custom-git-global-alias)_


#### Custom shortcuts via Terminal alias
In order to speed-up changing directory to the root of my git repositories:
> ```zsh
> alias cdwww="cd ~/Projects/www"
> ```

#### Reload Zsh Terminal
Reload the shell profile with your saved configuration [[+]](https://osxdaily.com/2016/06/07/reload-bash_profile-zsh-profiles-command-line/)
> ```zsh
> source ~/.zshrc
> ```

### Customize Bash Terminal from [_Git For Windows_](/martindubenet/wed-dev-design/wiki/app-%E2%80%A2-Git#git-for-windows-mingw-w64)

Pour personnaliser la chaîne de charactère verte qui s'affiche dans Git Bash, vous pouvez ajouter des informations spécifiques à votre invite de commande dans le fichier `~/.bashrc`. Voici comment procéder :

1. Ouvrez le fichier `~/.bashrc` dans un éditeur de texte de votre choix (par exemple, `nano`, `vim`, ou `gedit`).
1. Ajoutez la personnalisation souhaitée à la variable `PS1`. La variable `PS1` contrôle l'apparence de l'invite de commande. Voici quelques exemples de personnalisation que vous pouvez utiliser :
   1. Pour afficher une version épurée de la string des nouvelles lignes de commande :
      ```bash
      # Manage how the new (command) line is displayed
      PS1="$PS1 "
      ```
   1. Pour afficher votre nom d'utilisateur et le nom de l'hôte (machine) :
      ```bash
      # Manage how the new (command) line is displayed
      PS1="\u@\h $ "
      ```
      Cela affichera quelque chose comme `votre_nom@définition_du_nom_de_votre_machine $`.
   1. Pour afficher uniquement le nom de l'hôte (machine) :
      ```bash
      # Manage how the new (command) line is displayed
      PS1="\h $ "
      ```
      Cela affichera quelque chose comme `définition_du_nom_de_votre_machine $`.
   1. Pour afficher un symbole personnalisé (par exemple, une flèche) :
      ```bash
      # Manage how the new (command) line is displayed
      PS1="❯ "
      ```
      Cela affichera simplement `❯ `.
1. Pour créer des shortcuts de vos lignes de commandes usuelles :
   > _Puisqu'il s'agit d'un **Terminal Linux** c'est la même syntaxe ici que pour macOS seul le path vers le driver « <kbd>C:/</kbd> » change pour `/c/`._
   ```bash
   # Custom shortcuts
   alias cdgit="cd /c/Projects"
   alias cdwww="cd /c/Projects/www"
   ```
1. Une fois que vous avez ajouté la personnalisation souhaitée, enregistrez le fichier `~/.bashrc`.
1. Pour appliquer les modifications, exécutez la commande suivante dans votre terminal :
    ```bash
    source ~/.bashrc
    ```

Maintenant, lorsque vous ouvrirez un nouveau terminal Git Bash (sur Windows), l'invite de commande sera personnalisée selon vos préférences ! N'hésitez pas à ajuster la variable `PS1` en fonction de vos besoins.


&nbsp;

## Terminal text editors

> [_Nano_ and _Vim_ on macOS](https://support.apple.com/en-ca/guide/terminal/apdb02f1133-25af-4c65-8976-159609f99817/mac)

1. **Nano**, now replaced by **Pico**, a simple command-line editor. It’s a good introduction to using a command-line editor because it includes easy-to-follow on-screen help.<br/>Paste this line in your browser to launch `pico` (or `nino` on older version) _General Commands Manual_ in your Terminal app:
   * [`x-man-page://nano`](x-man-page://nano)
1. **Vim** is a vi-compatible text editor. It has many powerful enhancements for moving around, searching, and editing documents. Basic editing is simple to learn, and there’s additional functionality to explore. You can access most of the functionality by using keystroke combinations that trigger certain behavior. vim, or the editor it’s modeled after, vi, is found in most UNIX-based operating systems.<br/>Paste this line in your browser to launch `vim` _General Commands Manual_ in your Terminal app:
   * [`x-man-page://vim`](x-man-page://vim)


&nbsp;

## Use ChatGTP within your Terminal

1. First get your (free) ChatGPT API key from your OpenAi account,
1. [Install **ShellGpt** on your workstation](https://medium.com/@tech_18484/how-to-run-chatgpt-using-shellgpt-from-the-terminal-51e686a9a111)
   > Note that in the linked tutorial the author named the app in _lowercases_ « shellgpt » VS me in _PascalCases_.
1. Run **ShellGpt**
   >```zsh
   > source ShellGpt/bin/activate
   > ```
1. Ounce started, enter your query within the double quotes using this syntax ([Read more on GitHub](https://github.com/TheR1D/shell_gpt#usage))
   >```zsh
   > sgpt ""
   > ```
   For [shell commands](https://github.com/TheR1D/shell_gpt#shell-commands)
   >```zsh
   > sgpt -s ""
   > ```
   For [generating code](https://github.com/TheR1D/shell_gpt#generating-code)
   >```zsh
   > sgpt --code ""
   > ```