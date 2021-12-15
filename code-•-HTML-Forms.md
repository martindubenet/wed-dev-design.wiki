
## Accesskey 👍

Use [accesskey attributes](https://www.w3schools.com/tags/att_accesskey.asp) everywhere you can. This is a MUST DO practice for webapps or on any controls that are repetitives.

> _So far only **Firefox** browser requires a combination of 3 keys_ [**Alt**]+[**Shift**]+[`accesskey`]. _All the other browsers requires only 2 keys_ [**Alt**]+[`accesskey`].

* `<input type="search" accesskey="f" title="F">`
* [**Alt**]+[**f**]

When using accesskeys it would be wise to add a footnote or a dedicated help page where you explain how to use this feature.

> _Link to a [plain HTML page to test basic usages of different accesskeys](http://www.martindube.net/doc/poc/html-accesskeys/) attribute within the context of a webapp._

## Tabindex 👎

Do **NOT use tabindex** (_in regular websites_). This is confusing with the natural DOM reading order of a document and results in more bad then good. But, maybe in specific contexts **like a webapp**, this feature can be useful.

If you really need it here is a Google Dev tutorial about [_controlling focus with `tabindex` attribute_<br>![teaser](https://i.ytimg.com/vi/Pe0Ce1WtnUM/hqdefault.jpg)](https://youtu.be/Pe0Ce1WtnUM)


