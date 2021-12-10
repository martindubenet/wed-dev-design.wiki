## Hidden shortcuts

1. `[Ctrl]+[J]` = Duplicate selected layer.
1. `[Ctrl]+[Alt]+[Shift]+[e]` = Merge all selected layers into one new layer.
1. `[Ctrl]+[Shift]+[F]` = Fade Smart Sharpen.


<p>&nbsp;</p>

## Plugins

### Dealing with the WebPShop (`*.webp`) file format

> _https://developers.google.com/speed/webp : WebP is a modern image format maintain by Google to provides superior lossless and lossy compression for images on the web._<br>

#### Install the plugin for Photoshop

1. Go to the [**WebPShop project on GitHub**](https://github.com/webmproject/WebPShop),
1. Download the file
   1. On Mac OSX:
      1. Download the `.zip` file
      1. Extract the `*.plugin` file from the .zip,
      1. Drag it in `/Applications/Adobe Photoshop 2022/Plug-ins/`,
   1. On Windows :
      1. Download the `*.8bi` file,
      1. Drag it in `C:\Program Files\Adobe\Adobe Photoshop 2022\Plug-ins\`,
1. Launch Photoshop.

> _Also available for front-end development on projects via [npm webp-converter](https://www.npmjs.com/package/webp-converter)._

&nbsp;

## My Preferences

### General Options

* ✅ &nbsp; Auto-Update Open File-based Documents
* ⬜ &nbsp; Auto show the Home Screen
* ✅ &nbsp; Use Legacy « New Document » Interface
* ⬜ &nbsp; Skip Transform when Placing
* ✅ &nbsp; Use Legacy Free Transform

* ⬜ &nbsp; Beep When Done
* ✅ &nbsp; Export Clipboard
* ✅ &nbsp; Resize Image During Place
* ✅ &nbsp; Always Create Smart Objects when Placing


* ✅ &nbsp; Preset Syncing

### Interface ➥ Options

* ✅ &nbsp; Show Channels in Color

### Workplace ➥ Options

* ✅ &nbsp; Open Documents as Tabs
* ✅ &nbsp; Enable Floating Document Windows Docking

### Tools

* ✅ &nbsp; Show Tooltips
* ⬜ &nbsp; Show Rich Tooltips
* ⬜ &nbsp; Zoom with Scroll Wheel

### File Handling ➥ Cloud Documents Local Working Directory

* Choose Directory : Select your **SSD external drive volume**

### Transparency & Gamut

* Choose a lighter grid color

### Units & Rulers

* Rulers + Types : Select **Pixels**

### Plugins

* ✅ &nbsp; Enable Developer Mode

### Actions (`.atn`)
* Windows: `C:\Users\`UserName`\AppData\Roaming\Adobe\Adobe Photoshop 2022\Presets\Actions`


&nbsp;

## Step-by-Step guide to solve irritants from predefined Preferences

### Error message «_Scratch disks are full_»

* Adobe recommandation to troubleshoot scratch disk issue:
   * https://helpx.adobe.com/photoshop/kb/troubleshoot-scratch-disk-is-full.html
   * https://community.adobe.com/t5/photoshop-ecosystem-discussions/p-photoshop-won-t-open-because-scratch-disks-are-full/m-p/8284758/page/5

### Stay with legacy settings

Go to menu Window > Shapes then click at the top right of the panel that opens and in the drop down menu choose ["Legacy Shapes and More"](https://community.adobe.com/t5/photoshop/where-s-the-old-shapes-gone-from-photoshop-arrows-icons-etc-now-we-have-boats-really/td-p/10717677?page=2)

#### Bring back `Arrows` within my list of **Shapes**.

Since version 2020 the default stack of Shapes has been replaced by « `Boats`, `Flowers`, `Leaf Trees` and `Wild Animals` ». To

### Disable layer selection on click

![Auto-select](https://i.stack.imgur.com/3Ms4U.png)

1. Select a layer and press the _(shortcut)_ `[V]` on your keyboard to get the « **_Move_** » tool.
1. From the « _Move_ » tool's Options Bar, above the artboard, [uncheck the "**_Auto-select_**" option](https://graphicdesign.stackexchange.com/questions/60570/how-to-select-a-layer-in-photoshop-by-clicking-on-layer-content).

### Stop « _Save For Web_ » tool to rename the files by adding hyphen

1. Open any file in Photoshop then do a « **_Save For Web_** » action.
1. From the « _Save For Web_ » window click on the **micro menu button** next to « _Preset_ ».
1. From this dropdown menu, choose the **« _Edit Output Settings_ » option** (last).
1. From the « _Output Settings_ » window, from the second (2nd) dropdown menu, select the **« _Saving Files_ » option**.
1. From the « _Filename Compatibility_ » options **UNcheck the « _Unix_ » option** (last checkbox on the right).

### Clear all « _Unsued Swatches_ »

1. Download an empty set of Swatches : Available from [Dodona's blog post here](https://dodona.wordpress.com/2008/11/17/how-do-i-clear-my-color-swatches-in-photoshop-cs3/)
1. Go to Photoshop, click the contextual (burger) menu from the right corner of the Swatches window.
1. From the contextual menu options, choose « **Replace Swatches...** ».
1. Load the « _No_Swatches.aco_ » file that you downloaded at step 1 (above).
1. This should clear all thw swatches and leave you with only the black color.

<p>&nbsp;</p>

## Tips and Tricks

For the **Fade Smart Sharpen** (`[Ctrl]+[Shift]+[F]`) option to be available you to use it immediately after applying a brush or filter. If you do anything else this option is disabled and appears as grayed out.

### Warp a sticker on a cylinder shaped bottle [youtube](https://www.youtube.com/watch?v=UOe4WWmujRw)

![Imgur](https://i.imgur.com/fwBOCfI.png)

1. Copy/paste the sticker on a new seperated layer,
1. Right click on the sticker layer an choose `Convert to Smart Object` from the contextual menu,
1. Select the _Smart Object_ > menu `Edit` > `Free Transform (⌘T)`,
1. Press `[⌘ Command]+Click` on the handle points to align the corner of the sticker so it match the perspective of the cylinder,
1. From the top **Warp** menu bar, click on the «_Switch between Free Transform and Warp modes_» icon<br>![Imgur](https://i.imgur.com/rryFOGR.png)
1. Select the `Warp: Arch` mode from the list,
1. Again adjust by clicking on the appropriate handle point,
1. Then from the **Warp** menu bar, choose `Custom` so all the handles are available for you to add a bit more curving effect for a more realistic morphin of the sticker on a round surface.
1. Now explore the effect of the different layer types. The «_Hard light_» should be a good choice to allow some light from the bottle to shine trough the sticker thin paper.

### Select and mask hair

> _This method is available since Photoshop CC 2021. See the_ [original tutorial here](https://helpx.adobe.com/ca/photoshop/how-to/select-hair.html).

![4 steps to REFINE SELECT hair](https://i.imgur.com/mlC7kVO.gif)

1. From main nemu click « **SELECT** », then « **Select and Mask** » option `[Ctrl]+[Alt]+[R]`,
1. From the top toolbar, click on the « **Select and Mask** » button,
1. From the left toolbar, click on the « **Refine Edge Brush Tool** » button `[R]`,
1. From the top toolbar again, click on the « **Refine Hair** » button.

### Transform a picture in an illustration

#### Cartooning method 1

> _See the_ [original youtube tutorial here](https://www.youtube.com/watch?v=EKUfujkx_MU)

1. **If** you have multiple layers, merge them as one layer.
1. Duplicate the layer,
1. New layer mode : **Hard light**,
1. Apply the **High Pass** filter on it : `Filter > Other > High Pass`,
1. Select both layers and merge them as one new layer : `[Ctrl]+[Alt]+[Shift]+[e]`,
1. Apply the **Diffuse** filter on this new (3rd) layer : `Filter > Stylize > Diffuse`&nbsp;;
   * Select the mode **Anisotropic** — Then click _OK_.
1. Make sure you're view your image at a **100% zoom** level — Then open the **Smart Sharpen** filter window : 
   * `Filter > Sharpen > Smart Sharpen`&nbsp;;
   * Adjust the **amount** to eliminate the blurring on the image — Then click _OK_.
1. Now we remove some of that sharpening by going to : `Edit > Fade Smart Sharpen` `[Ctrl]+[Shift]+[F]`&nbsp;;
   * Change the **mode** from Normal to **Overlay**,
   * Change the **Opacity** value from 100% down to **_about_ 50%** — Then click _OK_.
1. Apply a **Surface Blur** to it : `Filter > Blur > Surface Blur`&nbsp;;<br>
(_whatever value you chose try keeping a ratio of radius been 1/3 of the threshold_)
   * Radius **_about_ 5** pixels,
   * Threshold **_about_ 15** levels — Then click _OK_.
1. _Done!_

#### Cartooning method 2

> _Youtube tutorial_ [here](https://youtu.be/e_654r3-RDw)

1. Duplicate the original layer,
1. **Select and Mask** `[L]` on this layer to isolate your subject,
1. `Filter > Filter Gallery > Artistic > Poster Edge`,
1. Adjust **Poster Edge** values to;
   * Tickness: **0**,
   * Intensity: **0**,
   * Posterization: _Adjust for your needs_.
1. Add some sharpening to _un-blur_ your image: `Filter > Sharpen > Unsharp Mask`;
   * Amount: **_about_ 90** %,
   * Radius: **_about_ 5** pixels,
   * Threshold: **_about_ 10** levels.
1. `Filter > Stylize > Oil Paint`,
1. Adjust **Oil Paint** values;
   * Stylization: **_about_ 4**,
   * Cleanliness: **_about_ 3**,
   * Scale: **_about_ 0.1**,
   * Bristle Detail: **0**,
   * Angular Direction: **0**,
   * Shine: **0**.
1. Again, add sharpening to your image for a 2nd time: `Filter > Sharpen > Unsharp Mask`;
   * Amount: Decrease to **_about_ 60** %,
   * Radius: Keep the same 5 pixels,
   * Threshold: Decrease to **_about_ 5** levels.
1. Select the above (duplicated) layer,
1. Again, `Filter > Filter Gallery > Artistic > Poster Edge`,
1. Adjust **Poster Edge** values to;
   * Tickness: **0**,
   * Intensity: **3**,
   * Posterization: **_about_ 6**.
1. Again, `Filter > Stylize > Oil Paint`, keep the previous values and click OK,
1. Reduce opacity to this (above) layer to **_about_ 25%**,
1. Rename this layer to « _Outlines_ »,
1. Go to the 3rd duplicated layer above all — Rename it to « _High pass_ » — Then make it visible,
1. Apply the **High Pass** filter on it : `Filter > Other > High Pass`,
1. Change **High Pass Radius** value to **_about_ 2.0** pixels,
1. Change the layer's **Mode** to **_Overlay_**,
1. Add some color adjustment : `Window > Adjustment > Color Lookup`,
1. Adjust the **Color Lookup** values;
   * From the dropdown menu choose « **3Strip.Look** » — Then click _OK_.
1. Apply an **opacity** of **_about_ 50%** on the Color Lookup layer.
1. _Done!_