### Check your Ubuntu version




&nbsp;

# Local hosted development

We have two common

&nbsp;

## Apache server

| Start | End
| :--- | :---
| Terminal `systemctl status apache2` | <kbd>Ctrl</kbd>+<kbd>C</kbd>

1. Open **Terminal**
   > <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>T</kbd>
1. Update Package List
   > `sudo apt update`
1. Install Apache
   > `sudo apt install apache2`
1. Adjust Firewall (if UFW is active)
   * Check the status of UFW
      > `sudo ufw status`
   * If it is _**active**_ you'll need to allow HTTP traffic. Copy/Paste this command line in Terminal
      > `sudo ufw allow 'Apache'`
1. Verify Apache Status
   > `sudo systemctl status apache2`
1. Test Your Local Server in your browser
   > http://localhost or http://127.0.0.1
1. You should see the **_Apache Ubuntu Default Page_**, which confirms that your local server is running.

## Set your local root directory

The default web root directory for Apache on Ubuntu is `/var/www/html`. This is where you'll place your website files.

* Change Directory to your local root
   > `cd /var/www/html`

### Permissions

When working in `/var/www/html`, you may encounter permission issues. It's common to change the ownership of this directory to your user to avoid using `sudo` for every file operation. For example, to change ownership to your user (replace your_username with your actual username in the following command line):
> `sudo chown -R your_username:your_username /var/www/html`

&nbsp;

## Nginx web server

Nginx (pronounced "engine-x") is a high-performance web server that's often preferred for its efficiency and ability to handle many concurrent connections.

&nbsp;

&nbsp;
