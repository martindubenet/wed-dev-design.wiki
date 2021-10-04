**Load Bootstrap Grid (only)**

| context | code |
| :--- | :---
| Static compiled v.5.1.1 | `<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.1/dist/css/bootstrap-grid.min.css" rel="stylesheet" integrity="sha384-F3w7mX95PdgyTmZZMECAngseQB83DfGTowi0iMjiWaeVhAn4FJkqJByhZMI3AhiU" crossorigin="anonymous">`
| Imported from [npm bootstrap](https://www.npmjs.com/package/bootstrap) | `@import '../../node_modules/bootstrap/scss/_bootstrap-grid.scss'`


<p>&nbsp;</p>

## Sass

### Mixins

* `.example { @include make-container(); }`

| Sass mixin | CSS |
| :--- | :--- |
| @include media-breakpoint-**up**(sm) { … } | @media (**min**-width: 576px) { … } |
| @include media-breakpoint-**down**(sm) { … } | @media (**max**-width: 575.9px) { … } | 
| @include media-breakpoint-**only**(sm) { … } | @media (min-width: 576px) **and** (max-width: 767.9px) { … } |

### Extending class

* `.example { @extend .row !optional; }`
* `.example { @extend .col !optional; }`