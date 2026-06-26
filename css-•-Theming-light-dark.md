
Requirements:
1. `<meta name="color-scheme" content="light dark" />` : Declare this meta within the `<head>`, before any stylesheets is gets loaded in the DOM.
1. `:root { color-scheme: light dark; }` : Add this line with your before your set of CSS variables.
1. `color: light-dark(#333, #efe);` : Declare the differences.

&nbsp;

## Meta [name="color-scheme"](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/color-scheme)

Multiple color schemes indicates that the first scheme is preferred by the document, but that the second scheme is acceptable if the user prefers it.
```html
<html lang="…">
   <head>
      …
      <meta name="color-scheme" content="light dark" />
      <link rel="stylesheet" href="*.css" />
```

&nbsp;

## CSS [root color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) declaration
```css
:root {
  color-scheme: light dark;
  …
}
```

&nbsp;

## Declare each [light-dark()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/light-dark) style differences
```css
body {
  color: light-dark(#333b3c, #efefec);
  background-color: light-dark(#efedea, #223a2c);
}
```