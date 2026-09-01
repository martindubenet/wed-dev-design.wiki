## Main CSS color functions

1. [hwb()](https://en.wikipedia.org/wiki/HWB_color_model) stands for « _Hue, Whiteness &amp; Blackness_ »,
1. [hsl()](https://en.wikipedia.org/wiki/HSL_and_HSV) stands for « _Hue, Saturation &amp; Lightness_ » also refered to as **HSV** (_Hue, Saturation &amp; Value_) or **HSB** (_Hue, Saturation &amp; Brightness_),
1. [oklch()](https://css-tricks.com/almanac/functions/o/oklch/) is a CSS color function that stands for « _**OK**Lab_ color space _**L**ightness  **C**hroma  **H**ue_ ».
1. [rgb()](https://en.wikipedia.org/wiki/RGB_color_model) stands for « _Red, Green &amp; Blue_ ».

> **Notes**
> * RGB values `,` **no more** requires to be seperated by comas : ~~`rgb(*,*,*)`~~ = `rgb(* * *)`
> * The «**a**» in `rgba()`, `hsla()`, etc. stands for _Alpha_ which is a transparency value expressed in % percent.
> * The know **CMYK** (Cyan, Majenta, Yellow &amp; Black) model refers to four ink colors required in [color (printing) process](https://en.wikipedia.org/wiki/CMYK_color_model). This model is more limited then RGB therefor irrelevant to use in CSS for `@media=screen`.
> * Visit my «[Sass Colors](/martindubenet/wed-dev-design/wiki/css-%E2%80%A2-SASS.scss-preprocessor/_edit#colors)» documentation to know how to use **Sass native functions** to edit your color `$variables` via Sass `color.$parameters()`.


## Hexadecimal colors `#123456`

Starts by a pound character `#` followed by 6 alphanumeric characters.

### Transparent hexadecimal colors `#12345678`

> Cheatsheet: [**_Hexadecimal color code for transparency_**](https://gist.github.com/lopspower/03fb1cc0ac9f32ef38f4#hexadecimal-color-code-for-transparency)

These are 8 alphanumeric characters octodecimal color values.
The last 2 alphanumric characters stands for alpha value on an hexadecimal color.

> Math formula
> ```
> alpha_hex = '61'
> alpha_dec = int('61', 16) = 97
> alpha_norm = 97 / 255 ≈ 0.38 (38%)
> ```
> Link to get [alpha_dec `int('*', 16)`](https://www.rapidtables.com/convert/number/hex-to-decimal.html)

| Hex color | alpha_hex | alpha_dec | alpha_norm% | HSLA
| :--- | :---: | :--- | :--- | :---
| `#0000001A` | **1a** | `int('1a', 16)` = 25 | `25/255` = 0.01 | `hsla(0, 0, 0, 10%)`
| `#0000001F` | **1f** | `int('1F', 16)` = 31 | `31/255` = 0.12 | `hsla(0, 0, 0, 12%)`
| `#00000033` | **33** | `int('33', 16)` = 33 | `33/255` = 0.2 | `hsla(0, 0, 0, 20%)`
| `#0000004D` | **4d** | `int('4d', 16)` = 77 | `77/255` = 0.3 | `hsla(0, 0, 0, 30%)`
| `#00000061` | **61** | `int('61', 16)` = 97 | `97/255` = ~ 0.38 | `hsla(0, 0, 0, 38%)`
| `#00000080` | **80** | `int('80', 16)` = 128 | `128/255` = ~ 0.5 | `hsla(0, 0, 0, 50%)`
| `#00000099` | **99** | `int('99', 16)` = 97 | `97/255` = 0.6 | `hsla(0, 0, 0, 60%)`
| `#000000BD` | **bd** | `int('BD', 16)` = 189 | `189/255` = 0.74 | `hsla(0, 0, 0, 74%)`
| `#000000DE` | **de** | `int('DE', 16)` = 222 | `222/255` = 0.87 | `hsla(0, 0, 0, 87%)`

&nbsp;

## HSL color model

![HSL color solid sphere spherical - Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8a/HSL_color_solid_sphere_spherical.png/320px-HSL_color_solid_sphere_spherical.png)

« _[The best color model for (CSS) developers!](https://www.youtube.com/watch?v=Ab9pHqhsfcc)_ », according to Kevin Powell, because the values are more human readable and refers to a 3D space

![hsl cheatsheet](https://i.imgur.com/9DynsrD.png)

### CSS syntaxes

Default is 3 values with or without comma:

> `{ hsl(` HUE`,` Saturation`%,` Lightness`%` `); }`<br/>
> `{ hsl(` HUE Saturation`%` Lightness`%` `) }`<br/>
> `{ hsl(` HUE`deg` Saturation`%` Lightness`%` `) }`

```
{ hsl( 0, 100%, 100%) }
{ hsl( 0 100% 100%) }
{ hsl( 0deg, 100%, 100%) }
```

Optional 4th value is Alpha:

> `{ hsla(` HUE`,` Saturation`%`, Lightness`%`, Alpha`%` `) }`<br/>
> `{ hsla(` HUE Saturation`%` Lightness`%` `/` Alpha`%` `) }`<br/>
> `{ hsla(` HUE`deg`, Saturation`%`, Lightness`%`, Alpha`%` `) }`

```
{ hsla( 0, 100%, 100%, 100%) }
{ hsla( 0 100% 100% / 100%) }
{ hsla( 0deg, 100%, 100%, 100%) }
```

### HUE color scale

HUE values are based on the 360° HSB color wheel.

![HUE color scale](https://i.imgur.com/DORs3GA.png)


### HSL relative lightness color variable : [_Comming but not yet_](https://www.w3.org/standards/history/css-color-5)

> _A recent W3C introduced in **CSS COLOR 5** the [_relative color syntax_](https://www.w3.org/TR/css-color-5/#relative-colors) where you can convert a declared var color to [**HSL** format](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/hsl()) then use `calc()` to adjust the lightness. All this within a basic CSS file (no Sass `lighten()` required)._ [Source](https://stackoverflow.com/questions/55329996/how-to-create-color-shades-using-css-variables-similar-to-darken-of-sass#answer-55330103)
>
> **[NO SUPPORT YET!!!](https://www.w3.org/standards/history/css-color-5)**
```css
:root {
    --color-primary: #f00; /* any format you want here */
    --color-primary-darker: hsl(from var(--color-primary) h s calc(l - 5%)); 
    --color-primary-darkest: hsl(from var(--color-primary) h s calc(l - 10%)); 
}
```
> **Work around** : Translate your original color to first HSL then lightning `var(--l)` by breaking it down in two variables that you then use
```css
:root {
    --color:0, 100%; /*the base color*/
    --l:50%; /*the initial lightness*/
    
    --color-primary: hsl(var(--color),var(--l));
    --color-primary-darker: hsl(var(--color),calc(var(--l) - 5%));
    --color-primary-darkest: hsl(var(--color),calc(var(--l) - 10%)); 
}
```


&nbsp;

## Text inherit color

The `inherit` value takes the computed value of a property from its parent element ([Dev.Moz.](https://developer.mozilla.org/en-US/docs/Web/CSS/inherit)). This works for text `color` but it is better practice today to use the [`currentColor` keyword](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value#currentcolor_keyword) to represent the value of an element's [color](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color) property. This lets you use the color value on properties that do not receive it by default.

```css
* { 
  color: inherit;       /* generic */
  color: currentColor;  /* specific to parent text color */
}
```

&nbsp;

## CSS color functions for design systems

### Cascading logic within CSS variables

The common good practice is to define your CSS variables in the [`:root {}`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:root) pseudo-class, so that it can be referenced globally. But... **IF** it is not define anywhere, the CSS `var()` function will read the next comma seperated value on that same color declaration.

```css
* { 
  color: var(--color-primary-main, blue);
}
```

This is very usefull when building a vanilla (or white label) design system, allowing your client-user to declare his own values in the `:root {}` of his project.

### Contrast color
The `contrast-color()` function commonly ensures [the WCAG AA minimum contrast](https://w3c.github.io/wcag/guidelines/22/#contrast-minimum) but the browsers may use different and better algorithms.

That function enables specifying a `background-color` and automatically generating a contrasting text `color`, or vice versa. It avoids the need to maintain background-text color pairs.

```css
* { 
  color: contrast-color( var(--color-primary-main) );
  background-color: var(--color-primary-main);
}
```
> Live [demo from Kevin Powell on Youtube](https://www.youtube.com/watch?v=JEJbSGtZxOw).


&nbsp;

## Color pickers for designers

### Windows OS color pickers
   1. [Just Color Picker](https://just-color-picker.en.softonic.com/download)
   1. [ColorPic](https://colorpic.en.softonic.com/download)
### macOS color pickers
   1. Apple native « Color picker » app
      > <kbd>ꜛSHIFT</kbd>+<kbd>⌘Command</kbd>+<kbd>C</kbd> : Copy color values as text. _More about **Digital Color Meter** native app is available on [support.apple.com](https://support.apple.com/en-ca/guide/digital-color-meter/welcome/mac)_.


&nbsp;


## Online tools

* [OKLCH color palette generator](https://gloss-modern-smile.figma.site/)
* [Sass color parameter](https://sass-lang.com/documentation/modules/color)
* [Color Converter](https://www.w3schools.com/colors/colors_converter.asp) — w3schools.com
* [Color Keywords (_Names VS HEX_)](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#color_keywords) — MDN
* [Opposite Complementary Color](https://www.colortools.net/color_complementary.html) — colortools.net
* **Generators**
   * [Color Shades](https://mdigi.tools/color-shades/) (variations) — mdigi.tools
   * [2 Color CSS Gradient](https://mycolor.space/gradient) — mycolor.space
   * [3 Color CSS Gradient](https://mycolor.space/gradient3) — mycolor.space
   * [Sass Colors](http://scg.ar-ch.org/) — scg.ar-ch.org
* **Inspiration**
   * [Color Declination Picker](https://codepen.io/martindubenet/full/ZZLMMa) — MDN on CodePen
   * [Compare HEX Colors](https://www.colortools.net/color_compare_colors.html) — colortools.net
   * [Palettes](https://mycolor.space/) — mycolor.space
* **Accessibility**
   * [Contrast Checker](https://webaim.org/resources/contrastchecker/) — webaim.org
   * [Link Contrast Checker](https://webaim.org/resources/linkcontrastchecker/) — webaim.org
   * [_Who Can Use_ This Color Combination](https://whocanuse.com/) — whocanuse.com

