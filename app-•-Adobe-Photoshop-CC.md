> _Looking for menu top tools? [Watch this tutorial](https://www.youtube.com/watch?v=JOJe5bCmGGQ)_

----
## Hidden shortcuts

| Windows | macOS | Action
|:---|:---|:---
|<kbd>Ctrl</kbd>+<kbd>[J]</kbd> || Duplicate selected layer.
|<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>[E]</kbd> || Merge all selected layers into one new layer.
|<kbd>Ctrl</kbd>+<kbd>Shift]</kbd>+<kbd>[F]</kbd> || Fade Smart Sharpen.


&nbsp;

## Best practices

### New AVIF file format

Do « <kbd>File</kbd> ➥ <kbd>Save a copy</kbd> » as « **`.avif`** » file format instead of the old PNG24 or Jpeg via « <kbd>Save for Web</kbd> » who is now kinda depricated.

Do not forget to check the option `✅ Embed Color Profile: sRGB IEC61966-2.1` to reduce problems related to encoding this file format.


&nbsp;

## Plugins

### Dealing with the WebPShop (`*.webp`) file format

> _https://developers.google.com/speed/webp : WebP is a modern image format maintain by Google to provides superior lossless and lossy compression for images on the web._<br>

#### IMPORTANT note from Adobe
> [_Since Photoshop 23.2, Photoshop provides full support to the WebP file format_](https://helpx.adobe.com/ca/photoshop/kb/support-webp-image-format.html)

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

* **General Options**
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Auto-Update Open File-based Documents`
   * <kbd>Uncheck</kbd>`⬜ Auto show the Home Screen`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Use Legacy « New Document » Interface`
   * <kbd>Uncheck</kbd>`⬜ Skip Transform when Placing`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Use Legacy Free Transform`
   * <kbd>Uncheck</kbd>`⬜ Beep When Done`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Export Clipboard`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Resize Image During Place`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Always Create Smart Objects when Placing`
   * <kbd>Uncheck</kbd>`⬜ Create new layer when brushing`
* **Interface ➥ Options**
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Show Channels in Color`
* **Workplace ➥ Options**
   * <kbd>Uncheck</kbd>`⬜ Auto-Collapse Iconic Panels`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Auto-Show Hidden Panels`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Open Documents as Tabs`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Enable Floating Document Windows Docking`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Large Tabs`
* **Tools**
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Enables Gestures`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Use Shift Key for Tool Switch`
   * <kbd>Uncheck</kbd>`⬜ Overscroll`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Enable Flick Panning`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Couble Click Layer Mask Launches Select and Mask Workspace`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Vary Round Brush Hardness based on HUD vertical movement`
   * <kbd>Uncheck</kbd>`⬜ Disable brush opacity based on HUD vertical movement`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Arrow Keys Rotate Brush Tip`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Use Paintbrush Tip To Erase While Using a Stylus Eraser`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Snap Vertical Tools and Transforms to Pixel Grid`
   * <kbd>Uncheck</kbd>`⬜ Show Reference Point when using Transform`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Spring-loaded Tool Shortcuts`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Zoom with Scroll Wheel`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Animated Zoom`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Zoom Resize Windows`
   * ~~<kbd>Uncheck</kbd>`⬜ Show Rich Tooltips`~~
* **File Handling ➥ Cloud Documents Local Working Directory**
   * Choose Directory : Create a dedicated directory on your **SSD external drive volume** named «<kbd>Adobe cloud documents local working directory</kbd>».
* **Transparency & Gamut**
   * Choose a lighter grid color
* **Units & Rulers**
   * Rulers + Types : Select <kbd>Pixels</kbd>
* **Plugins**
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Enable Developer Mode`
* **Technology Previews**
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Enable Preserve Details 2.0 Upscale`
   * <kbd>Uncheck</kbd>`⬜ Enable Content-Aware Tracing Tool`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Precise color management for HDR display`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Precise previews for 16-bit documents`
   * <kbd>Uncheck</kbd>`⬜ Open JPEG without Background layer`
   * &nbsp;&nbsp;&nbsp;<kbd>Check</kbd>`✅ Enable Modern User Interface`
   * ~~<kbd>Uncheck</kbd>`⬜ Enable Native Canvas Rulers`~~
   * ~~<kbd>Uncheck</kbd>`⬜ Enable Content Credentials (Beta)`~~

### Actions (`.atn`)
* MacOS Terminal : `~/Library/Application Support/Adobe/Adobe Photoshop 2022/Presets/Actions`
* Windows : `C:\Users\`<kbd>{{UserName}}</kbd>`\AppData\Roaming\Adobe\Adobe Photoshop 2022\Presets\Actions`


&nbsp;

## Step-by-Step guide to solve irritants from predefined Preferences

### Error message «_Scratch disks are full_»

* Adobe recommandation to troubleshoot scratch disk issue:
   * https://helpx.adobe.com/photoshop/kb/troubleshoot-scratch-disk-is-full.html
   * https://community.adobe.com/t5/photoshop-ecosystem-discussions/p-photoshop-won-t-open-because-scratch-disks-are-full/m-p/8284758/page/5

### Bring back legacy shapes from Photoshop

Since version 2020 the default stack of Shapes has been replaced by « `Boats`, `Flowers`, `Leaf Trees` and `Wild Animals` ». But the [**legacy shapes** are still availables](https://community.adobe.com/t5/photoshop/where-s-the-old-shapes-gone-from-photoshop-arrows-icons-etc-now-we-have-boats-really/td-p/10717677?page=2) from the application, they are just hidden by default.

Go to menu <kbd>Window</kbd> ➥ <kbd>Shapes</kbd> then click at the Top-Right <kbd>☰</kbd> burger-menu of the panel and, from the dropdown menu, choose **<kbd><mark>Legacy Shapes and More</mark></kbd>**

#### 3 Useful legacy shapes :
1. Legacy Shapes and More ➥ All Legacy Default Shapes ➥ Legacy Default Shapes
1. Legacy Shapes and More ➥ All Legacy Default Shapes ➥ Arrows
1. Legacy Shapes and More ➥ All Legacy Default Shapes ➥ Web

| Legacy Default Shapes | Arrows | Web
| :---: | :---: | :---:
| ![Legacy Default](https://i.ibb.co/gM9QxGND/Photoshop-2025-Shapes-Legacy-Shapes-and-More-All-Legacy-Default-Shapes-Legacy-Default-Shapes.png) | ![Arrows](https://i.ibb.co/YFXbFw2v/Photoshop-2025-Shapes-Legacy-Shapes-and-More-All-Legacy-Default-Shapes-Arrows.png) | ![Web](https://i.ibb.co/Y4bSPvTY/Photoshop-2025-Shapes-Legacy-Shapes-and-More-All-Legacy-Default-Shapes-Web.png)


### Disable layer selection on click

![Auto-select](https://i.stack.imgur.com/3Ms4U.png)

1. Select a layer and press the « **_Move_** » (<kbd>V</kbd>) tool.
1. From the « _Move_ » tool's Options Bar, above the artboard, 
   1. <kbd>Uncheck</kbd>`⬜ Auto-select` option,
   1. <kbd>Uncheck</kbd>`⬜ Show Transform Controls` option listed under the « _Cog_ » button.

> ![Photoshop 2024 - From the MOVE option top toolbar, UNCHECK the option SHOW TRANSFORM CONTROLS](https://i.ibb.co/KmWZqD3/Photoshop-2024-From-the-MOVE-option-top-toolbar-UNCHECK-the-option-SHOW-TRANSFORM-CONTROLS.png)

### Disable left tools popup tutorials

> Uncheck this option : <kbd>Preferences</kbd> ➥ <kbd>Tools</kbd> ➥  `⬜ Show Rich Tooltips`
>
> ![screenshut](https://i.imgur.com/i1gAspi.png)

### Disable the _Transform/Resize_ tool on selected layer

Since 2024 when selecting a layer the Transform/Resize tool's anchors are auto-enabled. This UX appears even after enabling the `✅ Use Legacy Free Transform` in the first Preference window.

1. Close your Photoshop,
1. Go to your Photoshop Setting repository
   * Windows : `C:\Users\[User_Name]\AppData\Roaming\Adobe\Adobe Photoshop CC 2019\Adobe Photoshop CC 2019 Settings\`
   * MacOS : `//Users/[User Name]/Library/Preferences/Adobe Photoshop CC 2019 Settings/`
1. If it does not exist yet, create a new file named « `PSUserConfig.txt` »,
1. Copy/Paste this line : `TransformProportionalScale 0`,
1. <kbd>Save</kbd> and <kbd>Close</kbd>.


### Stop « _Save For Web_ » tool to rename the files by adding hyphen

1. Open any file in Photoshop then do a « **_Save For Web_** » action.
1. From the « **_Save For Web_** » window <kbd>🖱Click</kbd> on the mini <kbd>▾☰</kbd> menu button next to « _Preset_ ».
1. From this **dropdown**, choose the «<kbd>Edit Output Settings</kbd>» option (last).
1. From the « **_Output Settings_** » window, from the second (2nd) dropdown menu, select the «<kbd>Saving Files</kbd>» option.
1. From the « **_Filename Compatibility_** » options <kbd>Uncheck</kbd>`⬜ Unix` option (_last checkbox on the right_).

### Clear all « _Unsued Swatches_ »

1. Download an empty set of Swatches : Available from [Dodona's blog post here](https://dodona.wordpress.com/2008/11/17/how-do-i-clear-my-color-swatches-in-photoshop-cs3/)
1. Go to Photoshop, <kbd>🖱Click</kbd> the « **_Swatches_** » <kbd>☰</kbd> window menu in the right corner.
1. From the contextual window menu, choose «<kbd>Replace Swatches…</kbd>».
1. Load the « `No_Swatches.aco` » file that you downloaded at step 1 (above).
1. This should clear all the swatches and leave you with only the _Black_ color.

&nbsp;

## Using [FontAwesome icons](/martindubenet/contents/wiki/Design-custom-FontAwesome-icons#using-fontawesome-icons-in-adobe-photoshop) in Photoshop

1. Download and install [FontAwesome for Desktop](https://fontawesome.com/download),
1. From the downloaded folder, find the `.otf` files to install in your Font Manager app (_Font Book_ on macOS),
1. Go to [FontAwesome.com Search Page](https://fontawesome.com/search?o=a&m=free) to find the icon you're looking for,
1. Within the modal window of the icon look in the upper-right corner to find the « <kbd>Copy Glyph</kbd> » Call-To-Action,
1. In Photoshop, select the TEXT tool (<kbd>T</kbd>) and click in the artwork to create a TEXT layer,
1. Paste the **Glyph code** from your clipboard (<kbd>⌘Command</kbd>+<kbd>V</kbd>) on the TEXT layer,
1. You should now see the icon.

&nbsp;

## Tips and Tricks

For the **_Fade Smart Sharpen_** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>[F]</kbd>) option to be available you to use it immediately after applying a brush or filter. If you do anything else this option is disabled and appears as grayed out.

### Batch Actions

[_Editing images using the Batch tool_](https://www.ias.edu/itg/content/editing-batch-images-photoshop)

#### Downsize 4K screenshots to 72 DPI

[_How to use the Script tool to resize in batch_](https://expertphotography.com/batch-resize-photoshop/)

### Warp a sticker on a cylinder shaped bottle [youtube](https://www.youtube.com/watch?v=UOe4WWmujRw)

![Imgur](https://i.imgur.com/fwBOCfI.png)

1. Copy/paste the sticker on a new seperated layer,
1. <kbd>🖱Right click</kbd> on the sticker layer an choose <kbd>Convert to Smart Object</kbd> from the contextual menu,
1. Select the new _Smart Object_ layer ➥ Photoshop menu <kbd>Edit</kbd> ➥ <kbd>Free Transform (⌘T)</kbd>,
1. Press «<kbd>⌘ Command</kbd>+<kbd>🖱Click</kbd>» on the handle points to align the corner of the sticker so it match the perspective of the cylinder,
1. From the top **Warp** menu bar, <kbd>🖱Click</kbd> on the «<kbd>Switch between Free Transform and Warp modes</kbd>» icon<br>![Imgur](https://i.imgur.com/rryFOGR.png)
1. Select the <kbd>Warp: Arch</kbd> mode from the list,
1. Again <kbd>🖱Click</kbd> on the appropriate handle point to adjust,
1. Then from the **Warp** menu bar, choose <kbd>Custom</kbd> so all the handles are available for you to add a bit more curving effect for a more realistic morphin of the sticker on a round surface.
1. Now explore the effect of the different layer types. The «<kbd>Hard light</kbd>» should be a good choice to allow some light from the bottle to shine trough the sticker thin paper.

### Select and mask hair

> _This method is available since Photoshop CC 2021. See the_ [original tutorial here](https://helpx.adobe.com/ca/photoshop/how-to/select-hair.html).

![4 steps to REFINE SELECT hair](https://i.imgur.com/mlC7kVO.gif)

1. From Photoshop menu <kbd>🖱Click</kbd> `Select ➥ Select and Mask…` (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>[R]</kbd>),
1. From the top toolbar, <kbd>🖱Click</kbd> on the « **Select and Mask** » button,
1. From the left toolbar, <kbd>🖱Click</kbd> on the « **Refine Edge Brush Tool** » button <kbd>[R]</kbd>,
1. From the top toolbar again, <kbd>🖱Click</kbd> on the « **Refine Hair** » button.

### Transform a picture in an illustration

#### Cartooning method 1

> _See the_ [original youtube tutorial here](https://www.youtube.com/watch?v=EKUfujkx_MU)

1. **If** you have multiple layers, merge them as one layer.
1. Duplicate the layer,
1. New layer mode : **Hard light**,
1. Apply the **High Pass** filter on it : `Filter ➥ Other ➥ High Pass`,
1. Select both layers and merge them as one new layer : <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>[E]</kbd>,
1. Apply the **Diffuse** filter on this new (3rd) layer : `Filter ➥ Stylize ➥ Diffuse`&nbsp;;
   * Select the mode **Anisotropic** — Then <kbd>🖱Click</kbd> **_Ok_**.
1. Make sure you're view your image at a **100% zoom** level — Then open the «<kbd>Smart Sharpen</kbd>» filter window&nbsp;: 
   * `Filter ➥ Sharpen ➥ Smart Sharpen`&nbsp;;
   * Adjust the **amount** to eliminate the blurring on the image — Then <kbd>🖱Click</kbd> **_Ok_**.
1. Now we remove some of that sharpening by going to : `Edit ➥ Fade Smart Sharpen` (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>[F]</kbd>)&nbsp;;
   * Change the **mode** from Normal to **Overlay**,
   * Change the **Opacity** value from 100% down to **_about_ 50%** — Then <kbd>🖱Click</kbd> **_Ok_**.
1. Apply a **Surface Blur** to it : `Filter ➥ Blur ➥ Surface Blur`&nbsp;:<br>
(_whatever value you chose try keeping a ratio of radius been 1/3 of the threshold_)
   * Radius **_about_ 5** pixels,
   * Threshold **_about_ 15** levels — Then <kbd>🖱Click</kbd> **_Ok_**.
1. _Done!_

#### Cartooning method 2

> _Youtube tutorial_ [here](https://youtu.be/e_654r3-RDw)

1. Duplicate the original layer,
1. **Select and Mask** <kbd>[L]</kbd> on this layer to isolate your subject,
1. `Filter ➥ Filter Gallery ➥ Artistic ➥ Poster Edge`,
1. Adjust **Poster Edge** values to;
   * Tickness: **0**,
   * Intensity: **0**,
   * Posterization: _Adjust for your needs_.
1. Add some sharpening to _un-blur_ your image: `Filter ➥ Sharpen ➥ Unsharp Mask`;
   * Amount: **_about_ 90** %,
   * Radius: **_about_ 5** pixels,
   * Threshold: **_about_ 10** levels.
1. `Filter ➥ Stylize ➥ Oil Paint`,
1. Adjust **Oil Paint** values;
   * Stylization: **_about_ 4**,
   * Cleanliness: **_about_ 3**,
   * Scale: **_about_ 0.1**,
   * Bristle Detail: **0**,
   * Angular Direction: **0**,
   * Shine: **0**.
1. Again, add sharpening to your image for a 2nd time: `Filter ➥ Sharpen ➥ Unsharp Mask`;
   * Amount: Decrease to **_about_ 60** %,
   * Radius: Keep the same 5 pixels,
   * Threshold: Decrease to **_about_ 5** levels.
1. Select the above (duplicated) layer,
1. Again, `Filter ➥ Filter Gallery ➥ Artistic > Poster Edge`,
1. Adjust **Poster Edge** values to;
   * Tickness: **0**,
   * Intensity: **3**,
   * Posterization: **_about_ 6**.
1. Again, `Filter ➥ Stylize ➥ Oil Paint`, keep the previous values and click OK,
1. Reduce opacity to this (above) layer to **_about_ 25%**,
1. Rename this layer to « _Outlines_ »,
1. Go to the 3rd duplicated layer above all — Rename it to « _High pass_ » — Then make it visible,
1. Apply the **High Pass** filter on it : `Filter ➥ Other ➥ High Pass`,
1. Change **High Pass Radius** value to **_about_ 2.0** pixels,
1. Change the layer's **Mode** to **_Overlay_**,
1. Add some color adjustment : `Window ➥ Adjustment ➥ Color Lookup`,
1. Adjust the **Color Lookup** values;
   * From the dropdown menu choose « **3Strip.Look** » — Then click _OK_.
1. Apply an **opacity** of **_about_ 50%** on the Color Lookup layer.
1. _Done!_