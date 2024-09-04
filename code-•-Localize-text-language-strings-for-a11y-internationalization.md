&#91;&nbsp; _Localize text language strings_  &nbsp;&#93;&#91;&nbsp; [Common UI strings](/martindubenet/contents/wiki/translation-•-Common-UI-strings-•-en_CA-—-fr_CA-—-fr_FR)  &nbsp;&#93;&#91;&nbsp; [Script languages syntaxes](/martindubenet/wed-dev-design/wiki/mvc-•-Compare-script-languages-syntaxes)  &nbsp;&#93;

# Localize text language strings


&nbsp;

## Translation tools

1. [**PoEdit**](https://poedit.net/) : Translation editor for `.po` files.
1. [Le grand dictionnaire terminologique](), or _GDT_, is an official product of the Government of Québec agency « _Office de la langue française_ » which is very good at proposing the equivalence of English technical terms in the **official** (_you can't get more official than that_) **French Canadian** (fr_CA) language, which in many cases contains fewer semantic English words than the French of France (fr_FR).
1. [Google Translate](https://translate.google.com/?hl=fr)
1. [DeepL Translator](https://www.deepl.com/) for **Windows** OS and/or [Linguee](https://www.linguee.com/) for **iOS or Android** OS devices, both are German made products that translate many European languages for free in. They do offer an optional payed _PRO_ version but it is not required.


&nbsp;

## “_A11y_” stands for “_Accessibility_”

A numeronym is a number-based word with **11 for the number of letters** between the letters <kbd>a</kbd> and <kbd>y</kbd>. « **#a11y** » often appears on social media platforms like Twitter because space is limited and every character counts.

* [a11yproject.com](https://www.a11yproject.com/) a community-driven effort to make digital accessibility easier.

### A11y Checklist for WCAG v2.2

* [a11yproject.com/checklist/](https://www.a11yproject.com/checklist/)

> _This checklist uses [The Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/) as a reference point. The WCAG is a shared standard for web content accessibility for individuals, organizations, and governments._

#### ➥ [Content](https://www.a11yproject.com/checklist/#content)

* Use plain language and avoid complexe syntax like figures of speech, idioms, and complicated metaphors.
   * [Reading Level](https://www.w3.org/WAI/WCAG22/Understanding/reading-level.html)
* Make sure that `<button>`, `<a>`, and `<label>` element text string is unique and descriptive.
   * [Info and Relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html)

#### ➥ [Global code](https://www.a11yproject.com/checklist/#global-code)

* Use a `lang` attribute on the `<html>` element.
* Provide a unique `<title>` for each page or view.
* Ensure that viewport zoom is NOT disabled.
   * [Resize text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)
* Use landmark elements (_semantic HTML_) to indicate important content regions.
   * [Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html)
* Ensure a linear content flow (<kbd>Tab</kbd> key navigation complacency).

#### ➥ [Keyboard](https://www.a11yproject.com/checklist/#keyboard)

* Make sure there is a visible `:focus` (CSS) style for interactive elements that are navigated to via « <kbd>Tab</kbd> key navigation » on keyboard input.
   * [Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)
* Validate that « <kbd>Tab</kbd> key navigation » focus order matches the visual layout.
   * [Meaningful Sequence](https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html)
* Remove invisible focusable elements.
   * [Focus Order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html)

#### ➥ [Images](https://www.a11yproject.com/checklist/#images)

* Make sure that all `<img>` elements have an `alt` (_alternative text_) attribute.
   * [Non-text Content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html)
* Make sure that decorative images (unrelated to content) use `alt=""` attribute with a **_null_ values**.

#### ➥ [Headings](https://www.a11yproject.com/checklist/#headings)

* Use heading elements to introduce (semantic) content, **NOT for (`font-weight` and `font-size`) style**.
* Don't skip heading levels.
   > This is why good design systems comes with CSS class like « `.h2 {}` » allowing us to use `<h3 class="h2">` where is this example the tag `<h3>` is for the document's semantic and the class `.h2` for styling purposes.

&nbsp;

&nbsp;
