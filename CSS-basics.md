### CSS nomenclature

![CSS lexicon](https://i.imgur.com/34J0msJ.png)

## CSS custom properties : `var()`

Custom properties (sometimes referred to as «_CSS variables_» or «_cascading variables_») are entities defined by CSS authors that contain specific values to be reused throughout a document.

> _Since [**Dart Sass** compiler is the standard](https://sass-lang.com/documentation/breaking-changes/css-vars), interpolation is required for parsing Sass variables as CSS custom properties.<br>More about [**CSS Colors** here](/martindubenet/wed-dev-design/wiki/css-•-Colors)._

```scss
/* First declaring the vars */
$scssVar: #fefefe;       /* if sass var declared it previous to the `:root` */
:root {
  --value: #FEFEFE;      /* css var */
  --value: #{$sassVar};  /* sass to css var */
}

/* Then applying it */
.selector {
  color: var(--value);
  background: var(--value) url(image.png) center center;
}
```


To use an existing custom variable as a negative value, multiply it by `-1`
```css
:root {
  --positive-value: 20px;
}
.container {
  margin-inline: calc(-1 * (var(--positive-value)));
}
```


## At media queries (_for responsive break points_)

```css
// Breakpoint values based on Bootstrap Grid
@media screen and (min-width: 320px) { … } // mobile phone first but including ALL other screen devices
@media screen and (max-width: 575px) { … } // mobile phone only (excluding giant phones in landscape orientation)
@media screen and (min-width: 576px) { … } // mobile tablets and others
// 
@media speech { … }
@media screen { 
    .media-screen { display: block; }
    .media-print { display: none; }
}
@media print { 
    .media-screen { display: none; }
    .media-print { display: block; }
}
```

The [optional keywords](https://www.w3schools.com/cssref/css3_pr_mediaquery.asp#midcontentadcontainer) used in media queries have an important meaning:
* `@media … and …` : The and keyword combines a media feature with a media type or other media features.
* `@media not …` : The not keyword inverts the meaning of an entire media query.
* ~~`@media only …`~~ : It has no effect on modern browsers.

References:
1. « [_Media queries for standard devices_](https://css-tricks.com/snippets/css/media-queries-for-standard-devices/) » on CSS-tricks,
1. More from [MDN about @media](https://developer.mozilla.org/fr/docs/Web/CSS/@media),
1. « [_Media Queries Demystified: CSS Min-Width and Max-Width_](https://www.emailonacid.com/blog/article/email-development/emailology_media_queries_demystified_min-width_and_max-width/) » on EmailOnAcid.com.
1. Media Speech :
   * [Web Speech API Specification](https://w3c.github.io/speech-api/speechapi.html) - w3c
   * [The SpeechRecognition Interface](https://w3c.github.io/speech-api/speechapi.html#speechreco-section) - w3c
   * [The SpeechSynthesis Interface](https://w3c.github.io/speech-api/speechapi.html#tts-section) - w3c
   * [Voice Driven Web Apps: Introduction to the Web Speech API](https://developers.google.com/web/updates/2013/01/Voice-Driven-Web-Apps-Introduction-to-the-Web-Speech-API) - Google Developers
   * [Web apps that talk - Introduction to the Speech Synthesis API](https://developers.google.com/web/updates/2014/01/Web-apps-that-talk-Introduction-to-the-Speech-Synthesis-API) - Google Developers
   * [Best Practices](https://cloud.google.com/speech-to-text/docs/best-practices) - cloud.google.com
   * «[_Let’s Talk About Speech CSS_](https://css-tricks.com/lets-talk-speech-css/)» - css-tricks.com
   * «[_Best Translation Tools For Your Website_](http://www.moreawesomeweb.com/demos/speech_translate.html)» - Henley Griffin

&nbsp;

## At support (_for progressive enhancement_)
The `@supports` allow progressive enhancement on specified CSS declarations that depend on a browser's support for CSS features.
```css
@supports (property: value) {
  .selector {
    property: value;
  }
}
```

&nbsp;

## Modern [CSS functions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Functions) available
1. Transform functions
   1. [`matrix()`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/matrix) : Defines a homogeneous 2D transformation matrix. Its result is a _transform-function_ data type.
   1. [`perspective()`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/perspective) : Sets the distance between the user and the z=0 plane.
   1. [`rotate()`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/rotate) : Rotates an element around a fixed point on the 2D plane.
   1. `scale()`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/scale) : Scales an element up or down on the 2D plane.
   1. [`skew()`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/skewY) : Skews an element in the vertical direction.
   1. [`translate()`](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/translate) : Translates an element on the 2D plane.
1. Basic arithmetic
   1. [`calc()`](https://developer.mozilla.org/en-US/docs/Web/CSS/calc) : Performs calculations when specifying CSS property values. It can be used with _length_, _frequency_, _angle_, _time_, _percentage_, _number_, _integer_, and _color-function_ types of values.
1. Comparaison functions are useful for **responsive layouts**
   1. [`min()`](https://developer.mozilla.org/en-US/docs/Web/CSS/min) : Calculates the smallest of a list of values.
   1. [`max()`](https://developer.mozilla.org/en-US/docs/Web/CSS/max) : Set the largest (most positive) value from a list of comma-separated expressions as the value of a CSS property value.
   1. [`clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) : Calculates the central of a middle value within a range of values between a defined minimum bound and a maximum bound. The function takes three parameters: a `minimum` value, a `preferred` value, and a `maximum` allowed value.

CSS comparaison functions examples:
```css
/* Static values */
width: min(50vw, 200px); 
width: max(20vw, 400px);
width: clamp(200px, 40%, 400px);

/* Calculated values */
width: clamp(min(10vw, 20rem), 300px, max(90vw, 55rem));
```


&nbsp;

## Align child contents
Since 2024 we can apply the [`align-content` property](https://developer.mozilla.org/en-US/docs/Web/CSS/align-content) to **ANY `block` level** parent container, regardless of `flex` or `grid`, to align its childrens.
```css
.parent {
  align-content: center;
  align-content: end;
  align-content: start;

  /* If display: flex */
  align-content: flex-end;
  align-content: flex-start;

  /* Reset to default */
  align-content: normal;
}
```

&nbsp;

## Animations

### Interpolating from keywords
The generic value `allow-keywords`, safe to use at the root of any new project, is a progressive enhancement that allow us to resize from values that are words like `none` (or `0`) to `block`.
```css
html {
  interpolate-size: allow-keywords;
}
.accordion-content {
  block-size: 0;
  &.opened {
    block-size: auto;
  }
}
```

### Transition
> Use [EasingWizard.com](https://easingwizard.com/) to select your prefered custom **easing function** value for the [`animation-timing-function` property](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timing-function).

```
.selector {
  /* property-name | duration | easing function | delay */
  transition: opacity 1s ease-in-out 0.5s;
}
```
Example
```css
.accordion-content {
  interpolate-size: allow-keywords;
  block-size: 0;
  transition: height 2000ms 500ms;

  &.opened {
    block-size: auto;
  }
}
```


&nbsp;

## Backgrounds

### Clipped background

The [`background-clip` is⌝](https://developer.mozilla.org/en-US/docs/Web/CSS/background-clip) a property that allow us to dictate where starts the `background-image` on the « `X` and `Y` axis » of the container's content.

This will set it on the external edge, under any `dotted` or `dashed` styled border.
```css
background-clip: border-box;
```

This tricky one will display the background-image as a texture (see through) on **`text` content**.
```css
background-image: url(background-texture-image-example.jpg);
-webkit-background-clip: text;
background-clip: text;
color: transparent;
```


### Attached background

The [background attachment⌝](https://developer.mozilla.org/en-US/docs/Web/CSS/background-attachment), if `fixed`, is 

#### Fixed background attachment

This sets the **relative to the viewport**. Even if an element has a scrolling mechanism, the background doesn't move with the element.
```css
background-image: url(image.jpg);
background-attachment: fixed;
```

### [Sizing the background](https://developer.mozilla.org/en-US/docs/Web/CSS/background-size#values)
#### `background-size: auto`
Scales the background image in the corresponding direction such that its intrinsic proportions are maintained.
#### `background-size: contains`
Scales the image as large as possible within its container without cropping or stretching the image.
#### `background-size: cover`
Scales the image (while preserving its ratio) to the smallest possible size to fill the container (that is: both its height and width completely cover the container), leaving no empty space.


&nbsp;

## Block-size
The `block-size` defines the dimension of an element's block relative to the `writing-mode`. With default value `horizontal-tb` is declared on the later, the `block-size` will then define the `height`. The opposite dimension is manage via `inline-size`.
```css
.accordion-content {
  block-size: 0;
  &.opened {
    block-size: auto;
  }
}
```


&nbsp;

## Clip-path

The clip-path CSS property creates a clipping region that sets what part of an element should be shown. Parts that are inside the region are shown, while those outside are hidden.

> [**Clippy**⌝](https://bennettfeely.com/clippy/) is an online `clip-path` CSS generator webapp by [Bennett Feely⌝](https://github.com/bennettfeely).


&nbsp;

## Curent Color 

> _The `currentcolor` CSS keyword represents the value of an element's color property. This lets you use the (text) color value (from a parent to a child) on properties that do not receive it by default._ ([mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#currentcolor_keyword))

```css
.parent { color: red; }
.parent .child { background-color: currentcolor; }
```

&nbsp;

## Filter property

```css
.visual }
  background: url(image.png) center center;
  filter: blur(2px);
}
```

&nbsp;

## Font shorthand

`font-size` and `font-family` are the minimum requirement for the shorthand to work, otherwise it'll just be a syntax error and do nothing.

```css
* {
    font:  font-style  font-variant  font-weight  font-size/line-height  font-family;
}
```

### Upper case

> _Because I keep forgetting them._

```css
text-transform: uppercase;
text-transform: lowercase;
text-transform: capitalize;
text-transform: none;
```


&nbsp;

## Flex display

> CSS-Tricks [_Complete Guide to Flexbox_](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) is a must read.

* [_Flex cheatsheet_](https://yoksel.github.io/flex-cheatsheet/) from yoksel.github.

| Term | Description |
| :--- | :---
| The flow of items VS containers | **_Main_ = Horizontal** (X) axis, left (`main-start`) to right (`main-end`),<br>**_Cross_ = Vertical** (Y) axis, top (`cross-start`) to bottom (`cross-end`).<br>[Via as diagram](https://css-tricks.com/wp-content/uploads/2018/11/00-basic-terminology.svg).
| `display: flex;` | Required on parent container
| `justify-content: center;` | Aligns on the **main (X)** axis, just like `text-align:center`.
| `align-items: stretch;` | Force to fill the available height on the **cross (Y)** axis.
| `align-self: flex-end;` | Sets a specific item to an distinct position at the bottom where the others are somewhere else.

> Scroll down to [_Utility classes_ ⭳](#utility-classes) for reference.


&nbsp;

## Grid layout

A [grid is⌝](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout/Basic_Concepts_of_Grid_Layout#what_is_a_grid) a set of intersecting horizontal and vertical lines defining columns and rows. Elements can be placed onto the grid within these column and row lines. It introduced the [`fr` (_fraction_)⌝](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout/Basic_Concepts_of_Grid_Layout#the_fr_unit) as an abstract **measurement unit** for quantity of columns and/or rows in a grid.

CSS-Tricks [_Complete Guide to Grid_](https://css-tricks.com/snippets/css/complete-guide-grid/) is an other must read for this subject. Also they have an [introduction to `fr` (_fractions_) unit](https://css-tricks.com/introduction-fr-css-unit/) that is pretty useful for creating grids via _grid_ property.

> Scroll down to [_Data list grid_ ⭳](#data-list-grid) model for reference.


&nbsp;

## Responsive image & aspect ratio

* [`aspect-ratio: X / Y`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/aspect-ratio) : The aspect-ratio CSS property allows you to define the desired width-to-height ratio of an element's box.
* [`object-fit`](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit) : Property to set how the content of a replaced element, such as an `<img>` or `<video>`, should be resized to fit its container. The [`cover`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-fit#cover) value results in a cropped image, hidding the overflow, without distortions.
* [`object-position`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/object-position) : specifies the alignment of the selected _replaced element_'s contents within the element's box.

> _Before we relied on `max-width` and `height:auto` but since the property above are supported by all modern browsers only declaring `width:100%` does the job._

```css
svg {
  aspect-ratio: auto; /* by default you don't want ratio to change based on responsive contexts */
}
.teaser {
    width: 100%;
    aspect-ratio: 1 / 1; /* forced square ratio */
    object-fit: cover;
    object-position: center;
}
video, video[poster],
.teaser--video {
    width: 100%;
    aspect-ratio: 9 / 16;
    object-fit: cover;
    object-position: center;
}
```

&nbsp;

## Links

`<a>` stands for HTML _Anchor_ tag.

> _**Never** use `href="javascript:void(0)"` just to get the UX benefit of a **hand pointer** `👆` on an anchor. Instead just don't set `href` at all and rely on CSS to fix the UX._
> 
> ```css
> a:not([class]),
> a:not([href]) {
>   text-decoration: none;
> }
> a:not([href]) {
>   cursor: pointer;
> }
> ```

### Anchor scroll to target ids

The `scroll-behavior` property sets the scrolling behavior between a nav anchor and its target in the DOM. [See an example](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-behavior#examples)

> ```css
> .scrollable-content {
>   overflow-y: scroll;
>   scroll-behavior: smooth; /* the scrolling behavior between anchor and targets is smooth */
> }
> ```

The pseudo-class `:target` allow us to apply style on the element of the DOM with an `id` property that match the anchor `<a href="#id">`.

> ```css
> .scrollable-content article:target {
>   background-color: yellow; /* apply this style ONLY to the matching id */
> }
> ```

&nbsp;

## Prefered Color Scheme
Refered to as « _Dark mode theme_ », this [media feature](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries#targeting_media_features) used to detect if a user has requested _Light_ or _Dark_ color themes. A user indicates their preference through an **operating system** setting **or a user agent** setting.

> ```css
> .container { background-color: black; }
>
> @media (prefers-color-scheme: dark) {
>   .container { background-color: white; }
> }

See « [Window: `matchMedia()` method](https://developer.mozilla.org/en-US/docs/Web/API/Window/matchMedia) » on MDN for using JavaScript to detect the active `prefers-color-scheme` on user's station.


&nbsp;

## Specificity Formula

This cheatsheet is based on « [**_Specifics on CSS Specificity_**](https://css-tricks.com/specifics-on-css-specificity/) » from CSS-Tricks.com. You can see a detailed [article about _Specificity_](https://www.smashingmagazine.com/2007/07/css-specificity-things-you-should-know/) and [real usage examples](https://www.smashingmagazine.com/2007/07/css-specificity-things-you-should-know/#specificity-examples-test-yourself)

![graph](https://i.imgur.com/GNy321z.png)

&nbsp;

## Ellipsis (3 dots) ending text
Truncating text that overflows a container and replacing the truncated part by `&hellip;` character « … ». It is a good practice to duplicate the entire text string as a `title`attribute or `tooltip` component.
> ```css
> text-overflow: ellipsis;
> ```


&nbsp;

## Utility classes

Utility classes (sometimes referred to as «_helper classes_») help you work within the constraints of a system instead of littering your stylesheets with arbitrary values. They make it easy to be consistent with color choices, spacing, typography, shadows, and everything else that makes up a well-engineered design system. […Read more](https://tailwindcss.com/docs/utility-first)

### Tail Wind library

A utility-first CSS framework packed with classes like `flex`, `pt-4`, `text-center` and `rotate-90` that can be composed to build any design, directly in your markup.

* [tailwindcss.com](https://tailwindcss.com/)


&nbsp;

&nbsp;

## Tips &amp; Tricks 🤓🧠

### Accesskey attribute layout

This attribute allow us to set a **keyboard shortcut** combination associated with the browser that we use. See each [browser’s shortcut on Wikipedia](https://en.wikipedia.org/wiki/Access_key) for a reference. **Bootstrap** use it as a feature of their [v.5 documentation](https://blog.getbootstrap.com/2020/11/11/bootstrap-5-alpha-3/#docs-improvements). See [how they integrated it](https://i.imgur.com/ysKvUeF.png).

```css
*[accesskey] {
    position: relative;
}
*[accesskey]:after {
    content: 'Ctrl + /';  /* replace the latest by your accesskey value */
    position: absolute;
    top: .4rem;
    right: .4rem;
    display: flex;
    align-items: center;
    justify-content: center;
    height: 1.5rem;
    padding-right: .25rem;
    padding-left: .25rem;
    font-size: .75rem;
    border: 1px solid gray;
    border-radius: .125rem;
}
```

### Barberpole style gradient background 💈

This is duplicated from «[_A Striped Barberpole Animation_](https://css-tricks.com/books/fundamental-css-tactics/striped-barberpole-animation/)» post on CSS-tricks.com

```css
.barberpole-style {
  background-image: repeating-linear-gradient(
    45deg,
    Blue 0,
    Blue 10px,
    hsla(0,0%,12%, 0.5) 10px,
    hsla(0,0%,12%, 0.5) 20px,
    Red 20px,
    Red 30px,
  );
  background-size: 200% 200%;
  animation: rotatingBarberPole 10s linear infinite;
}
@keyframes rotatingBarberPole {
  100% {
    background-position: 100% 100%;
  }
}
```

### Break lines

In HTML we rely on either the _white space character_ (`&nbsp;`) or `<br>` and/or `<pre>…</pre>` tags to control rendering of text requiring controled line breaks. But since _responsive design_ is a thing it is safer to rely on CSS to manage those special rendering requests within `@media{}` queries.

#### Break line within CSS content

To generate a `<br>` effect within a `content` string you need :

1. Set `white-space: pre;`.
2. Use the escaping character `\A` as a break line character.

```css
.selector:after {
    content: 'First row \A second row';
    white-space: pre;
}
```

#### No wrap

```css
white-space: nowrap;   /* brutal one liner */
white-space: pre;      /* keeps tabing and/or white space. Same as HTML <pre> tag. */
white-space: normal;   /* revert */
```
> _In depricated HTML formats we use to rely on the HTML tag `<nobr>…</nobr>` to force the rendering of text as a one liner like (at the risk of breaking the layout) `nowrap` does in CSS. So it makes sense to use this nomenclature as a **utility class** in your stylesheets :_ `.nobr{ white-space: nowrap; }`.

### Click event disabled

The [pointer-events](https://www.w3schools.com/cssref/css3_pr_pointer-events.asp) property set whether or not an element should react to a clicking events. It is a pure CSS solution to disables links on CTA and more without requiring JavaScript.

```css
.disabled,
*[disabled] {
    pointer-events: none;
    cursor: auto;
}
```

### Copy protection
The [`user-select`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/user-select) property is a rudimentary method to protect our copyrights by making the DOM contents more difficult to copy/paste for a user unfamiliar with browser’s web-inspector. This is **NOT preventing access to your content** for bots and hackers, it is just less easy for the general public to copy it.
```css
.unselectable { 
    user-select: none;
}
```


### Data list as data grids

Display an HTML [_Description List_](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl) (`<dl>`) as a simple two columns data-grid with the _Key label_ (`<dt>`) on the Left and its matching _Value details_ (`<dd>`) on the Right.

#### Data list grid
> ```css
> .data-list-grid {
>     display: grid;
>     grid-row-gap: 1rem;
>     grid-column-gap: 1rem;
>     grid-template-columns: [key] 50% [value] 50%;
>     /* Responsive for above phone size (optional) */
>     @container (min-width: 480px) {
>         grid-template-columns: [key] 10rem [value] auto;
>     }
> }
> /* Reset base margins on DT and DD */
> dl.data-list-grid {
>     dt+dd,
>     dd+dt { 
>         margin-top:0;
>     }
>     dd {
>         margin-bottom:0;
>         margin-left:0;
>     }
> }
> ```
> ```html
> <dl class="data-list-grid">
>     <dt>Label 1</dt>
>     <dd>Value 1</dd>
>     <dt>Label 2</dt>
>     <dd>Value 2</dd>
> </dl>
> ```
> _View [demo on CodePen](https://codepen.io/martindubenet/pen/NPGVPLb)_

#### Inline data list
> ```css
> dl.data-inline-list {
>     width: 100%;
> }
> .data-inline-list > dt,
> .data-inline-list > dd {
>     display: inline-block;
>     width: calc(50% - 0.25rem);
>     margin: 0;
>     padding: 0;
> }
> .data-inline-list > dd {
>     margin-left: 0.5rem;
>     text-align: right;
> }
> ```
> ```html
> <dl class="data-inline-list">
>     <dt>Label 1</dt>
>     <dd>Value 1</dd>
> </dl>
> <dl class="data-inline-list">
>     <dt>Label 2</dt>
>     <dd>Value 2</dd>
> </dl>
> ```

### Parallax full page unscrollable background

This is a pure CSS recipe to get a **parallax effect**, where you scroll down your page to access the content over a fixed image.
```css
.full-page-background {
  position: fixed;
  z-index: -1 /* optional */
  top: 0; right: 0; bottom: 0; left: 0;
  background: url(image.jpg) no-repeat;
  background-size: cover;
  background-attachment: scroll;
}
```

### Quotation marks for latin characters

> _The language pseudo selector_ [`:lang`](https://developer.mozilla.org/en-US/docs/Web/CSS/:lang) _is very useful for styling multi-lingual websites. It takkle the two first characters set in the parent HTML attribute (or meta) `lang` anywhere in the DOM structure. If any it reads all up to the (HTML5 required)_ `<html lang="fr-CA">` _declaration. The best of all, we don't need to replicate the DOM structure within our CSS alowing for a much cleaner stylesheet code._

French and Spanish commonly use a different set opening/closing character for quotation marks: ` «&nbsp; `…` &nbsp;» ` instead of ` “ `…` ” `.

```scss
q {
  &:before {
    content: '\201c';
  }
  &:after {
    content: '\201d';
  }
  &:lang(es),
  &:lang(fr),
  &:lang(pt) {
    &:before {
      content: '\00ab\0020';
    }
    &:after {
      content: '\0020\00bb';
    }
  }
}
```


### Responsive aspect ratio

Bootstrap with their [_Ratio_ helper](https://getbootstrap.com/docs/5.0/helpers/ratio/) propose the best solution to apply an image-ratio (without JavaScript) on a container that change height according to viewport width (responsive)

```html
<div class="ratio ratio-16x9"><img /></div>
```
```css
:root {
  .ratio-16x9: --bs-aspect-ratio: calc(9 / 16 * 100%);
}
.ratio::before {
    display: block;
    padding-top: var(--bs-aspect-ratio);
    content: "";
}
```

### Shadow

* https://css-tricks.com/snippets/css/css-box-shadow/

```css
.selector {
    box-shadow:   x  y  blurRadius  spreadRadius  hexColor;
    text-shadow:  x  y  blurRadius  hexColor;
}
```


### Triangle shapes

* https://css-tricks.com/the-shapes-of-css/

```scss
// var
$cssTriangleDimension: 100px;

// style
.css-triangle {
  width: 0;
  height: 0;
  border: 0 solid transparent;

  // Up
  &.pointing-up {
    border-left-width: ($cssTriangleDimension /2);
    border-right-width: ($cssTriangleDimension /2);
    border-bottom-width: $cssTriangleDimension;
    // Set background-color
    border-bottom-color: red;
  }
  // Down
  &.pointing-down {
    border-left-width: ($cssTriangleDimension /2);
    border-right-width: ($cssTriangleDimension /2);
    border-top-width: $cssTriangleDimension;
    // Set background-color
    border-top-color: green;
  }
  // Right
  &.pointing-right {
    border-top-width: ($cssTriangleDimension /2);
    border-bottom-width: ($cssTriangleDimension /2);
    border-left-width: $cssTriangleDimension;
    // Set background-color
    border-left-color: orange;
  }
  // Left
  &.pointing-left {
    border-top-width: ($cssTriangleDimension /2);
    border-bottom-width: ($cssTriangleDimension /2);
    border-right-width: $cssTriangleDimension;
    // Set background-color
    border-right-color: blue;
  }
}
```


### Remove glowing on clicked controls in Chrome and Webkit
Simple CSS here «`a:focus, button:focus { outline: none; }`» or SCSS below:
```scss
a,
button {
  &:focus {
    outline: none;
  }
}
```

### Writing modes for text orientation

The [`writing-mode`](https://developer.mozilla.org/fr/docs/Web/CSS/writing-mode) CSS property is useful for vertically displaying text within tight data tables headings (`<thead>` or `<th>`). Simply aligning them vertically saves you so much space on a row!

> _`horizontal-tb` value translates to « **HORIZONTAL**ly displayed, justified from **T**op to **B**ottom »_.<br>
> `<html dir="rtl">` : For arabic, persian and other **«_Right To Left_» languages** WC3 requires to set the `dir` attribute on the HTML tag.

```css
writing-mode: horizontal-tb; /* sam as `initial` */
writing-mode: vertical-rl;
writing-mode: vertical-lr;
writing-mode: initial;       /* default */
```


This is very useful on tight `<thead>` layout where you can't trunkate titles. Simply aligning them vertically saves you so much space on a row!

```css
writing-mode: vertical-lr;

// default is
writing-mode: initial;
```





&nbsp;

## SVG fill vs Background-color

Background-color property is supported for the `<svg>` tag itself. NOT for the child tags within the SVGs.
To assign background colors SVGs use the `fill` property. This is supported for about any child tags within SVGs (ex: `<path class="pathClassExample" fill="…"`)

This works for inline SVG and JavaScript injected SVGs. **But NOT for CSS** ~{ background-image: url(*.svg) }~

```css
svg.icon { background-color: transparent; }
svg.icon path { fill: Red; }
svg.icon .pathClassExample { fill: transparent; }
```


&nbsp;

## Useful links

### Colors

1. HTML colors by name : https://www.w3schools.com/colors/colors_names.asp
1. Webapp to **compare** HEX colors : https://www.colortools.net/color_compare_colors.html
1. Webapp to **convert** RGB -vs- HEX color values : https://rgbcolorcode.com/color/converter/
1. Webapp to **generate variations** using SASS color function : http://scg.ar-ch.org/

### Posts that address interesting CSS issues

| css properties | url |
| --- | --- |
| @media | https://css-tricks.com/snippets/css/media-queries-for-standard-devices/ |
| accesskey | https://blog.getbootstrap.com/2020/11/11/bootstrap-5-alpha-3/#docs-improvements |
| flexbox | https://css-tricks.com/snippets/css/a-guide-to-flexbox/ |
| overflow-x, overflow-y | https://css-tricks.com/popping-hidden-overflow/ |


&nbsp;

## My CSS 

### My custom resets

* «[_CSS Remedy - rethinking the approach to CSS resets_](https://www.kevinpowell.co/article/css-remedy/)» by Kevin Powell about the [_CSS Remedy_](https://github.com/jensimmons/cssremedy) project on Github,
* «[_A Modern CSS Reset_](https://piccalil.li/blog/a-modern-css-reset/)» by Andy Bell.

```css
/**
 * Resets
 */
*,
*::before,
*::after {
  box-sizing: border-box;
}
html {
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
html:focus-within {
  scroll-behavior: smooth; /* prevent jump effect when scrollbar appears */
}
body {
  display: flex;
  flex-flow: column nowrap;
  align-items: center;
  justify-content: center;
  min-height: 100vh; /* prevents a short content page from not filling the page */
  text-rendering: optimizeSpeed;
  line-height: 1.5; /* latin french caracters requires a minimum of 1.32 to show accents on uppercases */
}
body,
h1, h2, h3, h4, h5, h6, p,
blockquote, figure, picture {
  margin: 0;
}
img, picture, canvas, iframe, embed, object, video, audio  {
  max-width: 100%;
  display: block;
}

/* forms */
button {
  font: inherit; /* same font as body */
} 

/* apply same cursor on anything that clicks */
a:not([href], [disabled], .disabled) {
  cursor: pointer;
}
a:not([class]) {
  text-decoration-skip-ink: auto;
}
*:target {
  scroll-behavior: smooth; /* the scrolling animation from anchor targets (`#`) to its id is smooth */
}

/* Anything disabled should not be clickable */
.disabled,
*[disabled] {
  pointer-events: none;
  cursor: auto;
}

/* Remove all animations, transitions and smooth scroll for people that prefer not to see them */
@media (prefers-reduced-motion: reduce) {
  html:focus-within {
   scroll-behavior: auto;
  }
  
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

&nbsp;

### My common utility classes

#### Flex display
```css
.d-grid, .d-flex {
  gap: var(--gap, 1rem);
}
.d-grid {
  display: grid;
}
.d-flex {
  display: flex;
}
.d-flex-centers {
  display: flex;
  align-items: center;
  text-align: center;
}
```

#### Screen Readers Only

Contents gets hidden (invisible) but still accessible for [web crawler](https://en.wikipedia.org/wiki/Web_crawler) and screen reader devices (WCAG compliant). _©Bootstrap [screen readers](https://getbootstrap.com/docs/4.1/utilities/screenreaders/)_.

```css
.sr-only {
  position: absolute;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  white-space: nowrap;
  border-width: 0;
  border: 0;
}
```

#### Truncate text

Truncate string of text with hellips (`…`) within the end.

```css
.truncate-overflowing-text {
    max-width: 100%;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
```



&nbsp;

&nbsp;
