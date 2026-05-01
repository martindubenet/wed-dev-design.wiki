
## Atomic Design System

« _Atomic Design_ » is about coming up with a consistent taxonomy, finding a grouping principle for an intrinsic elements based on the different extrinsic types of dependencies. This term was first documented then in 2013 by [Brad Frost](https://bradfrost.com/) them as a [book in 2016](https://atomicdesign.bradfrost.com/chapter-2/).

&nbsp;

![Atomic Design concept](https://i.ibb.co/DfZ2ypFC/Atomic-design-systems.png)

&nbsp;

### Atomic Design lexicon

| Nomenclature | Concept | Usage (_based on Bootstrap v4 components_) |
| :---: | --- | --- |
| _Big Bang_ | Basic set-up frameworks required for the projet | Librairies for front-end technologies (_NodeJS_, _Webpack_ VS _Gulp_, _Angular_ VS _React_ VS _VueJS_), interfaces (_jQuery_, _Bootstrap_) and fonts (_Google Fonts_, _Font Awesome_, etc…) and the default `font-family` and `font-size` for the `<body>`. |
| **Atoms** | If you can’t divide without it becoming useless, then it’s an atom | Color swatches — Typographic styles (`<p>`, `<li>` and `<label>` VS heading tags `<h1>` to `<h6>`) — Links anchors `<a>` — Buttons `<a.btn>` and `<button>` — Icons (_Google’s [Material Icons](https://material.io/resources/icons/)_, _[Font Awesome](https://fontawesome.com/icons)_, _[Bootstrap Icons](https://icons.getbootstrap.com/)_ or else) — Form controls (`<input>` fields without labels), boolean inputs (radio buttons and checkboxes), [range sliders](https://getbootstrap.com/docs/4.4/components/forms/#range-inputs) — [Toggle switches](https://getbootstrap.com/docs/4.4/components/forms/#switches) — Tabs, [badges](https://getbootstrap.com/docs/4.4/components/badge/), [pills](https://getbootstrap.com/docs/4.4/components/badge/#pill-badges) and tags — [Tooltips](https://getbootstrap.com/docs/4.4/components/tooltips/) — Avatars and product [thumbnails](https://getbootstrap.com/docs/4.4/content/images/#image-thumbnails) VS [high resolution `<picture>`](https://getbootstrap.com/docs/4.4/content/images/#picture) placeholders (with [responsive image](https://getbootstrap.com/docs/4.4/content/images/#responsive-images) dimension chart) |
| **Molecules** | Groups of atoms that work as a single component with a single function | [`<select>` dropdowns](https://getbootstrap.com/docs/4.4/components/dropdowns/) — Dropdown buttons — Dropdown menus — Radio/checkbox buttons inside regular buttons — Date pickers — Search components — Blockquotes — [Breadcrumbs](https://getbootstrap.com/docs/4.4/components/breadcrumb/) — [Card components](https://getbootstrap.com/docs/4.4/components/card/) or [Media objects](https://getbootstrap.com/docs/4.4/components/media-object/) with [streched links](https://getbootstrap.com/docs/4.4/utilities/stretched-link/) — [Input groups](https://getbootstrap.com/docs/4.4/components/input-group/) (special `<label>` for `<input type>` or combined radio/checkbox and text inputs) — [Collapsible group items](https://getbootstrap.com/docs/4.4/components/collapse/#accordion-example) — [Alert messages](https://getbootstrap.com/docs/4.4/components/alerts/) — Informative and boolean [modal windows](https://getbootstrap.com/docs/4.4/components/modal/) with a [close button icon](https://getbootstrap.com/docs/4.4/utilities/close-icon/) |
| **Organims** | Combinations of multiple molecules and have more than one function | [Navigation bars](https://getbootstrap.com/docs/4.4/components/navbar/) — [Nav tab controls](https://getbootstrap.com/docs/4.4/components/navs/#tabs) (_active_ VS clickables tabs) — Media (Music, Video) [embeded players](https://getbootstrap.com/docs/4.4/utilities/embed/) — Media grids — Progress indicator — Data tables — Carousels — Form fieldsets |
| **Templates** | Layout of common site block or pages based on a purpose | Site `<header>`, `<footer>` and common `<main>` contents  — Index of articles (list) pages — Detailed article pages — Media player pages — Search results pages — Interactive form pages |
| **Pages** | A unique page that as it’s own mockup or specifications | Homepage — Contact us — 404 Error — Legal terms of usage and/or privacy statements |

### Responsabilities of design systems maintenance

![Atomic design system components responsibility](https://i.ibb.co/Kx4z0bv6/Atomic-design-systems-responsabilities.png)

Once a mockup is developed, tested and on live on production servers, coming from a design system or not, the designers should not be allowed to do design request on an existing (web) product without a proper request to do so.

Therefor when editing _Atoms_, _Molecules_ and _Organisms_ styles it is the **designers responsibility** to validate with (front-end) developers that the new styles don't break **existing _Components_**.


&nbsp;

## Systems

### Figma for VS Code extension

The « [_Figma for VS Code extension_](https://marketplace.visualstudio.com/items?itemName=figma.figma-vscode-extension) » provides an easy way for developers to access and inspect designs right from VS Code. You can navigate and inspect design files, collaborate with designers, track changes, and speed up design implementation—all without leaving your development environment.

### _Atomic Patern Systems_ solutions

* [**Fractal**](/frctl/fractal)
* [**PaternLab Node**](/pattern-lab/patternlab-node)
   * https://patternlab.io/docs/starterkits/

<mark>↓⚠ Adobe XD is now obsolete</mark>

> ### [Adobe XD](https://github.com/martindubenet/wed-dev/wiki/app-%E2%80%A2-Adobe-XD) Design System Package
> 
> ![XD](https://i.vimeocdn.com/video/949605506_260x146.jpg)
> 
> Adobe’s design systems relies on **_Fonts_**, **_Tokens_** _and_ **_Components_** instead of the _Atomic_ nomenclature.
> 
> * Video presentation: [Announcement: Adobe XD extensions for Visual Studio Code and Design System Packages (DSP)](https://vimeo.com/466431987)
> * [**Design System Package (_DSP_)**](https://github.com/AdobeXD/design-system-package-dsp) on GitHub
>    * [Spectrum](https://spectrum.adobe.com/) is a design system build as a Adobe XD DSP demo : https://spectrum.adobe.com/
>       * https://opensource.adobe.com/spectrum-css/
>       * https://react-spectrum.adobe.com/react-spectrum/index.html
> * Compatible with:
>    * https://www.knapsack.cloud/
>    * https://draculatheme.com/ui
>    * https://specifyapp.com/

<mark>↑⚠ Adobe XD is now obsolete</mark>

More about Adobe's design systems

* How to use [Design Systems with Creative Cloud Libraries](https://helpx.adobe.com/ca/xd/help/design-systems.html) when working as a creative team member.

### Architecture Diagrams

> [_A Visual Vocabulary to Relate Systems, Products & Brands_](https://medium.com/eightshapes-llc/design-systems-architecture-diagrams-3fc13ec979e3)
>
> ![Diagram](https://miro.medium.com/max/276/1*us7qmiDvAh0RoeWsqKNteA.png)



