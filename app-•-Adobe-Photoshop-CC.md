## Hidden shortcuts

1. `[Ctrl]+[J]` = Duplicate selected layer.
1. `[Ctrl]+[Alt]+[Shift]+[e]` = Merge all selected layers into one new layer.
1. `[Ctrl]+[Shift]+[F]` = Fade Smart Sharpen.


<p>&nbsp;</p>

## Plugins

### Dealing with the WebPShop (`*.webp`) file format

For converting Google's `.webp` file format go here : http://telegraphics.com.au/sw/product/WebPFormat.

#### Install the plugin for Photoshop

1. Get the link to the `*.8bi` file on this page : https://github.com/webmproject/WebPShop
1. Install it following these instructions : https://developers.google.com/speed/webp/docs/webpshop#windows_installation_steps

<p>&nbsp;</p>

## My Preferences

### General Options

* ✅ Auto-Update Open Documents
* ✅ Disable the Home Screen
* ✅ Use Legacy « New Document » Interface
* ⬜ Skip TRansform when Placing
* ✅ Use Legacy Free Transform

* ⬜ Beep When Done
* ✅ Export Clipboard
* ✅ Resize Image During Place
* ✅ Always Create Smart Objects when Placing

### Transparency & Gamut

* Choose a lighter grid color

### Units & Rulers

* Rulers + Types : Select **Pixels**

<p>&nbsp;</p>

## Step-by-Step guide to solve irritants from predefined Preferences

### Stay with legacy settings

Go to menu Window > Shapes then click at the top right of the panel that opens and in the drop down menu choose ["Legacy Shapes and More"](https://community.adobe.com/t5/photoshop/where-s-the-old-shapes-gone-from-photoshop-arrows-icons-etc-now-we-have-boats-really/td-p/10717677?page=2)

#### Bring back `Arrows` within my list of **Shapes**.

Since version 2020 the default stack of Shapes has been replaced by « `Boats`, `Flowers`, `Leaf Trees` and `Wild Animals` ». To

#### How to disable layer selection on click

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

### Select and mask hair

> _This method is available since Photoshop CC 2021. See the_ [original tutorial here](https://helpx.adobe.com/ca/photoshop/how-to/select-hair.html).

![4 steps to REFINE SELECT hair](https://i.imgur.com/mlC7kVO.gif)

1. From main nemu click « **SELECT** », then « **Select and Mask** » option `[Ctrl]+[Alt]+[R]`,
1. From the top toolbar, click on the « **Select and Mask** » button,
1. From the left toolbar, click on the « **Refine Edge Brush Tool** » button `[R]`,
1. From the top toolbar again, click on the « **Refine Hair** » button.

### Transform a picture in an illustration

> _See the_ [original youtube tutorial here](https://www.youtube.com/watch?v=EKUfujkx_MU)

1. **If** you have multiple layers, merge them as one layer.
1. Duplicate the layer,
1. New layer mode : **Hard light**,
1. Apply the **High Pass** filter on it : `Filter > Other > High Pass`,
1. Select both layers and merge them as one new layer : `[Ctrl]+[Alt]+[Shift]+[e]`,
1. Apply the **Diffuse** filter on this new (3rd) layer : `Filter > Stylize > Diffuse`,
1. Select the mode **Anisotropic** from the _Diffuse_ option window — Then click _OK_.
1. Make sure you're view your image at a **100% zoom** level then open the **Smart Sharpen** filter window : `Filter > Sharpen > Smart Sharpen`&nbsp;;
   * Adjust the **amount** to eliminate the blurring on the image — Then click _OK_.
1. Now we remove some of that sharpening by going to : `Edit > Fade Smart Sharpen` `[Ctrl]+[Shift]+[F]`,
1. From the **Fade** option window&nbsp;;
   * Change the **mode** from Normal to **Overlay**,
   * Change the **Opacity** value from 100% down to **_about_ 50%** — Then click _OK_.
1. Apply a **Surface Blur** to it : `Filter > Blur > Surface Blur`,
1. From the **Surface Blur** option window, (_whatever value you chose try keeping a ratio of radius been 1/3 of the threshold_)&nbsp;;
   * Radius **_about_ 5** pixels,
   * Threshold **_about_ 15** levels — Then click _OK_.
1. _Done!_