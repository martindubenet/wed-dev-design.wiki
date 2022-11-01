&#91;&nbsp; [Git apps](/martindubenet/wed-dev-design/wiki/app-•-Git)  &nbsp;&#93;&#91;&nbsp;  _Git Bash with CLI_ &nbsp;&#93;&#91;&nbsp; [Terminal command lines (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Terminal-command-lines-(CLI))  &nbsp;&#93;

# Git Bash with CLI

* «**CLI**» : _Command Line Interface_
* **Git Bash** app is installed by default when you install the [Git app](/martindubenet/wed-dev-design/wiki/app-•-Git) globally on your workstation.


&nbsp;

## Git command lines

| Git | Description
| :--- | :---
| `git clone --filter=blob:none`&nbsp;_url..._ | [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)_the initial git clone will download all reachable commits and trees, and only download the blobs for commits when you do a git checkout. This includes the first checkout inside the git clone operation._ [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)
| `git stash` | Discard all local changes, but save them for possible re-use later by running `git stash pop` command line.
| `git checkout -- <file>` | Discarding local changes (**_permanently_**) to a specific file by replacing it with the latest version from the `origin` (sources server).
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
git fetch
git branch
git checkout {{BRANCH}}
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


## [Branch](https://www.atlassian.com/git/tutorials/using-branches)

### Fetch first!
Fetching makes git retrieve logs from all branches and commits without pulling the files. Just the informations so git is aware of other branches.

> **Best practice :** Fetch before manipulating branches. It stops you from creating duplicates.
```bash
git fetch
```

New local branch
```bash
# List your existing local branch
git branch

# Create a new branch and switch to it
git switch -c {{MY_NEW_LOCAL_BRANCH}}
```

Look for remote branches
```bash
git fetch origin

# List remote branches available for checkout
git branch -a
```

Checkout a new local branch
```bash
git fetch
git checkout -b {{MY_NEW_LOCAL_BRANCH}}
```

### Pull a remote branch that does NOT exist on local
```bash
git fetch
git checkout -b {{LOCAL_BRANCH}} origin/{{REMOTE_BRANCH}}
```

### Merging branches
The following scenario is merging `OTHER_REMOTE_BRANCH` **within** my local `CHECKEDOUT_LOCAL_BRANCH`:
```bash
git merge {{CHECKEDOUT_LOCAL_BRANCH}} origin/{{OTHER_REMOTE_BRANCH}}
```

#### _Merge branch_ commit message!?

> ```
> Please enter a commit message to explain why this merge is necessary,
> especially if it merges an updated upstream into a topic branch.
> ```

The above message is **NOT a Git error** message, it’s the editor as git uses your default editor within the Terminal. To proceed simply follow these steps:

1. Press <kbd>I</kbd> key (for _Insert_)
1. Write your merge message
1. Press <kbd>esc</kbd> key (_Escape_)
1. Type «`:wq`» (for _Write &amp; Quit_)
1. Then press <kbd>⏎ Return</kbd> key (_Enter_)

### Push your new branch

Do this if the current branch has no upstream branch

```bash
git push --set-upstream origin {{MY_NEW_LOCAL_BRANCH}}
```

### Delete a local branch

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

&nbsp;

## Conflicts

### Conflict within files
Search for those chains of _angle brackets_ characters to find conflict comments:
```html
<<<<<<< HEAD
…
>>>>>>>
```

### Got a conflict after `stash pop`

This king of situation ends up with a « `both modified: …` » message from git.
If you just want to discard local modifications and replace it with the online origin: 
```bash
git checkout HEAD -- …
```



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

**Via the Terminal** by copy/pasting the lines below (the last two are optional).

1. `git config --global alias.get pull`
1. `git config --global alias.jump switch $1 && git branch`
1. `git config --global alias.ss status`
1. `git config --global alias.bss branch && git status`
1. `git config --global alias.logg "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"`
1. _Less relevant_
   1. `git config --global alias.type 'cat-file -t'`
   1. `git config --global alias.dump 'cat-file -p'`