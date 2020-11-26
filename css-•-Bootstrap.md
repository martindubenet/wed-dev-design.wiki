# Bootstrap v.5 — _Alpha 3_

* **Documentation :** https://v5.getbootstrap.com/docs/5.0/
* **File structure :** https://v5.getbootstrap.com/docs/5.0/customize/sass/#file-structure

----

<p>&nbsp;</p>

# Bootstrap v.4.4

### Demos

1. [Bootstrap **typography** demo](https://codepen.io/martindubenet/full/wvWRWmM).
1. [Bootstrap **colors** demo](https://codepen.io/martindubenet/full/OYbKym).

### Cheat Sheets

1. [Grid break points graph `.pdf`](http://1idweb.com/doc/cheatsheet/Bootstrap-grid-break-points_1idweb.pdf)
1. [All SASS mixins](https://gist.github.com/anschaef/d7552885c0e1f127cf8830d3bbf6e4b1)

### Sources

1. [_utilities.scss](https://github.com/twbs/bootstrap/blob/master/scss/_utilities.scss)
1. [_variables.scss](https://github.com/twbs/bootstrap/blob/master/scss/_variables.scss)

## Utility classes for Atomic CSS

> _The following data has been copy/pasted from the [official documentation](https://getbootstrap.com/docs/4.4/utilities/) in order to find quickly what I'm looking for._

| Context | Classes | Description |
| --- | --- | --- |
| Colors within contexts | ● Red: `text-danger`, `btn-danger`, `bg-danger`, `border-danger` <br>● Yellow: `text-warning`, `btn-warning`, `bg-warning`, `border-warning` <br>● Blue: `text-info`, `btn-info`, `bg-info`, `border-info` <br>● Green: `text-success`, `btn-success`, `bg-success`, `border-success` <br>● Light gray: `text-light` (white), `btn-light`, `bg-light`, `border-light` <br>● Dark gray: `text-dark`, `btn-dark`, `bg-dark`, `border-dark` <br>● White: `text-white`, `bg-white` <br>● _Null_: `text-muted`, `bg-transparent` | [Basic Bootstrap UI colors](https://codepen.io/martindubenet/full/OYbKym) |
| [Borders](https://getbootstrap.com/docs/4.4/utilities/borders/) | `border`. <br>● single side border: `border-top`, `border-right`, `border-bottom`, `border-left`. <br>● border-color: `border border-primary`, `border border-warning`, etc… <br>—<br> - border-radius: `rounded` VS `rounded-0`. <br>● border-radius on specific corners: `rounded-top`, `rounded-right`, `rounded-bottom`, `rounded-left`. <br>● border-radius styles: `rounded-circle`, `rounded-pill`. <br>● border-radius on @breakpoints: `rounded-sm`, `rounded-md`, `rounded-lg`, `rounded-xl`. | Border-radius are set via the `rounded` set of classes. |
| [Clearfix](https://getbootstrap.com/docs/4.4/utilities/clearfix/) | `clearfix` ||
| [Close Icon](https://getbootstrap.com/docs/4.4/utilities/close-icon/) | `close` ||
| [Colors](https://getbootstrap.com/docs/4.4/utilities/colors/) | `text-dark`, `text-muted`, `text-light` — `bg-dark text-light` — `bg-gradient-primary border-primary` | Available colors are `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark`.<br>[Color demo](https://codepen.io/martindubenet/full/OYbKym). |
| [Display](https://getbootstrap.com/docs/4.4/utilities/display/) | `d-block`, `d-inline-block`, `d-inline` — `d-table`, `d-table-cell`, `d-table-row` — `d-flex`, `d-inline-flex` — `d-print-*`, `d-print-none` ||
| [Embeds](https://getbootstrap.com/docs/4.4/utilities/embed/) | `embed-responsive embed-responsive-16by9` on the container + on the child `<iframe class="embed-responsive-item">`| Available ratios are `…-21by9`, `…-16by9`, `…-4by3` or `…-1by1` for squares. |
| [Flex](https://getbootstrap.com/docs/4.4/utilities/flex/) | `d-flex` OR `d-inline-flex` — `flex-row`, `flex-row-reverse` VS `flex-column`, `flex-column-reverse` — `justify-content-start`, `justify-content-end`, `justify-content-center`, `justify-content-between`, `justify-content-around` — `align-items-start`, `align-items-end`, `align-items-center`, `align-items-baseline`, `align-items-stretch`  — `flex-wrap`, `flex-wrap-reverse`, `flex-nowrap`<br>—<br> `align-self-start`, `align-self-end`, `align-self-center`, `align-self-baseline`, `align-self-stretch` — `flex-fill` — `flex-grow-*` VS `flex-shrink-*` — `order-*` — `align-content-start`, `align-content-end`, `align-content-center`, `align-content-between`, `align-content-around` ||
| [Float](https://getbootstrap.com/docs/4.4/utilities/float/) | `float-right`, `float-sm-left` — `float-none` | Toggle floats on any element, across any breakpoint. |
| [Image Replacement](https://getbootstrap.com/docs/4.4/utilities/image-replacement/) | `text-hide` | Use this class to replace text content by a surrounding image. |
| [Overflow](https://getbootstrap.com/docs/4.4/utilities/overflow/) | `overflow-auto` — `overflow-hidden` ||
| [Position](https://getbootstrap.com/docs/4.4/utilities/position/) | `position-absolute`, `position-fixed`, `position-relative`, `position-static`, `position-sticky` — `fixed-top`, `fixed-bottom` — `sticky-top` ||
| [Screen Readers](https://getbootstrap.com/docs/4.4/utilities/screen-readers/) | `sr-only sr-only-focusable` | Use this class to hide elements on ALL devices except ONLY screen readers. |
| [Shadows](https://getbootstrap.com/docs/4.4/utilities/shadows/) | `shadow`, `shadow-small`, `shadow-lg` — `shadow-none` | Add or remove shadows to elements with box-shadow utilities. |
| [Sizing](https://getbootstrap.com/docs/4.4/utilities/sizing/) | height: `h-25`, `h-50`, `h-75`, `h-100`, `h-auto` — min-height:  `mh-100`<br>width: `w-25`, `w-50`, `w-75`, `w-100`, `w-auto` — min-width: `mw-100`<br>[viewport width/height](https://www.sitepoint.com/css-viewport-units-quick-start/): `vw-*`, `vh-*` — `min-vw-*`, `min-vh-*` | **Relative to the parent**. 25%, 50%, 75%, 100%, and auto by default.  _**m**_ (`mw-*`, `mh-*`) = _max-width_ and _max-height_.  _**v**_ (`vw-*`, `vh-*`) = _viewport-size_. |
| [Spacing](https://getbootstrap.com/docs/4.4/utilities/spacing/) | margins: `m-0`, `mt-0`, `mr-0`, `mb-0`, `ml-0`, `m-auto`, `mr-auto ml-auto`<br>Padding: `p-0`, `pt-0`, `pr-0`, `pb-0`, `pl-0` | **1** = `$spacer * .25`, **2** = `$spacer * .5`, **3** = `$spacer`, **4** = `$spacer * 1.5` and **5** = `$spacer * 3`. |
| [Stretched Links](https://getbootstrap.com/docs/4.4/utilities/stretched-link/) | `stretched-link` | Make any HTML element or Bootstrap component clickable by “_stretching_” a nested link via CSS. |
| [Text](https://getbootstrap.com/docs/4.4/utilities/text/) | `font-weight-bold`, `font-weight-light`, `font-weight-normal` — `font-italic` — `text-center`, `text-md-center`, `text-left`, `text-right` — `text-break` VS `text-truncate` — `text-lowercase`, `text-uppercase`, `text-capitalize` — `text-wrap` VS `text-nowrap` ||
| [Vertical Alignment](https://getbootstrap.com/docs/4.4/utilities/vertical-align/) | `align-baseline` — `align-bottom` — `align-middle` — `align-text-bottom` — `align-text-top` — `align-top` ||
| [Visibility](https://getbootstrap.com/docs/4.4/utilities/visibility/) | `visible` VS `invisible` ||

## Grouped by context from [_variables.scss](https://github.com/twbs/bootstrap/blob/main/scss/_variables.scss)

#### Disabled

```
// line #432
$btn-disabled-opacity:                                      .65 !default;
$btn-link-disabled-color:                                   $gray-600!default;

// line #469
$input-disabled-bg:                                         $gray-200 !default;

// line #530
$custom-control-indicator-disabled-bg:                      $input-disabled-bg !default;
$custom-control-label-disabled-color:                       $gray-600 !default;
$custom-control-indicator-checked-disabled-bg:              rgba(theme-color("primary"), .5) !default;

// line #572
$custom-select-disabled-color:                              $gray-600 !default;
$custom-select-disabled-bg:                                 $gray-200 !default;

// line #619
$custom-range-thumb-disabled-bg:                            $gray-500 !default;
$custom-file-disabled-bg:                                   $input-disabled-bg !default;

// line #691
$nav-link-disabled-color:                                   $gray-600 !default;

// line #730
$navbar-dark-disabled-color:                                rgba($white, .25) !default;
$navbar-light-disabled-color:                               rgba($black, .3) !default;

// line #772
$dropdown-link-disabled-color:                              $gray-600 !default;

// line #806
$pagination-disabled-color:                                 $gray-600 !default;
$pagination-disabled-bg:                                    $white !default;
$pagination-disabled-border-color:                          $gray-300 !default;
```

## Official Documentation

* https://getbootstrap.com/docs/4.4/getting-started/introduction/
* https://getbootstrap.com/docs/4.4/content/typography/
* https://getbootstrap.com/docs/4.4/utilities/


# Other Ressources

* [Sass Mixins](https://gist.github.com/anschaef/d7552885c0e1f127cf8830d3bbf6e4b1)
* [**All** CSS Class](https://www.w3schools.com/bootstrap4/bootstrap_ref_all_classes.asp)
