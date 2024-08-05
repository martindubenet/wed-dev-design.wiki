&#91;&nbsp; _Figma 101_ &nbsp;&#93;&#91;&nbsp; [Figma components with props](/martindubenet/wed-dev-design/wiki/code-•-Figma-components-with-props)  &nbsp;&#93;&#91;&nbsp; [Figma for React code](/martindubenet/wed-dev-design/wiki/code-•-Figma-for-React-code/) &nbsp;&#93;

# Figma 101

> #### Paid princing plans VS Free features
> | Basic | Professional | Organization | Enterprise
> | :-- | :-- | :-- | :-- 
> | ~$$$~ _Free!_<br />3 pages only | Unlimited pages,<br />Components,<br />**Dev mode**,<br />Basic admin. | Unlimited pages,<br />Components,<br />Dev mode with [_Code Connect_](https://www.figma.com/developers/code-connect),<br />**Centralized** admin. | Unlimited pages,<br />Components,<br />**Synchonized** dev mode with _Code Connect_,<br />**Advanced** centralized admin.
> 
> [_Detailed Figma pricing_](https://www.figma.com/pricing/)


## Figma lexicon

1. **ANIMATE / ANIMATION** : Creating an interaction between two graphical elements. The interaction have a complete set of options to choose from.
1. **ASSETS** : A library of reusable elements.
1. [**CODE CONNECT**](https://www.figma.com/blog/introducing-code-connect/) : An [npm package](https://www.npmjs.com/package/@figma/code-connect) maintain by [Figma.com](http://figma.com/) to sync your **React coded components**, including all there parameters, within Figma so both designers and developers work using the same props.
1. ❖ **COMPONENT** : A reusable element saved in a library of assets.
1. **COMPONENT SET** : Two variation of a single component that differs based on his state. 
1. **DESIGN FIILES** : Contains pages and/or frames.
1. **FIGJAM BOARD** : Ideation environment where fast drawing is required for brainstorming and/or presentations.
1. **FRAMES** : From main menu arrow, Frame is a designed element of a page or a file (_if no pages are used_).
1. **LAYOUT GRIDS** : From right sidebar, it gives us greater flexibility in implementing our designs since a pixel grid is precision and un-responsive.
1. **PAGES** : Contains frames within a file. These are optional but useful in complexe mockups.
1. **PRESENTATION** : When clicking the «_Play_» icon (located in the upper-right corner) opens a new tab to display the mockups in a «**_preview mode_**» where dimension are adjusted to **viewport dimensions** and **animated events** are clickable.
1. **PROTOTYPE** : An interactive presentation of a selected frame or component. These can be shared via an URL.
1. **TEAMS** : Teams is a set of users grouped by access rights.
1. **TOKENS** : Same as `props` in _Ract.js_, it is a method for managing **design properties** and values across a design system.
   > _**Tokens contains Variables** but not the other way around._
1. **VARIABLES** : Like JavaScript variables but managed via a GUI instead of a Terminal. _Read this [overview of variables, collections, and modes](https://help.figma.com/hc/en-us/articles/14506821864087-Overview-of-variables-collections-and-modes)_.

```
Figma
➥ FigJam board
➥ Design file
.. ➥ Page
.... ➥ Layout Grid
.... ➥ Frame
.... ➥ Section
...... ➥ Component
........ ➥ Component set
...... ➥ Frame
.. ➥ Token
.... ➥ Variables
➥ Presentation
```

&nbsp;

## [Shortcuts](https://help.figma.com/hc/en-us/articles/360040328653-Keyboard-shortcuts-in-Figma)

> _Keys reference are all (**en-US**)_

| Description | Windows keys | MacOS keys | Menu 
| --- | --- | --- | ---
| 🏠 Go to Figma **Dashbaord**<br/>or **1st&nbsp;tab** if in browser | <kbd>Ctrl</kbd>+<kbd>1</kbd> | <kbd>⌘Command</kbd>+<kbd>1</kbd> |
| Show **Quick actions** dialog | <kbd>Ctrl</kbd>+<kbd>/</kbd> | <kbd>⌘Command</kbd>+<kbd>/</kbd> | `Main menu`➥`Quick actions …`
| Toggle all **app GUI** visibility | <kbd>Ctrl</kbd>+<kbd>&bsol;</kbd> | <kbd>⌘Command</kbd>+<kbd>&bsol;</kbd> | `Main menu`➥`View`➥`Show/Hide Ui`
| Toggle topbar's **Dev Mode** On &amp; Off | <kbd>ꜛSHIFT</kbd>+<kbd>D</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>D</kbd> | `Main menu`➥`View`➥`Open Dev Mode`
| Show GUI's left **Main Sidebar** menu visible | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>&bsol;</kbd> | <kbd>⌘Command</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>&bsol;</kbd> | `Main menu`➥`View`➥`Panels`➥`Show left sidebar`
| Within left _Main Sidebar_, toggle to **_Layers_ tab** | <kbd>Alt</kbd>+<kbd>1</kbd> | <kbd>⌥Option</kbd>+<kbd>1</kbd> | `Main menu`➥`View`➥`Panels`➥`Open layers panel`
| Within left _Main Sidebar_, toggle to **_Assets_ tab** | <kbd>Alt</kbd>+<kbd>2</kbd> | <kbd>⌥Option</kbd>+<kbd>2</kbd> | `Main menu`➥`View`➥`Panels`➥ ~`Libraries`~
| Open the **Ressources** dialog window from which you can search of navigate within a list of available _`Components`_, _`Plugins`_ or _`Widgets`_ items via tabs | <kbd>ꜛSHIFT</kbd>+<kbd>i</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>i</kbd> |
| Open the **Libraries** dialog window from where you can review _**Updates**_ | <kbd>Alt</kbd>+<kbd>3</kbd> | <kbd>⌥Option</kbd>+<kbd>3</kbd> | ~`Main menu`➥`View`➥`Panels`➥`Libraries`~
| Toggle to **Design** mode in the right _Aside Sidebar_ | <kbd>Alt</kbd>+<kbd>8</kbd> | <kbd>⌥Option</kbd>+<kbd>8</kbd> | `Main menu`➥`View`➥`Panels`➥`Open design panel`
| Toggle to **Prototype** mode in the right _Aside Sidebar_ | <kbd>Alt</kbd>+<kbd>9</kbd> | <kbd>⌥Option</kbd>+<kbd>9</kbd> | `Main menu`➥`View`➥`Panels`➥`Open prototype panel`
| Toggle vector view | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>O</kbd> | <kbd>⌘Command</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>O</kbd> | `Main menu`➥`View`➥`Outlines`➥`Show outlines`
| Zoom reset (100%) | <kbd>Ctrl</kbd>+<kbd>0</kbd> | <kbd>⌘Command</kbd>+<kbd>0</kbd> | `Main menu`➥`View`➥`Zoom to 100%`
| Zoom out to view all frames | <kbd>ꜛSHIFT</kbd>+<kbd>1</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>1</kbd> | `Main menu`➥`View`➥`Zoom to fit`
| Zoom in to the active element | <kbd>ꜛSHIFT</kbd>+<kbd>2</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>2</kbd> | `Main menu`➥`View`➥`Zoom to selection`
| **Make a ❖ component** from the active selection | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> | - | `Main menu`➥`Object`➥`Create component`
| ⇑ Bring selection **to Front** | <kbd>]</kbd> | - | `Main menu`➥`Object`➥`Bring to front`
| ↑ Bring selection **Forward** | <kbd>Ctrl</kbd>+<kbd>]</kbd> | - | `Main menu`➥`Object`➥`Bring forward`
| ↓ Send selection **Backward** | <kbd>Ctrl</kbd>+<kbd>[</kbd> | - | `Main menu`➥`Object`➥`Send backward`
| ⇓ Send selection **to Back** | <kbd>[</kbd> | - | `Main menu`➥`Object`➥`Send to back`
| **Show/Hide** selection 👁 | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>H</kbd> | - | `Main menu`➥`Object`➥`Show/Hide selection`
| **Lock/Unlock** selection 🔒/🔓 | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>L</kbd> | - | `Main menu`➥`Object`➥`Lock/Unlock selection`
| Create/Add **Auto-Layout** | <kbd>ꜛSHIFT</kbd>+<kbd>A</kbd> | - |
| Toggle **Ruler** visibility 📏 | <kbd>ꜛSHIFT</kbd>+<kbd>R</kbd> | - | `Main menu`➥`View`➥`Rulers`
| Toggle **Variables** dialog visibility | - | - | `Main menu`➥`View`➥`Panels`➥`Toggle variables`

&nbsp;

## Extensions for Figma

* [**Tokens Studio for Figma** (_Figma Tokens_)](https://www.figma.com/community/plugin/843461159747178978/tokens-studio-for-figma-figma-tokens) : Generate Tokens with the UI or with your own JSON. Create or update Type, Color or Shadow Styles based on tokens. Reference tokens in each other to create type scales, container paddings or semantic colors.

## AI tools in Figma
* [**Anima**](https://www.figma.com/community/plugin/857346721138427857), by [AnimaApp.com](https://www.animaapp.com/pricing), is a **paid solution** to export from Figma to HTML for [React](/martindubenet/wed-dev-design/wiki/solution-•-React-JSX-templates) or [Vue](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-coding) code.
* [**bulder.io**](https://www.figma.com/community/plugin/747985167520967365/builder-io-ai-powered-figma-to-code-react-vue-tailwind-more)
   * [Figma to React: Convert designs to clean React code in a click](https://www.builder.io/blog/convert-figma-to-react-code)


### Plugins

* [Batch Styler](https://www.figma.com/community/plugin/818203235789864127) : Change multiple text and color styles at once.
* [GitHub](https://www.figma.com/community/plugin/1220512233196109878/github) : Links files from **GitHub Enterprise Server** (_required_), issues, and pull requests to Figma component and designs.
* [**MUI** (_Material Design Component Figma Library For React_)](https://www.figma.com/community/file/1062292530585891793/mui-material-design-component-figma-library-for-react?searchSessionId=ltd38vuc-mhqhmidnne) (~~$~~ _free_)
* [MUI **Connect**](https://www.figma.com/community/plugin/1336346114713490235/connect) : Exports complete Material UI themes directly from the Material UI Design Kit to code.
* [**Font Awesome Official Icon Component**](https://www.figma.com/community/file/994237671938398148), by 
[Font Awesome](https://www.figma.com/@fontawesome)  (~~$~~ _free_) : An official FontAwesome 5 + 6 icon component that uses OTF files and ligatures to make adding icons (and swapping styles) simple and easy.
* [**Material Symbols**](https://www.figma.com/community/plugin/1088610476491668236), by [Google Fonts](https://www.figma.com/@googlefonts) (~~$~~ _free_).
* [**Material Design Icons**](https://www.figma.com/community/plugin/740272380439725040), by [icons8](https://icons8.com/).
* [**Material Theme Builder**](https://www.figma.com/community/plugin/1034969338659738588), by [Material Design](https://www.figma.com/@materialdesign) (~~$~~ _free_) : Built to assist in exploring the possibilities of dynamic color, harmonizing brand colors, and providing a type scale
   * [**Material Theme Switcher**](https://www.figma.com/community/plugin/1197529767444553259), by ThingOS, helps you to switch seamlessly between _Light_ and _Dark_ mode themes of your design library.
* [**Streamline Icons, Illustrations, Elements, Emoji**](https://www.figma.com/community/plugin/852192486284901337), by Streamline.
* [**Table**](https://www.figma.com/community/widget/1027585818512741999) or [**Table Creator**](https://www.figma.com/community/plugin/885838970710285271/Table-Creator), both by Gavin McFarland (~~$~~ _free_) : Helps with creating HTML data-table templates.

### UI kit
* [**MUI for Figma**](https://mui.com/store/items/figma-react/) **79$/year** : Large UI kit **coded for React** with over 600 handcrafted MUI symbols for Figma.
* [**Android App Icons**](https://www.figma.com/community/file/1131374111452281708), by [Material Design](https://www.figma.com/@materialdesign), easily create all the system assets needed for your Android app, including the new adaptive color icons.
* [**Material 3 Design Kit**](https://www.figma.com/community/file/1035203688168086460), by [Material Design](https://www.figma.com/@materialdesign), provides a comprehensive introduction to the Material 3 Design system, with styles and components to help you get started.

### Figma official extensions for other applications

* [Figma for VS Code](https://marketplace.visualstudio.com/items?itemName=figma.figma-vscode-extension) : _Bring Figma into the text editor. Inspect designs, receive notifications, and get code suggestions_.


&nbsp;

## Set-up

### [Adjust the scale of the Figma interface](https://help.figma.com/hc/en-us/articles/360049549913-Adjust-the-scale-of-the-Figma-UI)

> Useful if you have a 4K monitor

* Mac OS desktop app: <kbd>[⌥Option]</kbd>+<kbd>[⌘Command]</kbd>+<kbd>ꜛSHIFT]</kbd> + _either_ <kbd>[=/+]</kbd> _or_ <kbd>[-/_]</kbd>
* Windows desktop app: <kbd>[Ctrl]</kbd>+<kbd>[Alt]</kbd>+<kbd>[ꜛSHIFT]</kbd> + _either_ <kbd>[=/+]</kbd> _or_ <kbd>[-/_]</kbd>

&nbsp;

## Support and Help documentation

1. ### [**CREATE DESIGNS**](https://help.figma.com/hc/en-us/sections/4403912808599-Create-designs)
   1. [Sketch on the canvas with the pencil tool](https://help.figma.com/hc/en-us/articles/4402723791511-Sketch-on-the-canvas-with-the-pencil-tool)
   1. [The difference between frames and groups](https://help.figma.com/hc/en-us/articles/360039832054-The-difference-between-frames-and-groups)
   1. [Masks](https://help.figma.com/hc/en-us/articles/360040450253-Masks)
   1. [Copy and paste properties between layers](https://help.figma.com/hc/en-us/articles/4412765442967-Copy-and-paste-properties-between-layers)
   1. [Convert text to vector paths](https://help.figma.com/hc/en-us/articles/360047239073-Convert-text-to-vector-paths)
   1. #### TYPOGRAPHY
      1. [Use OpenType features](https://help.figma.com/hc/en-us/articles/4913951097367-Use-OpenType-features)
      1. [Use variable fonts](https://help.figma.com/hc/en-us/articles/5579502031511-Use-variable-fonts)
      1. [Add text in Chinese, Japanese, and Korean](https://help.figma.com/hc/en-us/articles/360040449673-Add-text-in-Chinese-Japanese-and-Korean)
      1. [Add icons to text layers with icon fonts](https://help.figma.com/hc/en-us/articles/360040449513-Add-icons-to-text-layers-with-icon-fonts)
      1. [Create and apply text styles](https://help.figma.com/hc/en-us/articles/360039957034-Create-and-apply-text-styles)
1. ### [**CREATE PROTOTYPES**](https://help.figma.com/hc/en-us/sections/360006534454-Create-prototypes)
   1. #### GUIDES
      1. [Prototype triggers](https://help.figma.com/hc/en-us/articles/360040035834-Prototype-triggers)
      1. [Prototype animations](https://help.figma.com/hc/en-us/articles/360040522373-Prototype-animations)
      1. [Prototype actions](https://help.figma.com/hc/en-us/articles/360040035874-Prototype-actions)
      1. [Prototype easing and spring animations](https://help.figma.com/hc/en-us/articles/360051748654-Prototype-easing-and-spring-animations)
   1. #### CREATE
      1. [Add prototype connections to components](https://help.figma.com/hc/en-us/articles/4404380377367-Add-prototype-connections-to-components)
      1. [Create overlays in your prototypes](https://help.figma.com/hc/en-us/articles/360039818254-Create-overlays-in-your-prototypes)
      1. [Prototype scrollable overflowing contents within a container](https://help.figma.com/hc/en-us/articles/360039818734-Prototype-scroll-and-overflow-behavior)
      1. [Create interactions](https://help.figma.com/hc/en-us/articles/360040315773-Create-interactions)
      1. [Create and manage prototype flows](https://help.figma.com/hc/en-us/articles/360039823894-Create-and-manage-prototype-flows)
      1. [Preserve scroll position in prototypes](https://help.figma.com/hc/en-us/articles/360051747774-Preserve-scroll-position-in-prototypes)
1. ### SWAPING STUFF AROUND
   1. [Swap components and instances](https://help.figma.com/hc/en-us/articles/360039150413-Swap-components-and-instances)
   1. [Swap libraries](https://help.figma.com/hc/en-us/articles/4404856784663)

### Toggle between Light and Dark palettes within Figma's layers

[![Figma tutorial on Youtube](https://i.ibb.co/PMk86G8/Toggle-between-LIGHT-vs-DARK-palettes-within-Figma-layers.png)](https://www.youtube.com/watch?v=Rz698lynx_g)

### Combine multiple shapes as one object ([youtube](https://www.youtube.com/watch?v=hbZhq-SMjco))
1. Select the shapes,
1. If you want to merge them by grouping them as idividual items, choose from :
   1. **_Group selection_** (<kbd>Ctrl/⌘</kbd>+<kbd>G</kbd>)
   1. **_Flatten selection_** (<kbd>Ctrl/⌘</kbd>+<kbd>E</kbd>)
   1. **_Boolean groups_** from the center top-bar of the window choose between
      * _Union selection_
      * _Substract selection_
      * _Interact selection_
      * _Exclude selection_

### Resize with fixed aspect ratio
1. Select an object,
1. From the top-left menu, under the arrow icon, select **Scale** (<kbd>K</kbd>)
1. Find the _Scape_ options in the right aside bar.

&nbsp;

## Video tutorials

1. [**Material UI (MUI) for Figma 5.16** — _Getting Started_](https://www.youtube.com/watch?v=vpC-cMbjgpQ?si=-3qhXgYgsFrxqmZe)
1. [**DesignCourse**](https://www.youtube.com/c/DesignCourse)
   1. [The UI/UX of Designing Effective Search Bars](https://www.youtube.com/watch?v=iLWaIx7tMnU)
1. [From Figma to Tailwind CSS](https://youtu.be/6XIT2nXIbLU?si=TKNQ36jZflyWtZuc)

### Figma's video tutorials

1. [**Auto layout: Learn to create flexible designs and components** (playlist)](https://www.youtube.com/watch?v=PNJxeD29ZTg&list=PLXDU_eVOJTx55HFubfbTL3ellJjBM2QE2)
1. [**Building block**s (playlist)](https://www.youtube.com/watch?v=4LiXk_T3O74&list=PLXDU_eVOJTx4ubs6h9Y0KkhLSx4uCOseA)
   1. [Crafting components](https://www.youtube.com/watch?v=tylj01SkbmM&list=PLXDU_eVOJTx4ubs6h9Y0KkhLSx4uCOseA&index=2&pp=iAQB)
   1. [Polishing your components to publishing a v1](https://www.youtube.com/watch?v=aPmlzyBJYXM&list=PLXDU_eVOJTx4ubs6h9Y0KkhLSx4uCOseA&index=3&pp=iAQB)
   1. [Diving into documentation](https://www.youtube.com/watch?v=fvfzwOAM-fA&list=PLXDU_eVOJTx4ubs6h9Y0KkhLSx4uCOseA&index=4&pp=iAQB)
   1. [Architecture, branching and contributions](https://www.youtube.com/watch?v=LFIR5tcAAYc&list=PLXDU_eVOJTx4ubs6h9Y0KkhLSx4uCOseA&index=5&pp=iAQB)
   1. [Evolving design system assets](https://www.youtube.com/watch?v=HTJA9CrCATs&list=PLXDU_eVOJTx4ubs6h9Y0KkhLSx4uCOseA&index=6&pp=iAQB)
   1. [Asking questions](https://www.youtube.com/watch?v=tqNlZZ4EseA&list=PLXDU_eVOJTx4ubs6h9Y0KkhLSx4uCOseA&index=7&pp=iAQB)
1. [**My First Variable** (playlist)](https://www.youtube.com/watch?v=vqlBwcAzGdQ&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI)
   1. [The basics](https://www.youtube.com/watch?v=YkGy5eZYvqo&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=2&pp=iAQB)
   1. [The 3 levels of variables](https://www.youtube.com/watch?v=N_cNrb1R2TQ&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=3&pp=iAQB)
   1. [Creating my first variable](https://www.youtube.com/watch?v=HP6Iny82NMM&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=4&pp=iAQB)
   1. [Creating decorative (styling) variables](https://www.youtube.com/watch?v=GRk_WLG92jo&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=5&pp=iAQB)
   1. [Aliasing variables](https://www.youtube.com/watch?v=GAt8aUs6orA&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=6&pp=iAQB)
   1. [Naming primitives](https://www.youtube.com/watch?v=paLgXy4Hx30&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=7&pp=iAQB)
   1. [Publishing variables](https://www.youtube.com/watch?v=iZRdq-Y4gU4&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=8&pp=iAQB)
   1. [Using branches to manage changes](https://www.youtube.com/watch?v=j6mrbXw_0-E&list=PLXDU_eVOJTx6V9PNAxvagzaMWHDFOsYQI&index=9&pp=iAQB)
   1. [Typography variables](https://www.youtube.com/watch?v=icqlb2EdSKA)
1. [**Build your first plugin** (playlist)](https://www.youtube.com/watch?v=4G9RHt2OyuY&list=PLXDU_eVOJTx5YBAszyuOTyxlgIxkQVyii&index=2&pp=iAQB)
   1. [Introduction to plugins and API](https://www.youtube.com/watch?v=wMpa8GoM0lk&list=PLXDU_eVOJTx5YBAszyuOTyxlgIxkQVyii&index=3&pp=iAQB)
   1. [Plugin environment setup](https://www.youtube.com/watch?v=p-z566ILvxc&list=PLXDU_eVOJTx5YBAszyuOTyxlgIxkQVyii&index=4&pp=iAQB)
   1. [Building your plugin](https://www.youtube.com/watch?v=ExwP3Kmh-vI&list=PLXDU_eVOJTx5YBAszyuOTyxlgIxkQVyii&index=5&pp=iAQB)
   1. [Publishing (your plugin) to the community](https://www.youtube.com/watch?v=ZpJ_z1WNRgA&list=PLXDU_eVOJTx5YBAszyuOTyxlgIxkQVyii&index=6&pp=iAQB)