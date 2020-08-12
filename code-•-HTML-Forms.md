
## Accesskey 👍

Use [accesskey attributes](https://www.w3schools.com/tags/att_accesskey.asp) everywhere you can. This is a MUST DO practice for webapps or on any controls that are repetitives.

> _So far only **Firefox** browser requires a combination of 3 keys_ [**Alt**]+[**Shift**]+[`accesskey`]. _All the other browsers requires only 2 keys_ [**Alt**]+[`accesskey`].

* `<input type="search" accesskey="f">`
* [**Alt**]+[**f**]

## Tabindex 👎

Do **NOT use** tabindex. This is confusing with the natural DOM reading order of a document and results in more bad then good.