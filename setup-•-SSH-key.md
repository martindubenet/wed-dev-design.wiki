The best secure protocol to access git sources from cloud services sutch as **[GitHub](https://github.com/)**, **[GitLab](https://about.gitlab.com/)** or **[Atlassian BitBucket](https://bitbucket.org/)** is using an **SSH key**.

> _An SSH key is an access credential in the SSH protocol. Its function is similar to that of user names and (_a very complex_) passwords, but the keys are primarily used for automated processes and for implementing single sign-on by system administrators and power users._
>
> _Source:_ https://www.ssh.com/ssh/key.

## Where are my SSH keys ?

    C:\Users\VOTRE_USERNAME\.ssh

### Can't find that folder !?

> _First make sur that you have the access rights to view **System files**._

If you don't have an « .ssh » folder on your workstation, here the Bash Terminal command lines to create it:

    cd Users/YOUR_USERNAME/
    mkdir .rss

Then, next steps would be:

1. Use an app to **generate a public key** file in your `\.rss\` folder.
2. Open the public key with a text editor and **copy the content** of your local _public key_ and **paste it** within your online cloub service's Account Settings.


# Bitbucket

1. BitBucket expect a file named `id_rsa.pub` as this : `C:\Users\VOTRE_USERNAME\.ssh\id_rsa.pub`.
2. Login your BitBucket account, go to **Profile > Settings > SSH Keys**. Click on **Add a new key**, give it a name according to your workstation like « office pc », paste the content of your key then save it.