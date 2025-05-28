### Check your Windows version

1. <kbd>[⊞ Windows logo key]+[R]</kbd>,
1. type « `winver` »,
1. Select <kbd>[OK]</kbd>


&nbsp;

# Tips and Tricks

&nbsp;

## Setting for commun users

### Add Apps to run at Start-up

* [Change which apps run automatically at startup in Windows 10](https://support.microsoft.com/en-us/help/4026268/windows-10-change-startup-apps)

#### Step 1 : Go to your _Startup_ folder

```
C:\Users\YOUR_USER_NAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
```

#### Step 2 : Find the `*.exe` file location

From there two options available depending if your application was installed via the « Microsoft Store's **INSTALL** » button or a traditional local executable installer file (_.exe_). The main difference being that with the later it is more easy to find the `*.exe` file using the following method to find:

> _Windows Start_ menu ➥ Right-click the app ➥ _More_ ➥ **_Open file location_**

If you don't see the « _Open file location_ », try the follwing methods:

> _Windows Start_ menu ➥ Click/Select the app then do a **Drag&Drop** ➥ « Programs\Startup » folder from step #1

-Or-

> _Windows Start_ menu ➥ Right-click the app ➥ _Create a shortcut_ ➥ **Drag&Drop** the shortcut to ➥ « Programs\Startup » folder from step #1

#### Step 3 : Create a Shortcut then _Drag&Drop_

_Drag&Drop_ it in your opened **Startup** repository.

### Enable _Super Admin_ access rights

> _https://www.maketecheasier.com/activate-super-administrator-account-windows/_

1. From the Start Menu enter `CMD` so you see the **Comand Prompt**, Right-Clic and choose « Run as administrator ».
1. Once the command prompt has been opened, enter the following command `Net user "Administrator" /active:yes` then press the Enter.
1. Once you are done playing with the super administrator account, it is always a good idea to disable it: `Net user "Administrator" /active:no`.

### Change _Input Language_ or _Keyboard Layout_ using keyboard shortcut in Windows 10

1. Windows **Start**.
1. **Settings**.
1. **Time & Language**.
1. In the left sidebar, go to **Language**.
1. In the upper right _Related setting_, choose **Spelling, typing & keyboard settings**.
1. Scroll down to _More Keyboard settings_ and click on the link **Advanced keyboard settings**.
1. Clink on the link **Language bar options**.
1. In the (2nd) **tab _Advanced Ket Settings_**,
1. Click the button **Change Key Sequence**.
1. Choose your preferred shortcut sequence.

### Folder View Options

1. Open a FILE EXPLORER window.
1. Look for the VIEW tab, last on right of the other FILE EXPLORER MENU.
1. From the FOLDER OPTION window, go to the 2nd tab, also named VIEW.
1. From the Advanced settings:
1. Under _Hiddeen files and folders_, ✅ choose _**Show hidden files, folders and drivers**_
1. ❌ Uncheck _**Hide extensions for known file types**_
1. ✅ Check _**Expand to open folder**_

### _Sleep Modes_ management

* ⚙ _System Settings_ ➥ _Define power buttons and define password protection_ ➥ When I close the lid : **Sleep**.

### Screenshuts and screencast capture

Windows native application « _**Snipping Tool**_ » (« _Outils de capture d'écran_ » en français) is perfect for vidéo snapshots. 

⚠ It won't capture your microphone's audio unless you enable it in your app's _Settings_.

### Split fullscreen mode for multitasking

1. ⚙ _System Settings_ ➥ _System_ ➥ _Multi-tasking_ : Switch it Enable.
2. Either mouse hover the Full/Minimize toggle icon in the application top bartool to select your desired view. Or grab & drag an application window to the side of the viewport,
3. Choose the second application the fill the gap,
4. Position the cursor of the mouse on the two apps divider to adjust the width.

### Rename multiple files from within Windows Explorer

1. Select the files to rename,
1. Press <mark><kbd>[F2]</kbd></mark> : _This will edit one of the selected items_,
1. Set the new name to apply then click <kbd>[Enter]</kbd>,
1. All the files will get renamed with an added number `(#)` at the end to prevent confilicts.



&nbsp;

## Settings for Developers

#### Enable Linux subsystem on Windows 10

> ##### [Windows Subsystem for Linux Installation Guide for Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10)<br>
> 1. Start **PowerShell as administrator**<br>
> 1. Copy/Paste this in it `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`

##### Other features from Linux within Windows 

1. [How to Enable the Linux Bash Shell in Windows 10](https://www.laptopmag.com/articles/use-bash-shell-windows-10) !! obsolete !!

##### My git repositories

````
cd c: && cd /c/wamp64/www/
````

#### Access « _Environment Variables_ »

1. From Windows Start menu, launch « CMD ».
2. Type the command line « `sysdm.cpl` » then press enter.
3. A modal window will pop-up.
4. Click on the tab « **Advance System Setting** ».
5. Click on the button « _Environment Variables_ » (_Variables d'environnement_).



&nbsp;

# Other Windows related informations

## Stability issues

* [Update drivers in **Windows 10**](https://support.microsoft.com/en-us/help/4028443/windows-10-update-drivers)
* [Toggle hidden files visibility in **Windows 11**](https://pureinfotech.com/show-hidden-files-windows-11-file-explorer/)


&nbsp;

## Microsoft Store

1. [Mouse Locator](https://www.microsoft.com/en-ca/p/mouse-locator/9n09pqjf082q)
1. [Pure Text](https://www.microsoft.com/en-ca/p/puretext/9pkjv6319qtl)
1. [Windows Scan](https://www.microsoft.com/store/productId/9WZDNCRFJ3PV)
1. [Wox launcher](https://github.com/Wox-launcher/Wox) : Fast task launcher (like Alfred) for Windows