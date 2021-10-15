&#91;&nbsp; [Bootstrap v.4.4](/martindubenet/wed-dev/wiki/css-%E2%80%A2-Bootstrap-4.4) &nbsp;&#93;&#91;&nbsp; [Bootstrap v.5](https://github.com/martindubenet/wed-dev/wiki/css-%E2%80%A2-Bootstrap-5) &nbsp;&#93;&#91;&nbsp; _Grid &amp; Breakpoints_ &nbsp;&#93;


## Breakpoints (_default values_)

| Description | sass maps | xs | sm | md | lg | xl | xxl
| :--- | :--- | :--: | :--: | :--: | :--: | :--: | :--: 
| Default variables values | - | `0` | `576px` | `768px` | `992px` | `1200px` | `1400px`
| Viewport pixels size | `$grid-breakpoints` | 0 ≥ 575.9 | 576 ≥ 767.9 | 768 ≥ 991.9 | 992 ≥ 1199.9 | 1200 ≥ 1399.9 | 1400 ≥ ∞
| Container’s row inner width | `$container-max-widths` | Elastic | 540px | 720px | 960px | 1140px | 1320px

> _`xxl` breakpoints is available **by default** only since [v.5](/martindubenet/wed-dev/wiki/css-%E2%80%A2-Bootstrap-5)_

&nbsp;

## Sass

> https://getbootstrap.com/docs/5.1/customize/sass/

It does create a bigger file to load but extending Bootstrap variables and mixins within our own Sass gives us a lot more tools to work faster while making sure that all the same colors and fonts are used throughout the app.

### Imported from [npm bootstrap](https://www.npmjs.com/package/bootstrap)

* `@import '../../node_modules/bootstrap/scss/_bootstrap-grid.scss'`

### Variables

* [Columns and gutters](https://getbootstrap.com/docs/5.1/layout/grid/#grid-tiers)
   * `$grid-columns: 12 !default;`
   * `$grid-gutter-width: 1.5rem !default;`
* [Maps](https://getbootstrap.com/docs/5.1/layout/grid/#grid-tiers)
   * `$grid-breakpoints: (…);`
   * `$container-max-widths: (…);`

### Mixins

> https://getbootstrap.com/docs/5.1/layout/grid/#sass

| [Sass mixin](https://getbootstrap.com/docs/5.1/layout/grid/#mixins) | Compiled CSS (_default values_) |
| :--- | :--- |
| @include make-container(); | padding-right: var(--bs-gutter-x, 0.75rem);<br>padding-left: var(--bs-gutter-x, 0.75rem);<br>margin-right: auto;<br>margin-left: auto;
| @include make-col(); |
| @include media-breakpoint-**up**(sm) { … } | @media (**min**-width: 576px) { … } |
| @include media-breakpoint-**down**(sm) { … } | @media (**max**-width: 575.9px) { … } | 
| @include media-breakpoint-**only**(sm) { … } | @media (min-width: 576px) **and** (max-width: 767.9px) { … } |

```sass
// bootstrap v.5
.example {
    @include media-breakpoint-down(sm) {
        @include make-col(12);
    }
    @include media-breakpoint-up(sm) {
        @include make-col(6);
    }
}
// bootstrap v.4
.example {
    @include media-breakpoint-down(sm) {
        @include make-col(12);
    }
    @include media-breakpoint-up(sm) {
        @include make-col(6);
    }
}
```

### Extending class

* `.example { @extend .row !optional; }`
* `.example { @extend .col !optional; }`


&nbsp;

## CDN for Grid only

Default compiled Bootstrap Grid (v.5.1.1) available from CDN ready to be copy/pasted within your HTML `<head>`:

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.1/dist/css/bootstrap-grid.min.css" rel="stylesheet" integrity="sha384-F3w7mX95PdgyTmZZMECAngseQB83DfGTowi0iMjiWaeVhAn4FJkqJByhZMI3AhiU" crossorigin="anonymous">
```

&nbsp;

&nbsp;
