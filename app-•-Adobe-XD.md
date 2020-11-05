# Useful links

1. Adobe Cloud Server Status : https://status.adobe.com/
1. Adobe XD **_Design System Packages_ (DSP)** :
   * [Design Systems with Creative Cloud Libraries](https://helpx.adobe.com/ca/xd/help/design-systems.html)
   * [Announcement of Adobe XD extensions for Visual Studio Code and Design System Packages (DSP)](https://vimeo.com/466431987)
1. Adobe XD plugins for [**Microsoft Visual Studio Code**](https://github.com/martindubenet/wed-dev/wiki/app-%E2%80%A2-Visual-Studio-Code) : 
   * [Adobe XD Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=Adobe.xd)
   * [**Design System Package (_DSP_)**](https://github.com/AdobeXD/design-system-package-dsp) on GitHub
      * [Bootstrap 5 DSP for the Adobe XD Extension for VS Code](https://foxbox.com/blog/adobe-xd-vs-code-bootstrap-dsp/)
1. Youtube [Adobe Creative Cloud : Adobe XD](https://www.youtube.com/user/AdobeCreativeCloud/search?query=adobe+xd)
1. [XdrResources.co](https://xdresources.co/)

### Plugins

> For XD to know your plugin exists, you'll need to put it in a certain folder on your computer and give it a name. On this page, you can learn where plugins are stored on your machine.
> * Windows : `C:\Users\%USERNAME%\AppData\Local\Packages\Adobe.CC.XD_adky2gkssdxte\LocalState\`
> * Mac OS : `~/Library/Application\ Support/Adobe/Adobe\ XD/`

1. [Grids Plus](https://sugarsweetapps.com/grids-plus/)
1. [Maps generator](https://github.com/boopeshmahendran/AdobeXD-maps/)
1. [VizzyCharts](https://www.vizzycharts.com/)

# Tips and tricks

### Components design

1. Shortcut : Windows `[Ctrl]`+`[K]`.
1. Youtube tutorial released on May 2019 on how to [use **Components** within Adobe XD](https://www.youtube.com/watch?v=PCICHoZDxhM).

### Resizing or Editing SVG image within Adobe XD

![Editing SVG image within Adobe XD](https://i.imgur.com/vRfkj3b.png)

1. Select the parent layer.
1. Enable « LOCK ASPECT » option.
1. Desable the « RESPONSIVE RESIZE » option.

# Known bugs and get around tricks

### Resolve issue with « [~Adobe XD not launching on Windows 10~](https://forums.adobe.com/thread/2283870) »

> _This bug is fixed since late 2019_

1. Uninstall XD.
1. Quit Creative Cloud Desktop
1. Go in Windows Task manager app and kill all related processes.
1. Delete temp files by going to _**run**_ `(Win+r)`, then `%temp%`
1. Delete the folder « **Adobe XD** » from  `C:\Program Files\Common Files\Adobe`
1. Restart computer.
1. Install XD.

https://helpx.adobe.com/creative-cloud/kb/cc-cleaner-tool-installation-problems.html