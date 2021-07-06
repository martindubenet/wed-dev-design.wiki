> _Usefull and valid HTML markup that should be used more often_

<p>&nbsp;</p>

## Valid anchors and controllers without an `href` attribute

Instead of polluting the HTML with **invalid _HREF_ attribute** values like `href="#"` or `href="javascript:…"` in order to show a pointer cursor, since **this is a styling issue**, you should use a [W3 valid HTML markup](https://www.w3.org/TR/wai-aria-practices-1.1/examples/button/button.html#rps_label):
```html
<a role="button" tabindex="0" aria-pressed="false" class="btn">
    Pointer
</a>
<a role="button" tabindex="0" aria-pressed="false"> 
    Underlined + Pointer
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
I’m not a fan of selecting something based on a negative approach at such a high level but in this case the CSS pseudo-class `:not()` is literally what we are trying to achieve; Selecting all link that don't have HREF (without referring to a specific class in the DOM).


<p>&nbsp;</p>

## `tabindex`

The tabindex attribute allow a manipulation of the **focus** on DOM elements using **tab key** `[↦]` on the keyboard.

1. Google Developers fundamentals ➥ Focus order : [tabindex](https://developers.google.com/web/fundamentals/accessibility/focus/using-tabindex)
1. Mozilla Developers ➥ Global attribute : [tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex)


<p>&nbsp;</p>

## `accesskey`

This attribute allow us to set a **keyboard shortcut** combination associated with the browser that we use. See each [browser’s shortcut on Wikipedia](https://en.wikipedia.org/wiki/Access_key) for a reference.

**Bootstrap** use it as a feature of their [v.5 documentation](https://blog.getbootstrap.com/2020/11/11/bootstrap-5-alpha-3/#docs-improvements)

![How Bootstrap layed out `accesskey` instructions for their users](https://i.imgur.com/ysKvUeF.png)

<p>&nbsp;</p>

# Vanilla markup ready for copy/pasting

### Tables data grids

```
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