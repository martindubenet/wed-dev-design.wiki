> _Usefull and valid HTML markup that should be used more often_



&nbsp;

## Best practices

### Use available ARIA attributes for your hooks
* `aria-pressed="true/false"` for a toggle switch,

### Anchors and scroll-to UX

#### URL fragment text directives
More then a simple anchor in the page, text directive « `#:~:text=` », proposed by [W3C since 2023](https://wicg.github.io/scroll-to-text-fragment/), add support for specifying a text snippet in the URL fragment. When navigating to a URL with such a fragment, the user agent can quickly emphasise and/or bring it to the user’s attention.

> In this example clicking this URL will (1) redirect to, (2) scroll down to and (3) highlight the text string « _Six Sigma ideas_ » in the page : https://en.wikipedia.org/wiki/Six_Sigma#:~:text=Six%20Sigma%20ideas

#### Valid anchors and controllers without an `href` attribute

Instead of polluting the HTML with **invalid _HREF_ attribute** values like `href="#"` or `href="javascript:…"` in order to show a pointer cursor, since **this is a styling issue**, you should use a [W3 valid HTML markup](https://www.w3.org/TR/wai-aria-practices-1.1/examples/button/button.html#rps_label):

```html
<a role="button" aria-pressed="false"> 
    Underlined + Pointing cursor links
</a>
<a role="button" aria-pressed="false" class="btn">
    Pointing cursor buttons
</a>
<button type="button" aria-pressed="false">
    Pointing cursor buttons
</button>

```

To make it look clickable rely on this CSS:

```css
a[role="button"] {
    cursor: pointer;
    text-decoration: none;
}
a[role="button"][aria-pressed="false"]:not(.btn)
button[aria-pressed="false"] {
    text-decoration: underline;
}
```

### Content editable attribute
If `contenteditable="true"` is declared, the browser modifies its widget to allow editing. A 2nd `true` value, `plaintext-only` is available if you want to strip any formatting on the pasted text contents.
```html
<div contenteditable="plaintext-only">…</div>
```

### Clickable « Mail to » and telephone links

#### `tel:`
Fill in the (North American) 10 digits phone number, including regional code, **without any punctuation**.
> ```html
> <a href="tel:1234567890" role=button title="Click to call">
>     (123) 456-7890
> </a>
> ```

#### `mailto:`
Clicking on a `href="mailto:someone@example.com"` launch the user's default email application as set on his device and starts un new E-mail addressed to «_someone@example.com_».

Simple email
> ```html
> <a href="mailto:someone@example.com" role=button>
>     Click to Email
> </a>
> ```
But we can also code other parameters using those `mailto` like in this example:
> ```html
> <a href="mailto:someone@example.com?cc=someoneelse@example.com,
>   another@example.com&bcc=lastperson@theirsite.com&subject=Big%20News&body=Body-goes-here"
>   role=button>
>     Click to Email
> </a>
> ```
> 1. Seperators:
>    1. `?` : Required as the first seperator.
>    1. `&` : Seperates any additionnal parameter after the first one.
>    1. `, ` : Comma + white-space seperates an array of emails.
>    1. `%20` : Replace white spaces in URLs.
> 1. Mail Fields:
>    1. `cc=` : **CC** (_Carbon Copy_).
>    1. `bbc=` : **BCc** (_Blind Carbon Copy_) or **CCi** in French.
>    1. `subject=` : **Subject**.
>    1. `body=` : **Email body**.



### `accesskey`

This attribute allow us to set a **keyboard shortcut** combination associated with the browser that we use. See each [browser’s shortcut on Wikipedia](https://en.wikipedia.org/wiki/Access_key) for a reference.

**Bootstrap** use it as a feature of their [v.5 documentation](https://blog.getbootstrap.com/2020/11/11/bootstrap-5-alpha-3/#docs-improvements)

![How Bootstrap layed out `accesskey` instructions for their users](https://i.imgur.com/ysKvUeF.png)

### `tabindex`

The tabindex attribute allow a manipulation of the **focus** on DOM elements using **tab key** `[↦]` on the keyboard.

1. Google Developers fundamentals ➥ Focus order : [tabindex](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex)
1. Mozilla Developers ➥ Global attribute : [tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex)



&nbsp;

## Advance HTML for UI

### Accordion HTML5 native tags : `<details>`+`<summary>`
The `<details>` HTML element creates a disclosure widget in which information is visible only when the widget is toggled into an "_open_" state. An string or inline HTML tags must be provided wrapped in `<summary>` element located within the `<details>` container. - ([MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details))
> HTML
> ```html
> <details>
>   <summary>Controller</summary>
>   Lorem ipsum
> </details>
> ```
> CSS
> ```css
> details { boder-left: 2px solid blue; }
> details[open] { border-left-color: green; }
> ```
> _See an [interactive example in this CodePen](https://codepen.io/Gintoki006/pen/gQpjmy)_

### Dialogs

* https://blog.webdevsimplified.com/2023-04/html-dialog/



### Filters
Use the `<search>` tag to contain filter and search forms in the DOM and consistent `accesskey` on your buttons
`<search><form action="…">…</form></search>`
> ```html
> <search class="filter">
>   <h2>Filter by criteria</h2>
>   <form action="…">
>     <fieldset>…</fieldset>
>     <fieldset class="action">
>       <button type="submit" accesskey="s" title="Submit [S]"><span aria-label="Confirm your selection">✅</span></button>
>       <button type="reset" accesskey="r" title="Reset [R]"><span aria-label="Reset all fields">❌</span></button>
>     </fieldset>
>   </form>
> </search>
> <article>
>   <h2>Your selection</h2>
>   …
> </article>
> ```

### [Mark](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/mark)
The `<mark>`**highlight**`</mark>` tag is for highlighting inline text with a Yellow `background-color`. The color can be managed by CSS.

### [Meter](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meter)
It share the same UI as the `<progress>` but is for displaying volumes or quantities of content (scalar value within a known range or a fractional value).


> ```html
> <label for="fuel">Fuel level:</label>
> <meter id="fuel" min="0" max="100" low="33" high="66" optimum="80" value="50">at 50/100</meter>
> ```

### [Popover modals](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/popover) : `popovertarget`+`popover id`

Note that both **`popover`** attributes and **`<dialog>`** tags refers to modal windows but their usage differs.

> ```html
> <button popovertarget="my-popover">Call To Action</button>
> <div popover id="my-popover">
>    …
> </div>
> ```

### Portal for a static preview of a website
`<portal>` enables the embedding of another HTML page into the current one **like `<iframe>` do but without allowing interactivity** with the DOM of that embedded page.

Portals are given a default label which is the `<title>` attribute content of the embedded page. If no title is present the visible text in the preview is concatenated to create a label. The [aria-label](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label) attribute can be used to override this.
> ```html
> <portal id="exampleportal" src="https://example.com/"></portal>
> ```

### [Progress bar](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress)
> ```html
> <label for="file">File progress:</label>
> <progress id="file" max="100" value="70">70%</progress>
> <!-- OR -->
> <progress id="file" max="100" value="70" aria-valuenow="70%" />
> ```

### [Nested parts using `exportparts`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/exportparts)
> ```html
> <template id="ancestor-component">
>   <nested-component exportparts="part1, part2, part5"></nested-component>
> </template>
> ```


### Table as data grids

> ```html
> <table role="grid" cellpadding="0" cellspacing="0" align="center">
>     <caption>Describe what this table is about</caption>
>     <thead>
>         <tr>
>             <th scope="col" valign="middle">Table heading col.1</th>
>             <th scope="col" valign="middle">Table heading col.2</th>
>         </tr>
>     </thead>
>     <tfoot>
>         <tr>
>             <td colspan="2">Table footer joined cells</td>
>         </tr>
>     </tfoot>
>     <tbody>
>         <tr>
>             <th scope="row">Table body col.1, row heading</th>
>             <td rowspan="2">Table body col.2 joined with the cell of the next row below</td>
>         </tr>
>         <tr>
>             <th scope="row">Table body col.1, row heading</th>
>         </tr>
>     </tbody>
> </table>
> ```

### [Template slots](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/slot)
Part of the [Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components) technology suite, `<slot>` is a child element of a `<template>` tag. It gives the flexibility to group separate DOM trees, populated with their unique contents, and present them together. Read about [_Using templates and slots_](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_templates_and_slots).
> ```html
> <template id="my-list">
>   <style>…</style>
>   <h3>List title</h3>
>   <slot name="list-item">First item</slot>
>   <slot name="list-item">Second item</slot>
> </template>
> ```
> _Note that the above example is a poor semantic. It would be better looping `<li>item</li>` within a `<ul for>`._


&nbsp;


## `<title>` tag VS `title` attribute

![HTML title tag](https://i.imgur.com/8xIuV0t.png)

The [`<title>…</title>` tag](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title) is for naming the HTML document. The only valid location is within the HTML `<head>` tag and only one.

![HTML title attribute](https://i.imgur.com/CijWjMP.png)

The [`title="…"` global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/title) contains text representing advisory information related to the element it is declared on. You could call them a sort of « **_Alt Text Tooltip_** », although this term will never be promoted as this officially.

This attribute can be used as needed within a same HTML `<body>` tag, but only one attribute per tag is valid.

### Accessibility `aria-label` VS `title`

It is important to know that because of the unsuported `:hover` state on touchscreen devices, these attributes are today seen as deprecated. The WCAG accessibility good practices is to replace the use of `title` by the `aria-label` attributes. Doing so is bether for **Screen Reader devices** support but you loose the practicle native **tooltip** for all your other users.

![Native tooltip](https://i.imgur.com/HGAFIH0.jpg)

> [Ignatius Bagussuptra came up with this CSS (kinda) hack](https://mauss.dev/posts/aria-label-vs-title-attribute) to add a tooltip to display the text string (value) of an `aria-label` meta attribute as a native tooltip like the obsolete `title` allow us.
> 
> ```CSS
> /* arrow pointing to the element */
> [aria-label]::before {
>   content: '';
>   opacity: 0;
>   pointer-events: none;
>   position: absolute;
> 
>   /* customize this yourself */
>   bottom: -0.2rem;
>   left: 2.5rem;
>   border-right: 0.5rem solid transparent;
>   border-bottom: 0.5rem solid rgb(48, 64, 81);
>   border-left: 0.5rem solid transparent;
>   transition: opacity 0.2s;
> }
> /* tooltip text container */
> [aria-label]::after {
>   content: attr(aria-label);
>   z-index: 1;
>   opacity: 0;
>   pointer-events: none;
>   position: absolute;
> 
>   /* customize this yourself */
>   bottom: 0;
>   left: 0;
>   display: flex;
>   padding: 0.25rem 0.375rem;
>   border-radius: 0.25rem;
>   transition: opacity 0.2s;
>   transform: translateY(100%);
>   background-color: rgb(48, 64, 81);
>   color: white;
> }
> /* only show the tooltip on hover */
> [aria-label]:hover::after,
> [aria-label]:hover::before {
>   opacity: 1;
>   pointer-events: auto;
> }
> ```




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
