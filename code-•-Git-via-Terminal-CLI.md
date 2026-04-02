&#91;&nbsp; [Git apps](/martindubenet/wed-dev-design/wiki/app-•-Git)  &nbsp;&#93;&#91;&nbsp;  _Git via Terminal (CLI)_  &nbsp;&#93;&#91;&nbsp; [Terminal command lines (CLI)](/martindubenet/wed-dev-design/wiki/code-•-Terminal-command-lines-(CLI))  &nbsp;&#93;&#91;&nbsp; [Setup Terminal shell](/martindubenet/wed-dev-design/wiki/setup-%E2%80%A2-Terminal-shell-—-Bash-vs-Zsh)  &nbsp;&#93;

# Git via Terminal (CLI)

> #### CLI
> _**C**ommand **L**ine **I**nterface_, refers to the Linux Terminal application on macOS.
> #### Github CLI
> An addon for Terminal to allow usage of the SSO used to **authenticate at Github.com** login but from within Terminal command lines.
> 1. Install via Homebrew: `brew install gh`,
> 1. Then set it up via the command line `gh auth setup-git` ([more instructions](https://cli.github.com/manual/gh_auth_setup-git))
> #### Bash
> Depending on the OS the «**_Git Bash_**» term refers to one of the applications included by default with the [_**GitForWindows**_ installer](/martindubenet/wed-dev-design/wiki/app-%E2%80%A2-Git#git-for-windows-mingw-w64), or the optional «**Bash shell**» for Linux Terminal used on macOS that was **privously** the default shell before macOS Terminals. Since macOS Catalina the [default shell is now **Zsh**](/martindubenet/wed-dev-design/wiki/setup-%E2%80%A2-Terminal-shell#zsh-vs-bash).


&nbsp;

## Git command lines

| Git | Description
| :--- | :---
| `git clone --filter=blob:none`&nbsp;_url..._ | [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)_the initial git clone will download all reachable commits and trees, and only download the blobs for commits when you do a git checkout. This includes the first checkout inside the git clone operation._ [...](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)
| `git stash` | Discard all local changes, but save them for possible re-use later by running `git stash pop` command line.
| `git checkout -- {{FILE.EXT}}` | Discarding local changes (**_permanently_**) to a specific file by replacing it with the latest version from the `origin` (sources server).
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

Edit and save your modifications (to GitHub).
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

### Rebase branch
Updating to the latest version of `master` branch **within** my local `CHECKEDOUT_LOCAL_BRANCH`:
1. `git switch master`
1. `git pull`
1. `git switch CHECKEDOUT_LOCAL_BRANCH`
1. `git rebase master`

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

### Renamed an existing branch

#### Local branch

Rename a local branch that does not exist yet on the remote (`origin`) server.
```
git branch -m {{OLD_BRANCH_NAME}} {{NEW_BRANCH_NAME}}
```
> « `-m` » _is the abbreviation of « **M**anagement »_

#### Remote branch

If you get the following error message when trying to `git pull` a renamed branch.
> ```
> Your configuration specifies to merge with the ref '{{OBSOLETE_BRANCH_NAME}}'
> from the remote, but no such ref was fetched.
> ```
> — reference on [stackoverflow](https://stackoverflow.com/questions/36984371/your-configuration-specifies-to-merge-with-the-branch-name-from-the-remote-bu#answer-48100062)

1. `git checkout {{OLD_BRANCH_NAME}}`
1. `git branch -m {{OLD_BRANCH_NAME}} {{NEW_BRANCH_NAME}}`
1. `git checkout {{NEW_BRANCH_NAME}}`
1. `git branch --unset-upstream`
1. `git branch --set-upstream-to=origin/{{NEW_BRANCH_NAME}}`
1. `git pull`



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

## Revert to previous version

### Undo commits (_documentation from Microsoft_)

1. [_Revert a branch to a prior state_](https://learn.microsoft.com/en-us/azure/devops/repos/git/undo?view=azure-devops&tabs=git-command-line#revert-a-branch-to-a-prior-state)
1. [_Undo the changes made by a shared commit_](https://learn.microsoft.com/en-us/azure/devops/repos/git/undo?view=azure-devops&tabs=git-command-line#undo-the-changes-made-by-a-shared-commit)


### To revert to a specific commit SHA key or Hash (#) number

1. Position yourself in the proper branch
   > `git fetch`
   > `git switch [YOUR_BRANCH]`
1. Get the latest version of the branch
   > `git pull`
1. Get the 7 digits Hash number from the logs (`ba177fc` in this example).
   > `git log`
1. Reset the index and working tree to the desired tree. Ensure you have no uncommitted changes that you want to keep
   > `git reset --hard ba177fc`
   * **OR** _Move the branch pointer back to the previous HEAD_ : `git reset --soft "HEAD@{1}"`
1. Make that old version new
   > `git commit -m 'Revert to ba177fc'`
1. Push it



&nbsp;

## Tips & Ticks

### How To Write Proper Git Commit Messages

* https://medium.com/@steveamaza/how-to-write-a-proper-git-commit-message-e028865e5791
