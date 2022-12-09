> _RGB values `,` **no more** requires to be seperated by comas :_ ~~`rgb(*,*,*)`~~ = `rgb(* * *)`

## Online tools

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


&nbsp;


## Text inherit color

This value takes the computed value of the property from its parent element. ([Dev.Moz.](https://developer.mozilla.org/en-US/docs/Web/CSS/inherit))

```css
* { 
  color: inherit;
}
```

&nbsp;

## Color models editable via CSS

1. [HWB](https://en.wikipedia.org/wiki/HWB_color_model) stands for « _Hue, Whiteness &amp; Blackness_ »,
1. [HSL](https://en.wikipedia.org/wiki/HSL_and_HSV) stands for « _Hue, Saturation &amp; Lightness_ » also refered to as **HSV** (_Hue, Saturation &amp; Value_) or **HSB** (_Hue, Saturation &amp; Brightness_),
1. [RGB](https://en.wikipedia.org/wiki/RGB_color_model) stands for « _Red, Green &amp; Blue_ ».

> _The know **CMYK** (Cyan, Majenta, Yellow &amp; Black) model refers to ink colors required in [(four) color (printing) process](https://en.wikipedia.org/wiki/CMYK_color_model). This model is NOT compatible to screen devices there for irrelevant for CSS purposes._
>
> _Visit my «[Sass Colors](/martindubenet/wed-dev-design/wiki/css-%E2%80%A2-SASS.scss-preprocessor/_edit#colors)» documentation to know how to use **Sass native functions** to edit your color `$variables` via Sass `color.$parameters()`._


### HSL model

> « **_The best color model for (CSS) developers_** » _according to_ [Kevin Powell
](https://www.youtube.com/watch?v=Ab9pHqhsfcc)

#### CSS

HSL

> `{ hsl(` HUE`°`, Saturation`%`, Lightness`%` `); }`<br/>
> `{ hsl(` HUE`°` Saturation`%` Lightness`%` `) }`<br/>
> `{ hsl(` HUE`deg` Saturation`%` Lightness`%` `) }`

```
{ hsl( 0, 100%, 100%) }
{ hsl( 0 100% 100%) }
{ hsl( 0deg, 100%, 100%) }
```

> `{ hsla(` HUE`°`, Saturation`%`, Lightness`%`, Alpha`%` `) }`<br/>
> `{ hsla(` HUE`°` Saturation`%` Lightness`%` `/` Alpha`%` `) }`<br/>
> `{ hsla(` HUE`deg`, Saturation`%`, Lightness`%`, Alpha`%` `) }`

```
{ hsla( 0, 100%, 100%, 100%) }
{ hsla( 0 100% 100% / 100%) }
{ hsla( 0deg, 100%, 100%, 100%) }
```

#### HUE color scale

![HUE color scale](https://i.imgur.com/CyNX7JY.png)

HUE values are based on the 360° HSB color wheel.

![HSB color wheel](https://i.imgur.com/Yr6yoXU.png)

#### HSL relative lightness color variable : [_Comming but not yet_](https://www.w3.org/standards/history/css-color-5)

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