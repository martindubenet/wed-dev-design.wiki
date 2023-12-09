&#91;&nbsp; [Git apps](/martindubenet/wed-dev-design/wiki/app-•-Git)  &nbsp;&#93;&#91;&nbsp;  [Git Bash with CLI](/martindubenet/wed-dev-design/wiki/code-•-Git-Bash-with-CLI) &nbsp;&#93;&#91;&nbsp; [Terminal command lines (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Terminal-command-lines-(CLI))  &nbsp;&#93;&#91;&nbsp; _Setup Zsh Terminal_  &nbsp;&#93;

# Setup Zsh Terminal

> _Since macOS Catalina, Apple is now using **Zsh** as the default shell. Zsh is only the default shell on newly created user accounts, so any existing accounts you have on an upgraded Mac will still use Bash by default unless you change it. Each user account has its own default shell preference._
>
> _Read about [Bash VS Zsh shell](https://sunlightmedia.org/bash-vs-zsh/) or here from [Apple Support](https://support.apple.com/kb/HT208050)_


Know what shell is active :
```bash
echo $SHELL
```

Toggle Terminal shell from Terminal :
```bash
# Switch to Bash
chsh -s /bin/bash

# Switch to Zsh
chsh -s /bin/zsh
```

----

| Command | Description |
| :--- | :--- |
| `cd /Volumes/Your_External_Drive` | The « _Volumes_ » is required to change directory to other then the « _Macintosh HD_ » root drive. |
| `pwd` | Show the full path from root |
| `which zsh` | Validate that you have **Zsh*** intalled |

&nbsp;

## [Customize your Terminal](https://www.maketecheasier.com/customize-mac-terminal/)

### Add color

1. Go to the Zsh setting file
   ```bash
   ~/.zshrc
   ```
1. Edit the file by adding this line at the end. Doing so will make the default command color `{cyan}`.
   ```bash
   ## Coloring my prompt `maketecheasier.com/customize-mac-terminal/`
   PROMPT="%F{cyan}%n %1~ %# %f"
   ```