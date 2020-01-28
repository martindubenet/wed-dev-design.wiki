## Bootstrap (4.4) utility classes for Atomic CSS

> _The following data has been copy/pasted from the [official documentation](https://getbootstrap.com/docs/4.4/utilities/) in order to find quickly what I'm looking for._

| Context | Classes | Description |
| --- | --- | --- |
| [Borders](https://getbootstrap.com/docs/4.4/utilities/borders/) | `border`, `border-top`, `border-right`, `border-bottom`, `border-left` — `border-primary` — `rounded` VS `rounded-0` — `rounded-top`, `rounded-right`, `rounded-bottom`, `rounded-left`, `rounded-circle`, `rounded-pill` — `rounded-sm`, `rounded-lg` | Border-radius are set via the `rounded` set of classes. |
| [Clearfix](https://getbootstrap.com/docs/4.4/utilities/clearfix/) | `clearfix` ||
| [Close Icon](https://getbootstrap.com/docs/4.4/utilities/close-icon/) | `close` ||
| [Colors](https://getbootstrap.com/docs/4.4/utilities/colors/) | `text-primary` — `bg-primary text-white` — `bg-gradient-primary` — | Some of the available colors are `primary`, `secondary`, `success`, `danger`, `warning`, `info`, light`, `dark`. |
| [Display](https://getbootstrap.com/docs/4.4/utilities/display/) | `d-block`, `d-inline-block`, `d-inline` — `d-table`, `d-table-cell`, `d-table-row` — `d-flex`, `d-inline-flex` — `d-print-*`, `d-print-none` ||
| [Embeds](https://getbootstrap.com/docs/4.4/utilities/embed/) | `embed-responsive embed-responsive-16by9` on the container + on the child `<iframe class="embed-responsive-item">`| Create responsive video or slideshow embeds based on the width of the parent by creating an intrinsic ratio that scales on any device. Available ratios are `…-21by9`, `…-16by9`, `…-4by3` or `…-1by1` for squares. |
| [Flex](https://getbootstrap.com/docs/4.4/utilities/flex/) | `d-flex` OR `d-inline-flex` — `flex-row`, `flex-row-reverse` VS `flex-column`, `flex-column-reverse` — `justify-content-start`, `justify-content-end`, `justify-content-center`, `justify-content-between`, `justify-content-around` — `align-items-start`, `align-items-end`, `align-items-center`, `align-items-baseline`, `align-items-stretch` — `align-self-start`, `align-self-end`, `align-self-center`, `align-self-baseline`, `align-self-stretch` — `flex-fill` — `flex-grow-*` VS `flex-shrink-*` — `flex-wrap`, `flex-wrap-reverse`, `flex-nowrap` — `order-*` — `align-content-start`, `align-content-end`, `align-content-center`, `align-content-between`, `align-content-around` ||
| [Float](https://getbootstrap.com/docs/4.4/utilities/float/) | `float-right`, `float-sm-left` — `float-none` | Toggle floats on any element, across any breakpoint, using the responsive float utilities. |
| [Image Replecement](https://getbootstrap.com/docs/4.4/utilities/image-replacement/) | `text-hide` | Use the .text-hide class to maintain the accessibility and SEO benefits of heading tags, but want to utilize a background-image instead of text. |
| [Overflow](https://getbootstrap.com/docs/4.4/utilities/overflow/) | `overflow-auto` — `overflow-hidden` ||
| [Position](https://getbootstrap.com/docs/4.4/utilities/position/) | `position-absolute`, `position-fixed`, `position-relative`, `position-static`, `position-sticky` — `fixed-top`, `fixed-bottom` — `sticky-top` ||
| [Screen Readers](https://getbootstrap.com/docs/4.4/utilities/screen-readers/) | `sr-only sr-only-focusable` | Use screen reader utilities to hide elements on all devices except screen readers. |
| [Shadows](https://getbootstrap.com/docs/4.4/utilities/shadows/) | `shadow`, `shadow-small`, `shadow-lg` — `shadow-none` | Add or remove shadows to elements with box-shadow utilities. |
| [Sizing](https://getbootstrap.com/docs/4.4/utilities/sizing/) | `h-25`, `h-50`, `h-75`, `h-100`, `h-auto` — `mh-100` — `w-25`, `w-50`, `w-75`, `w-100`, `w-auto` — `mw-100` — `min-vw-100`, `min-vh-100` — `vw-100`, `vh-100` | **Relative to the parent**. Includes support for 25%, 50%, 75%, 100%, and auto by default. The _**m**_ (`mw-*`, `mh-*`) accronymes are for _max-width_ and _max-height_  while the _**v**_ (`vw-*`, `vh-*`) accronymes are for _viewport-size_ values. |
| [Spacing](https://getbootstrap.com/docs/4.4/utilities/spacing/) | `m-0`, `mt-0`, `mr-0`, `mb-0`, `ml-0`, `m-auto`, `mr-auto ml-auto` — `p-0`, `pt-0`, `pr-0`, `pb-0`, `pl-0` | Spacing values are based on a multiplication of the `$spacer` var where **1** = `$spacer * .25`, **2** = `$spacer * .5`, **3** = `$spacer`, **4** = `$spacer * 1.5` and **5** = `$spacer * 3`. |
| [Stretched Links](https://getbootstrap.com/docs/4.4/utilities/stretched-link/) | `stretched-link` | Make any HTML element or Bootstrap component clickable by “_stretching_” a nested link via CSS. |
| [Text](https://getbootstrap.com/docs/4.4/utilities/text/) | `font-weight-bold`, `font-weight-light`, `font-weight-normal` — `font-italic` — `text-center`, `text-md-center`, `text-left`, `text-right` — `text-break` VS `text-truncate` — `text-lowercase`, `text-uppercase`, `text-capitalize` — `text-wrap` VS `text-nowrap` ||
| [Vertical Alignment](https://getbootstrap.com/docs/4.4/utilities/vertical-align/) | `align-baseline` — `align-bottom` — `align-middle` — `align-text-bottom` — `align-text-top` — `align-top` ||
| [Visibility](https://getbootstrap.com/docs/4.4/utilities/visibility/) | `visible` VS `invisible` | Control the visibility, without modifying the display, of elements with visibility utilities. |

## Official Documentation

* https://getbootstrap.com/docs/4.4/getting-started/introduction/
* https://getbootstrap.com/docs/4.4/utilities/

### Sources

* [_utilities.scss](https://github.com/twbs/bootstrap/blob/master/scss/_utilities.scss)
* [_variables.scss](https://github.com/twbs/bootstrap/blob/master/scss/_variables.scss)

## Other Ressources

* [Sass Mixins](https://gist.github.com/anschaef/d7552885c0e1f127cf8830d3bbf6e4b1)
* [**All** CSS Class](https://www.w3schools.com/bootstrap4/bootstrap_ref_all_classes.asp)
