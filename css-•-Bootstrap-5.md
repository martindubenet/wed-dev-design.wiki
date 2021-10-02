> [Bootstrap v.4.4](https://github.com/martindubenet/wed-dev/wiki/css-%E2%80%A2-Bootstrap-4.4)
----

# Bootstrap v.5

* **Documentation :** https://getbootstrap.com/docs/5.1/
* **File structure :** https://getbootstrap.com/docs/5.1/customize/sass/#file-structure
* **Grid breakpoints :** https://getbootstrap.com/docs/5.1/layout/breakpoints
* **Grid breakpoints medias queries :** https://getbootstrap.com/docs/5.1/layout/breakpoints/#media-queries

## New `xxl` Grid Breakpoints

Default values :
1. `xs`&nbsp; = 0,
1. `sm`&nbsp; = 576px,
1. `md`&nbsp; = 768px,
1. `lg`&nbsp; = 992px,
1. `xl`&nbsp; = 1200px,
1. `xxl` = 1400px

### Mixins for media queries

| Sass mixin | CSS |
| :--- | :--- |
| @include media-breakpoint-**up**(sm) { … } | @media (**min**-width: 576px) { … } |
| @include media-breakpoint-**down**(sm) { … } | @media (**max**-width: 575.9px) { … } | 
| @include media-breakpoint-**only**(sm) { … } | @media (min-width: 576px) **and** (max-width: 767.9px) { … } |

## Utility class

### [CSS variables](https://getbootstrap.com/docs/5.1/customize/css-variables/)

> _Starting from v5 all Bootstrap custom properties are prefixed with `bs-` to avoid conflicts with third party CSS._

#### Utility colors
```
var(--bs-primary), var(--bs-secondary),
var(--bs-danger), var(--bs-info), var(--bs-success), var(--bs-warning),
var(--bs-white), var(--bs-light),var(--bs-gray), var(--bs-gray-dark), var(--bs-dark),
var(--bs-blue), var(--bs-indigo), var(--bs-purple), var(--bs-pink), var(--bs-red), 
var(--bs-orange), var(--bs-yellow), var(--bs-green), var(--bs-teal), var(--bs-cyan)
```




