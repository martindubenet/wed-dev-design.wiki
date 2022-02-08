> _Usefull and valid HTML markup that should be used more often_

&nbsp;

## Valid anchors and controllers without an `href` attribute

Instead of polluting the HTML with **invalid _HREF_ attribute** values like `href="#"` or `href="javascript:…"` in order to show a pointer cursor, since **this is a styling issue**, you should use a [W3 valid HTML markup](https://www.w3.org/TR/wai-aria-practices-1.1/examples/button/button.html#rps_label):

```html
<a role="button" tabindex="0" aria-pressed="false" class="btn">
    Pointing cursor buttons
</a>
<a role="button" tabindex="0" aria-pressed="false"> 
    Underlined + Pointing cursor links
</a>

```

To make it look clickable rely on this CSS:

```css
a[role="button"][tabindex="0"] {
    cursor: pointer;
    text-decoration: none;
}
a[role="button"][tabindex="0"][aria-pressed="false"]:not(.btn) {
    text-decoration: underline;
}
```

&nbsp;

## HTML5 native accordion : `<details>`+`<summary>`
The `<details>` HTML element creates a disclosure widget in which information is visible only when the widget is toggled into an "_open_" state. An string or inline HTML tags must be provided wrapped in `<summary>` element located within the `<details>` container. - ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details))

Basic HTML
```html
<details>
  <summary>Controller</summary>
  Lorem ipsum
</details>
```
Basic style
```css
details { boder-left: 2px solid blue; }
details[open] { border-left-color: green; }
```
> _See an [interactive example in this CodePen](https://codepen.io/Gintoki006/pen/gQpjmy)_



&nbsp;

## `mailto`

Clicking on a `href="mailto:someone@example.com"` launch the user's default email application as set on his device and starts un new E-mail addressed to «_someone@example.com_».

But we can also code other parameters using those `mailto` like in this example:
```
<a href="mailto:someone@example.com?cc=someoneelse@example.com, another@example.com&bcc=lastperson@theirsite.com&subject=Big%20News&body=Body-goes-here">Click to Email</a>
```
1. Seperators:
   1. `?` : Required as the first seperator.
   1. `&` : Seperates any additionnal parameter after the first one.
   1. `, ` : Comma + white-space seperates an array of emails.
   1. `%20` : Replace white spaces in URLs.
1. Fields
   1. `cc=` : **CC** (_Carbon Copy_).
   1. `bbc=` : **BCc** (_Blind Carbon Copy_) or **CCi** in French.
   1. `subject=` : **Subject**.
   1. `body=` : **Email body**.


&nbsp;

## `tabindex`

The tabindex attribute allow a manipulation of the **focus** on DOM elements using **tab key** `[↦]` on the keyboard.

1. Google Developers fundamentals ➥ Focus order : [tabindex](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex)
1. Mozilla Developers ➥ Global attribute : [tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex)


&nbsp;

## `accesskey`

This attribute allow us to set a **keyboard shortcut** combination associated with the browser that we use. See each [browser’s shortcut on Wikipedia](https://en.wikipedia.org/wiki/Access_key) for a reference.

**Bootstrap** use it as a feature of their [v.5 documentation](https://blog.getbootstrap.com/2020/11/11/bootstrap-5-alpha-3/#docs-improvements)

![How Bootstrap layed out `accesskey` instructions for their users](https://i.imgur.com/ysKvUeF.png)

## `<title>` tag VS `title` attribute

![HTML title tag](https://i.imgur.com/8xIuV0t.png)

The [`<title>…</title>` tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title) is for naming the HTML document. The only valid location is within the HTML `<head>` tag and only one.

![HTML title attribute](https://i.imgur.com/CijWjMP.png)

The [`title="…"` global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/title) contains text representing advisory information related to the element it is declared on. It can be used as needed within a same HTML `<body>` tag, but only one attribute per tag is valid.



&nbsp;

## Vanilla markup ready for copy/pasting

### HTML document

> `<html dir="rtl" lang="ar">` : _For persian (arabic) and other **«Right To Left» languages** WC3 requires to set the dir attribute on the HTML tag_.

```html
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Page Title</title>
	<meta name="description" content="Page_Descrition">
</head>
<body>
	<header>
		<nav aria-label="primary navigation">
			<a href="/home">Home</a>
		</nav>
	</header>
	<main>
		<h1>Page Title</h1>
		<img srcset="image-highrez-1400w.jpg 1400w, image-midrez-900w.jpg 900w" src="https://via.placeholder.com/150" alt="Placeholder">
		<p>Paragraph text</p>
	</main>
</body>
</html>
```

### Tables data grids

```html
<table role="grid" cellpadding="0" cellspacing="0" align="center">
    <caption>Describe what this table is about</caption>
    <thead>
        <tr>
            <th scope="col" valign="middle">Table heading col.1</th>
            <th scope="col" valign="middle">Table heading col.2</th>
        </tr>
    </thead>
    <tfoot>
        <tr>
            <td colspan="2">Table footer joined cells</td>
        </tr>
    </tfoot>
    <tbody>
        <tr>
            <th scope="row">Table body col.1, row heading</th>
            <td rowspan="2">Table body col.2 joined with the cell of the next row below</td>
        </tr>
        <tr>
            <th scope="row">Table body col.1, row heading</th>
        </tr>
    </tbody>
</table>
```


&nbsp;

## References

* [Dive Into HTML5](http://diveintohtml5.info/)
* 1idweb Sandboxes
   * [type-html5](http://1idweb.com/doc/sandbox/type-html5.php)
   * [type-xhtml-trans](http://1idweb.com/doc/sandbox/type-xhtml-trans.html)
   * [type-html4](https://1idweb.com/doc/sandbox/type-html4.shtml)
   * [email-XHTML](https://1idweb.com/doc/sandbox/email-XHTML.html)


&nbsp;

&nbsp;
