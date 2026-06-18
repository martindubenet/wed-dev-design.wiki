## CSS shorthand

```css
body {
  font:  font-style  font-variant  font-weight  font-size/line-height  font-family;
  font:  italic      small-caps    normal       13px/150%              Arial, sans-serif;
}
```

## Typography lexicon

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

## Web fonts providers

1. https://fonts.google.com/
1. https://fontsource.org/



&nbsp;

## My font-families for web

> * `*` _Universal native OS fonts, supported in ALL 3 major Operating Systems._
> * _Ratings on a score from_ `0 > 5` _stars._ ☆☆☆☆☆
> * _All listed fonts supports latin punctuations.<br>French test string:_ `ÀÇçà haÏïtmMon-—l’éÉcoledDeGgarçon {(0>1<9)&(0123456789)}`)

| Name/Link | Readybility | Letters | Spreadsheets | Comment
| :--- | :---: | :---: | :---: | :---
| Arial* | 5 | 4 | 5 | Common but always great.
| Consolas (OS Windows) | 5 | 3 | 5 | Perfect for digits and `<code>`.
| [Fraunces](https://fonts.google.com/specimen/Fraunces) | 4 | 5 | 2 | New-York style serif. Good heading `<h*>`.
| [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) | 4 | 4 | 4
| [Inter](https://fonts.google.com/specimen/Inter) | 5 | 5 | 5 | Gemini: _The "Inter" font is one of the most popular and widely used fonts in Google Font's catalog._
| [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) | 4 | 2 | 5 | Perfect for digits and `<code>`.
| [Lexend](https://fonts.google.com/specimen/Lexend) | 5 | 5 | 5 | Proven UX
| [Noto Sans](https://fonts.google.com/specimen/Noto+Sans) | 4 | 5 | 4 | Great reading. Good for body `<p>`.
| [Outfit](https://fonts.google.com/specimen/Outfit) | 5 | 5 | 5 | Airy line-height. Rounded shapes. Elegant whit a `font-weight: 300` for body `<p>`.
| [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) | 5 | 3 | 5 | Bulky line-height. Rouded shape.
| [Roboto](https://fonts.google.com/specimen/Roboto) | 5 | 5 | 4 | _**⚠Burned!**_ Used everywhere since MATERIAL librairy exist.
| [Space Mono](https://fonts.google.com/specimen/Space+Mono) | 5 | 4 | 5 | Airy rounded shapes. Great for digits and `<code>`.
| Trebuchet MS* | 4 | 5 | 3 | Common but always great.
| Verdana* | 5 | 1 | 5 | Created especially for Spreadsheet column/row readability





&nbsp;

&nbsp;
