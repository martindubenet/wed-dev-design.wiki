The best secure protocol to access git sources from cloud services sutch as **[GitHub](https://github.com/)**, **[GitLab](https://about.gitlab.com/)** or **[Atlassian BitBucket](https://bitbucket.org/)** is using an **SSH key**.

> _An SSH key is an access credential in the SSH protocol. Its function is similar to that of user names and (_a very complex_) passwords, but the keys are primarily used for automated processes and for implementing single sign-on by system administrators and power users._
>
> _Source:_ https://www.ssh.com/ssh/key.

## Where are my SSH keys ?

```
C:\Users\YOUR_USERNAME\.ssh
```

![SSH key file : Privale file VS Public « id_rsa.pub »](https://i.imgur.com/BCZG0QG.png)

### Can't find that folder !?

First make sur that you have the access rights to view **System files**.

> _The **password is optional**. If you don't want to provide one simple click « <kbd>Enter</kbd> » when the command ask to provide one._

#### macOS
1. If you don't have an « .ssh » folder on your workstation, here's the Bash Terminal command lines to create it:
   > ```
   > cd ~/
   > mkdir .rss && cd .rss
   > ```
1. Generate the key
   > ```
   > ssh-keygen -o
   > ```
   > -OR-
   > ```
   > ssh-keygen -t rsa -b 2048 -C "<comment>"
   > ```

#### Windows

Then generate the two SSH required files « `id_rsa` » and « `id_rsa.pub` » using one of the two command lines : 

```
ssh-keygen -t ed25519 -C "account@email.com"
```




# How to use it

* Open the « **_`*.pub`_** » file with your prefered text editor and **copy** the content of the file.
   *  macOS : `~/.rss/id_rsa.pub`
   * Windows : `~/.rss/ls.pub`
* Go to your account settings, go to `Profile` > `Settings` > `SSH Keys`:
  * **BitBucket** : https://bitbucket.org/account/ > `Security / SSH keys`
  * **GitHub** : https://github.com/settings/keys
  * **GitLab** : https://gitlab.com/profile/keys/ > `Profile / Edit profile / SSH Keys`
* Click on « **_Add a new key_** », give it a name according to your workstation like « _office pc_ », then **paste** the content of your key then save it.
