# Inkscape

https://www.inkscape.org/

Inkscape natively supports opening or importing many different formats, such as `.svg`, `.svgz` (gzipped SVG), `.pdf`, `.eps`, and `.ai` (Adobe Illustrator) formats. And, as of version 0.91, Inkscape can import `.cdr` (CorelDraw) and `.vsd` (Visio) natively.


## Tips & Tricks

### Enable Snap to Grid

Click the shoe-horse magnet <kbd>🧲</kbd> icon located in the Right area of the top control bar.

### Set viewport dimensions

> <kbd>Menu</kbd> ➥ <kbd>Edit</kbd> : <kbd>Document properties</kbd> ➥ <kbd>Display</kbd> ➥ <kbd>Viewbox</kbd>
>
> ![Viewport](https://i.ibb.co/7N1vBc9z/Ink-Scape-Document-properties-Display-Viewbox-750x510.png)


1. ### <mark>⚠ Warning!</mark> InkScape does NOT export as EPS
   >    Contrary to what the app’s « _Save As EPS_ » option let you believe InkScape does NOT export as real PostScript. Instead it generates a compressed bitmap as a flatten layer that is saved with the extension «<kbd>.eps</kbd>» which is kinda dum if you ask me.<br/>
   > [If you want to EXPORT AS EPS follow this tutorial](https://blog.linuxgrrl.com/2013/08/12/how-to-produce-vector-eps-with-cmyk-color-using-free-software/).
   > _This will require you to install the [Scribus app](https://www.scribus.net/downloads/)._
1. ### <mark>⚠ Warning!</mark> Install fonts for ALL users
   > On Windows PC, InkScape requires that new fonts (from **Google Fonts** or others) needs to be install using the <kbd>Install for all users</kbd> option from the right-clicked contextual menu.
   >
   > ![Install Google Fonts for all users is required by InkScape](https://i.imgur.com/kRgePxw.png)

### Apply shadow to an object

1. Select your object using the <kbd>Select (S)</kbd>, 1st tool in the left sidebar.
1. From the top menu and select <kbd>Filters</kbd> ➥ <kbd>Filter Gallery</kbd>,
1. From the **«Filter Gallery»** dialog, scroll down to <kbd>Shadows and Glows</kbd> ➥ <kbd>Drop Shadow</kbd>.
1. This now opens a second dialog for **«Drop Shadow»**.
   1. Check the `✅ Live Preview` option that appears in the lower-left so you can see your changes right away.
   1. In the **Options** tab adjust the `Blur radius`, `Horizontal offset`, `Vertical offset` and select the `Shadow type`.
   1. In the 2nd tab **Blur color** adjust color to fit your design.
1. Click <kbd>Apply</kbd> <mark>only ounce</mark> in the **«Drop Shadow»** dialog (because it adds up), then close the this dialog and the other **«Filter Gallery»** dialog.


&nbsp;

## Preferences

* Tools
   * Text Tool
      * Font Sample : `ÀgçQÉèGPQqoO01234679$\?.;/()`
* Interface
   * Theming
      * Font scale: `110%` (on 4K screens)
   * Toolbars
      * icon size: `125%` (on 4K screens)
      * Snap controls bar: <kbd>🔘 Advanced</kbd>
   * Color Selector
      * Visible color pickers: ✅ <kbd>RGB</kbd>, <kbd>CMYK</kbd>, <kbd>OKHSL</kbd>.
   * Grids
      * Line color when zooming out : <kbd>🔘 Major grid line color</kbd>
      * Default grid settings
         * Rectangular Grid : <kbd>✅ Show dots instead of lines</kbd>
* Spellcheck : <kbd>✅ Ignore words in ALL CAPITALS</kbd>

&nbsp;

## Required plugin

### [SVGO-inkscape](/juanfran/svgo-inkscape)

The default Inkscape SVG files require a lot of inkscape metadata for edition purposes since SVG is the default file extension at inkscape. Using SVGO we can remove a lot of redundant and useless information such as editor metadata, comments, hidden elements, default or non-optimal values and other stuff that can be safely removed or converted without affecting SVG rendering result.

#### [SVGO](/svg/svgo) 

**SVG Optimizer** is a Nodejs-based tool for optimizing SVG vector graphics files.

**Useful parameters** : https://github.com/svg/svgo#what-it-can-do
* cleanupAttrs
* removeComments
* removeUselessDefs
* removeEmptyContainers
* removeViewBox --OR-- ~removeDimensions~
* convertColors
* prefixIds
* removeDimensions --OR-- ~removeViewBox~
* addClassesToSVGElement
* removeOffCanvasPaths

## Other useful plugins

https://inkscape.org/gallery/=extension/

1. [Isometric projection converter](https://inkscape.org/~jdhoek/%E2%98%85isometric-projection-converter)
2. [Barcode Extension](https://inkscape.org/~doctormo/%E2%98%85barcode-extension-from-inkscape-092)
3. [Mirror](https://inkscape.org/~jeko/%E2%98%85mirror)