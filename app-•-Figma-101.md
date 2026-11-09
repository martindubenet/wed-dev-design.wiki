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
1. **COMPONENT** : A reusable element saved in a library of assets.
   * <kbd>❖</kbd> **Main component** : The original, the source element from which instances are generated.
   * <kbd>◇</kbd> **Component instances** : Duplicata of a main component.
1. **COMPONENT SET** : Two variation of a single component that differs based on his state. 
1. **DESIGN FIILES** : Contains pages and/or frames.
1. **FIGJAM BOARD** : Ideation environment where fast drawing is required for brainstorming and/or presentations.
1. **LAYERS / FRAMES** : From main menu arrow, Frame is a **design node** in a page or a file (_if no pages are used_).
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

## How to navigate the Figma GUI

### The 3 main areas

<img src="https://i.ibb.co/8gN2pmTF/Figma-main-areas-GUI-v2026.png" width="50%" style="min-width:200px" alt="Figma main areas" />

1. **Left sidebar** is about navigating the (1a) file, (1b) pages and their layers.
   > **1a:** Since 2026 many high level navigation elements have been regrouped vertically within the far left column.
1. **Bottom toolbar** from where you toggle between 
   1. **Draw mode** <kbd>ꜛSHIFT</kbd>+<kbd>P</kbd>,
   1. **Design mode** <kbd>ꜛSHIFT</kbd>+<kbd>D</kbd>,
   1. **Motion mode** (BETA),
   1. **Dev mode** <kbd>ꜛSHIFT</kbd>+<kbd>D</kbd>
1. **Right sidebar** is, depending of your active mode in the (2) **bottom toolbar**. When switched to **Dev Mode** the right sidebar replicates the **Web Inspector** of a browser, variables, CSS properties and more.

<img src="https://i.ibb.co/sJcXrwqJ/Figma-menu-bottom-toolbar-Toggle-3-modes-710x250.png" width="50%" style="min-width:200px" alt="Bottom toolbar" />

## How to navigate within a Figma file

#### From DOM to Component to Props
> 1. Figma **file**,
> 1. **Page** artboard from a file,
> 1. **Layer** also know as _frame_ or _node_,
> 1. Component location **in the DOM**,
> 1. Component details from the _**Design**_ view,
> 1. List of available `Props` for this component from which you can edit the displayed text.
> ![From DOM to Component to Props](https://i.ibb.co/WVdBFVn/Navigate-Figma-file-4-1-App-UI-2024-Clicked-Component-and-Props.png)

## How to communicate within Figma

> ![Access comments](https://i.ibb.co/gZ0ZZGfb/Figma-comments-Menu-500x263.gif)

### Text messages within Figma

In Figma's logic **each text comment is a thread**.

1. From the Bottom Toolbar, click the speech bubble icon.
1. Click where you want to comment about. By default Figma should select the closer graphical element to apply your comment to.
1. Choosing from the list of registered users will forward them your message by E-mail.
1. In either case, adressed to a user or anonymous, the messages will be displayed as sticky positionned white bubbles CTA with the author's avatar.

### Spotlight audio call meetings

[Facilitate meetings with spotlight](https://help.figma.com/hc/en-us/articles/5025214483351-Facilitate-meetings-with-spotlight)

> ![Launch a Spotlight meeting from Figma](https://i.ibb.co/KcQKwtnY/Figma-comments-Spotlight-audio-call-meetings.png)


&nbsp;

## [Shortcuts](https://help.figma.com/hc/en-us/articles/360040328653-Keyboard-shortcuts-in-Figma)

> _Keys reference are all (**en-US**)_

| Description | Windows keys | MacOS keys | Menu 
| --- | --- | --- | ---
| ❖ Toggle the variable selector window from within an option input | <kbd>=</kbd> | <kbd>=</kbd>
| 🏠 Go to Figma **Dashbaord**<br/>or **1st&nbsp;tab** if in browser | <kbd>Ctrl</kbd>+<kbd>1</kbd> | <kbd>⌘Command</kbd>+<kbd>1</kbd> |
| Show **Quick actions** dialog | <kbd>Ctrl</kbd>+<kbd>/</kbd> | <kbd>⌘Command</kbd>+<kbd>/</kbd> | `Main menu`➥`Quick actions …`
| Toggle all **app GUI** visibility | <kbd>Ctrl</kbd>+<kbd>&bsol;</kbd> | <kbd>⌘Command</kbd>+<kbd>&bsol;</kbd> | `Main menu`➥`View`➥`Show/Hide Ui`
| Toggle topbar's **Dev Mode** On &amp; Off | <kbd>ꜛSHIFT</kbd>+<kbd>D</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>D</kbd> | `Main menu`➥`View`➥`Open Dev Mode`
| Show GUI's left **Main Sidebar** menu visible | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>&bsol;</kbd> | <kbd>⌘Command</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>&bsol;</kbd> | `Main menu`➥`View`➥`Panels`➥`Show left sidebar`
| Within left _Main Sidebar_, toggle to **_Layers_ tab** | <kbd>Alt</kbd>+<kbd>1</kbd> | <kbd>⌥Option</kbd>+<kbd>1</kbd> | `Main menu`➥`View`➥`Panels`➥`Open layers panel`
| Within left _Main Sidebar_, toggle to **_Assets_ tab** | <kbd>Alt</kbd>+<kbd>2</kbd> | <kbd>⌥Option</kbd>+<kbd>2</kbd> | `Main menu`➥`View`➥`Panels`➥ ~`Libraries`~
| Open the **Ressources** dialog window from which you can search of navigate within a list of available _`Components`_, _`Plugins`_ or _`Widgets`_ items via tabs | <kbd>ꜛSHIFT</kbd>+<kbd>i</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>i</kbd> |
| Open the **Libraries** dialog window from where you can review _**Updates**_ | <kbd>Alt</kbd>+<kbd>3</kbd> | <kbd>⌥Option</kbd>+<kbd>3</kbd> | ~`Main menu`➥`View`➥`Panels`➥`Libraries`~
| **Collapse layers** (toggle) | <kbd>Alt</kbd>+<kbd>L</kbd> | <kbd>⌥Option</kbd>+<kbd>L</kbd> | `Main menu`➥`Object`➥`Collapse layers` (Fold/Unfold)
| 🍥 Switch right _Aside Sidebar_ to **Design Mode** | <kbd>Alt</kbd>+<kbd>8</kbd> | <kbd>⌥Option</kbd>+<kbd>8</kbd> | `Main menu`➥`View`➥`Panels`➥`Open design panel`
| ▶ Switch right _Aside Sidebar_ to **Prototype** | <kbd>Alt</kbd>+<kbd>9</kbd> | <kbd>⌥Option</kbd>+<kbd>9</kbd> | `Main menu`➥`View`➥`Panels`➥`Open prototype panel`
| ∢ Vector view (toggle) | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>O</kbd> | <kbd>⌘Command</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>O</kbd> | `Main menu`➥`View`➥`Outlines`➥`Show outlines`
| 👁 Toggle selection visibility | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>H</kbd> | <kbd>⌘Command</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>H</kbd> | `Main menu`➥`Object`➥`Show/Hide Selection`
| 🔍 Zoom reset (100%) | <kbd>Ctrl</kbd>+<kbd>0</kbd> | <kbd>⌘Command</kbd>+<kbd>0</kbd> | `Main menu`➥`View`➥`Zoom to 100%`
| 🔍 Zoom out to view all frames | <kbd>ꜛSHIFT</kbd>+<kbd>1</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>1</kbd> | `Main menu`➥`View`➥`Zoom to fit`
| 🔍 Zoom in to the active element | <kbd>ꜛSHIFT</kbd>+<kbd>2</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>2</kbd> | `Main menu`➥`View`➥`Zoom to selection`
| ❖ **Make a component** from the active selection | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>K</kbd> | - | `Main menu`➥`Object`➥`Create component`
| ⮪ Select the parent layer above | <kbd>Ctrl</kbd>+<kbd>Enter⎆</kbd> | <kbd>⌘Command</kbd>+<kbd>Enter⎆</kbd>
| ⇑ Bring selection **to Front** | <kbd>]</kbd> | <kbd>]</kbd> | `Main menu`➥`Object`➥`Bring to front`
| ↑ Bring selection **Forward** | <kbd>Ctrl</kbd>+<kbd>]</kbd> | <kbd>⌘Command</kbd>+<kbd>]</kbd> | `Main menu`➥`Object`➥`Bring forward`
| ↓ Send selection **Backward** | <kbd>Ctrl</kbd>+<kbd>[</kbd> | <kbd>⌘Command</kbd>+<kbd>[</kbd> | `Main menu`➥`Object`➥`Send backward`
| ⇓ Send selection **to Back** | <kbd>[</kbd> | <kbd>[</kbd> | `Main menu`➥`Object`➥`Send to back`
| 👁 **Show/Hide** selection (toggle) | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>H</kbd> | - | `Main menu`➥`Object`➥`Show/Hide selection`
| 🔒/🔓 **Lock/Unlock** selection | <kbd>Ctrl</kbd>+<kbd>ꜛSHIFT</kbd>+<kbd>L</kbd> | - | `Main menu`➥`Object`➥`Lock/Unlock selection`
| Create/Add responsive **Auto-Layout** (flex display) | <kbd>ꜛSHIFT</kbd>+<kbd>A</kbd> | <kbd>ꜛSHIFT</kbd>+<kbd>A</kbd> | `Main menu`➥`Object`➥`Add Auto-Layout`
| 📏 **Ruler** toggle visibility 📏 | <kbd>ꜛSHIFT</kbd>+<kbd>R</kbd> | - | `Main menu`➥`View`➥`Rulers`
| `$` **Variables Table** visibility | - | - | `Main menu`➥`View`➥`Panels`➥`Toggle variables`
| 🔬 [**Web inspector/Console** visibility](https://www.youtube.com/watch?v=HO4fb0n-LO0) within Figma via action (toggle) | <kbd>Ctrl</kbd>+<kbd>K</kbd>➥`Console` | <kbd>⌘Command</kbd>+<kbd>K</kbd>➥`Console` | -

&nbsp;

## Extensions for Figma

* [**Tokens Studio for Figma** (_Figma Tokens_)](https://www.figma.com/community/plugin/843461159747178978/tokens-studio-for-figma-figma-tokens) : Generate Tokens with the UI or with your own JSON. Create or update Type, Color or Shadow Styles based on tokens. Reference tokens in each other to create type scales, container paddings or semantic colors.

## AI tools in Figma
* [**Anima**](https://www.figma.com/community/plugin/857346721138427857), by [AnimaApp.com](https://www.animaapp.com/pricing), is a **paid solution** to export from Figma to HTML for [React](/martindubenet/wed-dev-design/wiki/solution-•-React-JSX-templates) or [Vue](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-coding) code.
* [**bulder.io**](https://www.figma.com/community/plugin/747985167520967365/builder-io-ai-powered-figma-to-code-react-vue-tailwind-more)
   * [Figma to React: Convert designs to clean React code in a click](https://www.builder.io/blog/convert-figma-to-react-code)


### Plugins

* [GitHub](https://www.figma.com/community/plugin/1220512233196109878/github) : Links files from **GitHub Enterprise Server** (_required_), issues, and pull requests to Figma component and designs.
* [isometric](https://www.figma.com/community/plugin/741184519069077841/isometric) : Allows to create isometric layers without manually having to set them up.
* [**MUI** (_Material Design Component Figma Library For React_)](https://www.figma.com/community/file/1062292530585891793/mui-material-design-component-figma-library-for-react?searchSessionId=ltd38vuc-mhqhmidnne) (~~$~~ _free_)
* [MUI **Connect**](https://www.figma.com/community/plugin/1336346114713490235/connect) : Exports complete Material UI themes directly from the Material UI Design Kit to code.
* [**Font Awesome Official Icon Component**](https://www.figma.com/community/file/994237671938398148), by 
[Font Awesome](https://www.figma.com/@fontawesome)  (~~$~~ _free_) : An official FontAwesome 5 + 6 icon component that uses OTF files and ligatures to make adding icons (and swapping styles) simple and easy.
* [**Material Symbols**](https://www.figma.com/community/plugin/1088610476491668236), by [Google Fonts](https://www.figma.com/@googlefonts) (~~$~~ _free_).
* [**Material Design Icons**](https://www.figma.com/community/plugin/740272380439725040), by [icons8](https://icons8.com/).
* [**Material Theme Builder**](https://www.figma.com/community/plugin/1034969338659738588), by [Material Design](https://www.figma.com/@materialdesign) (~~$~~ _free_) : Built to assist in exploring the possibilities of dynamic color, harmonizing brand colors, and providing a type scale
   * [**Material Theme Switcher**](https://www.figma.com/community/plugin/1197529767444553259), by ThingOS, helps you to switch seamlessly between _Light_ and _Dark_ mode themes of your design library.
* [QR Code Generator](https://www.figma.com/community/plugin/735650288109030027/qr-code-generator)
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

* [**CREATE DESIGNS**](https://help.figma.com/hc/en-us/sections/4403912808599-Create-designs)

### Toggle between Light and Dark palettes within Figma in _Design_ mode

<img width="60%" src="https://i.ibb.co/1t0cHGXt/Figma-Toggle-variable-mode-in-DESIGN-GUI-v2025.png" alt=""/><br />
<img width="60%" src="https://i.ibb.co/7N5m8jp/Figma-Design-Apply-variable-mode.gif" alt=""/>

### Create component's variants

> _**IMPORTANT**_: You can NOT use any characters when naming a variant!

#### Multiple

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

## Tips and Tricks

### Select multiple objects using JavaScript
1. Open Figma's browser console: <kbd>Ctrl</kbd>+<kbd>K</kbd>➥`Console`
1. In the « Console » tab, enter the following command lines:
   > ```js
   > figma.currentPage.selection = figma.currentPage.children.filter((node) => node.name.startsWith("Whatever Layer Name"))
   > ```
1. All the selections are highlited in the layers on the left.

### Triangles in Design mode

When using the `🛆` « _**Polygon**_ » option from the _**Bottom toolbar**_ to create a simple triangle, the tool makes it hard to get a perfect « half square shape truncated on the 45 degree angle ». Use these 

> ![alt](https://i.ibb.co/CsJyKx5b/Figma-Design-mode-Polygon-3x-side-1732x1000-45-degree.png)
> 1. Angle: `45` (_or whaterver angle you need_),
> 1. Width: `1732`,
> 1. Height: `1000`,
> 1. Toggle the button « _**Aspect ration**_ » to `Lock`.


&nbsp;

## Video tutorials

1. [**Material UI (MUI) for Figma 5.16** — _Getting Started_](https://www.youtube.com/watch?v=vpC-cMbjgpQ?si=-3qhXgYgsFrxqmZe)
1. [**DesignCourse**](https://www.youtube.com/c/DesignCourse)
   1. [The UI/UX of Designing Effective Search Bars](https://www.youtube.com/watch?v=iLWaIx7tMnU)
1. [From Figma to Tailwind CSS](https://youtu.be/6XIT2nXIbLU?si=TKNQ36jZflyWtZuc)
1. [Solving Problems with JavaScript (_using console within Figma_)](https://www.youtube.com/watch?v=HO4fb0n-LO0)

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


&nbsp;

# Design Components

## Variants

### Naming convention
* `Level=1st Level List`
* `Variant=Filled, Size=Medium, State=Enabled, Has Value=True`

## Properties