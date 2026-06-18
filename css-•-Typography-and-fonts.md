&#91;&nbsp; [Designing fonts](https://github.com/martindubenet/contents/wiki/Typography-lexicon-for-font-designers)  &nbsp;&#93;&#91;&nbsp; _Coding fonts_  &nbsp;&#93;


### CSS shorthand cheatsheet

```css
body {
  font:  font-style  font-variant  font-weight  font-size/line-height  font-family;
  font:  italic      small-caps    normal       13px/1.5               Arial, sans-serif;
}
```




&nbsp;

## Web fonts providers

1. https://fonts.google.com/
1. https://fontsource.org/



&nbsp;

## CSS visual lexicon

![4x Technical typography spacing references](https://i.ibb.co/vCJbXWD2/Typography-spacing-lexicon.png)

| Reference | CSS property | English printing terms | French printing terms
| :---: | :--- | :--- | :---
|**A**| `line-height` | Leading | Interligne
|**B**| `font-size` | Font size | Corps du charactères
|**C**| `vertical-align` | Baseline shift | Ligne de base
| **D**| `letter-spacing` | Tracking<br/>Kerning | Crénage
|| `margin-bottom` | Buttom gutter | Justification de paragraphe
|| `text-align: left/right`<br>`flex-direction: flex-start/flex-end`<br>`justify-content: flex-start/flex-end` | Left or Right justified. | Justifié à gauche ou à droite.


### What is `em` !?
![1em typography reference](https://i.ibb.co/W4hQs6mD/1em-typography-reference.png)<br/>
This is a relative length unit that dynamically adapts to the font size. A value in `em` is relative to the width of the capital letter `M` in the assigned font family.

#### Differentiating `rem` from `em`
While the `em` size value is based on the last `font-size` value inherited from its parent, the [**`rem`** (_**R**elative em_)](https://www.sitepoint.com/understanding-and-using-rem-units-in-css/) value is relative to the base font size value assigned to the root `<body>` tag of an HTML document. The latter offers the advantage of not being affected by the laborious cascade of complex stylesheets, thus providing better adherence to original approved mockups.

> _**More**_<br/>
> _To learn more about typography read my [designer oriented documentation **here**](/martindubenet/contents/wiki/Typography-lexicon-for-fonts)._




&nbsp;

&nbsp;
