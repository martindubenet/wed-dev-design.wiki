
## Accesskey 👍

Use [accesskey attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/accesskey) everywhere you can. This is a MUST DO practice for webapps or on any controls that are repetitives.

> _So far only **Firefox** browser requires a combination of 3 keys_ [**Alt**]+[**Shift**]+[`accesskey`]. _All the other browsers requires only 2 keys_ [**Alt**]+[`accesskey`].

* `<input type="search" accesskey="f" title="F">`
* [**Alt**]+[**f**]

When using accesskeys it would be wise to add a footnote or a dedicated help page where you explain how to use this feature.

> _Link to a [plain HTML page to test basic usages of different accesskeys](http://www.martindube.net/doc/poc/html-accesskeys/) attribute within the context of a webapp._

![Github showes the it's search accesskey in the header](https://i.imgur.com/pU1uW6g.png)

&nbsp;

## Tabindex 👎

Do **NOT use tabindex** (_in regular websites_). This is confusing with the natural DOM reading order of a document and results in more bad then good. But, maybe in specific contexts **like a webapp**, this feature can be useful.

If you really need it here is a Google Dev tutorial about [_controlling focus with `tabindex` attribute_<br>![teaser](https://i.ytimg.com/vi/Pe0Ce1WtnUM/hqdefault.jpg)](https://youtu.be/Pe0Ce1WtnUM)


&nbsp;

## Field navigation UX

### Interactive animations

1. This [custom **radio button** style (_CSS only_)](https://codepen.io/manabox/pen/raQmpL) generates a smooth animation over valid accessibility controls by [Mana](https://codepen.io/manabox).
1. The new (_~focus-ring~_) [**focus visible** (`:focus-visible`)](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) CSS pseudo-class selector, part of the level 4 specifications, that you can implement using either this [polifill of the same name](https://github.com/WICG/focus-visible) or [_What Input_](https://github.com/ten1seven/what-input) from Github until browsers [supports it](https://caniuse.com/?search=focus%20visible).
1. [Ripple effect](https://material.io/develop/web/supporting/ripple) used on **buttons** from Material Design.

### Roving focus

The purpose is to restore the focus on selected radio buttons (boolean fields) to give an efficient UX for tab navigation users. This [proposed “_roving tabindex_” custom technic from this Google Dev tutorial](https://www.youtube.com/watch?v=uCIC2LNt0bk) listen to **click event** to toggle the `tabindex` attribute values from `"-1"` to `"0"` on his custom defined HTML `<radio-group>` (_list_) and `<radio-button>` (_items_) elements.


&nbsp;

## Numeric input best practice

```html
<input type="text" inputmode="numeric" pattern="[0-9]+" />
```
* `type="text"` : Since only Google Chrome browser provide a UX benefit for the `type="number"` they is no real benefits.
* `inputmode="numeric"` : This enable the mobile OS numeric keyboards.
* `pattern="[0-9]+"` : The [`pattern` attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/pattern) is supported on input types of [text](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/text), [tel](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/tel), [email](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/email), [url](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/url), [password](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/password), and [search](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/search). The value `"[0-9]+"` is a regex that limits input patterns to numeric values FOR ALL BROWSERS (inluding Firefox).
* Then add a **JavaScript validation function** to prevent users from filling-in any other type of characters then numbers.
