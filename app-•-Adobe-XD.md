## Components design

Components are comment modules that are reused within your document. But they offer the advantage of also been usable from other documents via your shared **Adobe CC Libray**. This advantage makes _Components_ the feature to use **for building [Design Systems](https://github.com/martindubenet/wed-dev/wiki/solution-%E2%80%A2-Atomic-Design-and-Patern-Sytems)**.

> _Youtube tutorial released on May 2019 on how to_ [use **Components** within Adobe XD](https://www.youtube.com/watch?v=PCICHoZDxhM).

1. Select by layer -OR- select elements with the mouse,
1. **_Group_ them** `[Ctrl]+[G]`,
1. In the **_Layers_ view** `[Ctrl]+[Y]`, double click on the new Group and rename it,
1. From the same selected folder **_Make Component_** `[Ctrl]+[K]`,
1. Now if you switch to the **_Libraries_ view** `[Ctrl]+[Shift]+[Y]`, this new component is listed under « _Components_ ».

### Useful ressources for [Design Systems](https://github.com/martindubenet/wed-dev/wiki/solution-%E2%80%A2-Atomic-Design-and-Patern-Sytems)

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

<p>&nbsp;</p>

## Plugins

> For XD to know your plugin exists, you'll need to put it in a certain folder on your computer and give it a name. On this page, you can learn where plugins are stored on your machine.
> * Windows : `C:\Users\%USERNAME%\AppData\Local\Packages\Adobe.CC.XD_adky2gkssdxte\LocalState\`
> * Mac OS : `~/Library/Application\ Support/Adobe/Adobe\ XD/`

1. [Calendar](https://www.paolobiagini.com/plugins-for-adobe-xd/#Calendar)
1. [Data Populator](https://www.datapopulator.com/adobe-xd/)
1. [Grids Plus](https://sugarsweetapps.com/grids-plus/)
1. [Google Sheets Plugin](https://googlesheetsforadobexd.impekable.com/)
1. [Maps generator](https://github.com/boopeshmahendran/AdobeXD-maps/)
1. [Stark](https://xd.adobe.com/landing/plugin-download/en/desktop.html?pluginId=6cbf275e) : Color contrast checker.
1. [UI Faces](https://uifaces.co/adobe-xd-plugin)
1. [VizzyCharts](https://www.vizzycharts.com/)

<p>&nbsp;</p>

## Tips and tricks

### Resizing or Editing SVG image within Adobe XD

![Editing SVG image within Adobe XD](https://i.imgur.com/vRfkj3b.png)

1. Select the parent layer.
1. Enable « LOCK ASPECT » option.
1. Desable the « RESPONSIVE RESIZE » option.

# Known bugs and get around tricks

### Resolve issue with « [~Adobe XD not launching on Windows 10~](https://forums.adobe.com/thread/2283870) »

> _This bug is fixed since late 2019_
>
> `#1.` Uninstall XD; ➥ `#2.` Quit Creative Cloud Desktop; ➥ `#3.` Go in Windows Task manager app and kill all related processes; ➥ `#4.` Delete temp files by going to _**run**_ `(Win+r)`, then `%temp%`; ➥ `#5.` Delete the folder « **Adobe XD** » from  `C:\Program Files\Common Files\Adobe`; ➥ `#6.` Restart computer; ➥ `#7.` Install XD.
>
> https://helpx.adobe.com/creative-cloud/kb/cc-cleaner-tool-installation-problems.html