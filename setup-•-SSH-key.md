The best secure protocol to access git sources from cloud services sutch as **[GitHub](https://github.com/)**, **[GitLab](https://about.gitlab.com/)** or **[Atlassian BitBucket](https://bitbucket.org/)** is using an **SSH key**.

> _An SSH key is an access credential in the SSH protocol. Its function is similar to that of user names and (_a very complex_) passwords, but the keys are primarily used for automated processes and for implementing single sign-on by system administrators and power users._
>
> _Source:_ https://www.ssh.com/ssh/key.

## Where are my SSH keys ?

    C:\Users\VOTRE_USERNAME\.ssh

### Can't find that folder !?

> _First make sur that you have the **_access rights to view_ System files**.

If you don't have an « .ssh » folder on your workstation, here the Bash Terminal command lines to create it:

    cd Users/YOUR_USERNAME/
    mkdir .rss

Then, next steps would be:

1. Use an app to generate a key file.
2. Copy/paste the content of your local public key in your online cloub service's profile setting to


# Bitbucket

BitBucket expect a file named `id_rsa.pub` as this : `C:\Users\VOTRE_USERNAME\.ssh\id_rsa.pub`