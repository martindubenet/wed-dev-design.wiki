### CSS nomenclature

![CSS lexicon](https://i.imgur.com/34J0msJ.png)

```
:root {
  --value: #FEFEFE;
}
selector {
  property: var(--value);
}
```


<p>&nbsp;</p>

## Utility classes

Parfois nommés «_**helper classes**_», les _**utility classes**_ sont très performants non seulement pour la rapidité du **rendu du _DOM_** (ou «_page loading_»), mais aussi pour la productivité des développeurs. Cette méthode utilise une multitude de micro-class CSS explicites, à fonction unique, sur l’élément dans le DOM. De par leur nomenclature « _human readable_ » le dévelopeur n’a pas à fouiller dans les stylesheets pour comprendre le style associé à ces micro-class.

### Tail Wind library

> _A utility-first CSS framework packed with classes like `flex`, `pt-4`, `text-center` and `rotate-90` that can be composed to build any design, directly in your markup._

* [tailwindcss.com](https://tailwindcss.com/)



<p>&nbsp;</p>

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



<p>&nbsp;</p>

## Stuff I keep forgetting

### Font shorthand

`font-size` and `font-family` are the minimum requirement for the shorthand to work, otherwise it'll just be a syntax error and do nothing.

```
* {
    font:  font-style  font-variant  font-weight  font-size/line-height  font-family;
}
```

### Accesskey attribute layout

This attribute allow us to set a **keyboard shortcut** combination associated with the browser that we use. See each [browser’s shortcut on Wikipedia](https://en.wikipedia.org/wiki/Access_key) for a reference. **Bootstrap** use it as a feature of their [v.5 documentation](https://blog.getbootstrap.com/2020/11/11/bootstrap-5-alpha-3/#docs-improvements). See [how they integrated it](https://i.imgur.com/ysKvUeF.png).

```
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

### At root

```
@at-root #{&} { … }
```
* https://sass-lang.com/documentation/at-rules/at-root


### At media queries

```
// Responsive breakpoint values based on Bootstrap Grid
@media screen (min-width: 320px) { … } // mobile phone first but including ALL other screen devices
@media only screen and (max-width: 575px) { … } // mobile phone only (excluding giant phones in landscape orientation)
@media screen (min-width: 576px) { … } // mobile tablets and others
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
* https://developer.mozilla.org/fr/docs/Web/CSS/@media
* https://www.w3schools.com/cssref/css3_pr_mediaquery.asp
* https://css-tricks.com/snippets/css/media-queries-for-standard-devices/
* https://www.emailonacid.com/blog/article/email-development/emailology_media_queries_demystified_min-width_and_max-width/

#### Media Speech

1. [Web Speech API Specification](https://w3c.github.io/speech-api/speechapi.html)
2. [The SpeechRecognition Interface](https://w3c.github.io/speech-api/speechapi.html#speechreco-section)
3. [The SpeechSynthesis Interface](https://w3c.github.io/speech-api/speechapi.html#tts-section)
4. [Voice Driven Web Apps: Introduction to the Web Speech API](https://developers.google.com/web/updates/2013/01/Voice-Driven-Web-Apps-Introduction-to-the-Web-Speech-API)

* https://css-tricks.com/lets-talk-speech-css/
* https://developers.google.com/web/updates/2014/01/Web-apps-that-talk-Introduction-to-the-Speech-Synthesis-API
* https://cloud.google.com/speech-to-text/docs/best-practices
* http://www.moreawesomeweb.com/demos/speech_translate.html


### Break line within CSS content

To generate a `<br>` effect within a `content` string you need :

1. Set `white-space: pre;`.
2. Use the escaping character `\A` as a break line character.

```
.css-text:after {
    content: 'First row \A second row';
    white-space: pre;
}
```

### Disable a Click Event

The [pointer-events](https://www.w3schools.com/cssref/css3_pr_pointer-events.asp) property set whether or not an element should react to pointer events

```
.disabled,
*[disabled] {
    pointer-events: none;
    cursor: auto;
}
```


### Quotation marks for latin characters

> _The language pseudo selector_ [`:lang`](https://developer.mozilla.org/en-US/docs/Web/CSS/:lang) _is very useful for styling multi-lingual websites. It takkle the two first characters set in the parent HTML attribute (or meta) `lang` anywhere in the DOM structure. If any it reads all up to the (HTML5 required)_ `<html lang="fr-CA">` _declaration. The best of all, we don't need to replicate the DOM structure within our CSS alowing for a much cleaner stylesheet code._

French and Spanish commonly use a different set opening/closing character for quotation marks: ` «&nbsp; `…` &nbsp;» ` instead of ` “ `…` ” `.

```
q {
	&:before {
		content: '\201c';
	}
	&:after {
		content: '\201d';
	}
	&:lang(es),
	&:lang(fr) {
		&:before {
			content: '\00ab\0020';
		}
		&:after {
			content: '\0020\00bb';
		}
	}
}
```


### Shadow

* https://css-tricks.com/snippets/css/css-box-shadow/

```
* {
    box-shadow:   x  y  blurRadius  spreadRadius  hexColor;
    text-shadow:  x  y  blurRadius  hexColor;
}
```

### Text orientation : Writing modes

This is very useful on tight `<thead>` layout where you can't trunkate titles. Simply aligning them vertically saves you so much space on a row!

```
writing-mode: vertical-lr;

// default is
writing-mode: initial;
```


### Triangle shapes

* https://css-tricks.com/the-shapes-of-css/

```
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


### Remove glowing on clicked controls in Chrome (and Webkit)

```
a,
button {
    &:focus {
        outline: none;
    }
}
```


<p>&nbsp;</p>

## SVG fill vs Background-color

Background-color property is supported for the `<svg>` tag itself. NOT for the child tags within the SVGs.
To assign background colors SVGs use the `fill` property. This is supported for about any child tags within SVGs (ex: `<path class="any" fill="…"`)

This works for inline SVG and JavaScript injected SVGs. **But NOT for CSS** ~{ background-image: url(*.svg) }~

```
svg.icon {
	background-color: transparent;
	//
	path {
		fill: Red;
	}
	.any {
		fill: transparent;
	}
}
```
