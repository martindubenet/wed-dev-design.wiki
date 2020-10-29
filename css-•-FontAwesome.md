Useful SASS mixin for _FA_ icons

```
// pigments for .fa:before:hover
@mixin linkIconColor_hover ( $colorBase, $colorHover ) {
    &:before {
        color: $colorBase;
    }

    &:hover, &:focus {
        &:before {
            color: $colorHover;
        }
    }
}
```

## FontAwesome utility classes for Atomic CSS

Add the following CSS class within the DOM of the document to style it according to [FontAwesome styling librairy](https://fontawesome.com/how-to-use/on-the-web/styling).

| CSS class | Description & link to doc |
| --- | --- |
| `data-fa-transform[]` | [Transforms](https://fontawesome.com/how-to-use/on-the-web/styling/power-transforms) |
| `data-fa-mask=[]` | [Masking](https://fontawesome.com/how-to-use/on-the-web/styling/masking) |
| `fa-border` | [Bordered](https://fontawesome.com/how-to-use/on-the-web/styling/bordered-pulled-icons) wraps the icon within a border |
| `fa-spin` | [Rotating icon](https://fontawesome.com/how-to-use/on-the-web/styling/animating-icons) |
| `fa-stack` ><br>&nbsp;&nbsp;\{`fa-stack-2x`\}&nbsp;+&nbsp;\{`fa-stack-1x`\} | [Stacked Icons](https://fontawesome.com/how-to-use/on-the-web/styling/stacking-icons )<br>`fa-stack-2x` = container<br> `fa-stack-1x` = contained |
| `fa-layers` ><br>&nbsp;&nbsp;\{`fa-layers-text fa-inverse`\} | [Layering, Text, & Counters](https://fontawesome.com/how-to-use/on-the-web/styling/layering)<br>`fa-inverse` = Inverts color to `White` |
| `<ul class="fa-ul">`<br>&nbsp;&nbsp;`<li>`<br>&nbsp;&nbsp;&nbsp;&nbsp;`<span class="fa-li">`<br><span style="white-space:nowrap;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`<i class="fas fa-check-square"></i>`</span><br>&nbsp;&nbsp;&nbsp;&nbsp;`</span>`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;… <br>&nbsp;&nbsp;`</li>`<br>&nbsp;&nbsp;`<li>`…`</li>`<br>`</ul>` | [Icons in a list](https://fontawesome.com/how-to-use/on-the-web/styling/icons-in-a-list) |
| `fa-pull-left`<br>`fa-pull-right` | [Pulled icons](https://fontawesome.com/how-to-use/on-the-web/styling/bordered-pulled-icons)<br>Adds `float` right/left attribute and according `margin-*` right/left values to the icon. |

<p>&nbsp;</p>

## Extending FontAwesome's mixins within my SCSS

Download latest FontAwesome librairy using they're [NPM package manager](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers) : `npm install --save @fortawesome/fontawesome-free`.

One I have the FA librairy downloaded within my `~/node_modules/`repository, I create 2 custom SCSS files dedicated to manage their library within my project without editing they're package since I don't want to edit their stuff;

1. `_variables.fontawesome5.scss`
1. `_import.fontawesome5.scss`

### _variables.fontawesome5.scss

```
@import "~/@fortawesome/fontawesome-free/scss/_variables.scss";
$fa-font-path: "/css/fontawesome5/webfonts"; // this var over-rules de !default one from the above « _variables.scss »
@import "~/@fortawesome/fontawesome-free/scss/_mixins.scss";
```

### _import.fontawesome5.scss

This is my customized version of `~/@fortawesome/fontawesome-pro/scss/fontawesome.scss`

```
/*!
 * Font Awesome Pro 5.0.13 by @fontawesome - https://fontawesome.com
 * License - https://fontawesome.com/license (Commercial License)
 * --------------------------------
 * Wiki: teccenters.atlassian.net/wiki/x/ZADFGQ
 */

// required for FA to load
@import "_variables.fontawesome5.scss"; // custom file

@import "~/@fortawesome/fontawesome-free/scss/_core";
@import "~/@fortawesome/fontawesome-free/scss/_larger";
@import "~/@fortawesome/fontawesome-free/scss/_fixed-width";
@import "~/@fortawesome/fontawesome-free/scss/_list";
@import "~/@fortawesome/fontawesome-free/scss/_bordered-pulled";
@import "~/@fortawesome/fontawesome-free/scss/_animated";
@import "~/@fortawesome/fontawesome-free/scss/_rotated-flipped";
@import "~/@fortawesome/fontawesome-free/scss/_stacked";
@import "~/@fortawesome/fontawesome-free/scss/_icons";
@import "~/@fortawesome/fontawesome-free/scss/_screen-reader";

// load each font-family individually
@import "~/@fortawesome/fontawesome-free/scss/solid";    // fas
@import "~/@fortawesome/fontawesome-free/scss/regular";  // far
@import "~/@fortawesome/fontawesome-free/scss/light";    // fal
@import "~/@fortawesome/fontawesome-free/scss/brands";   // fab
//@import "~/@fortawesome/fontawesome-pro/scss/duotone";  // fad
```

## Use FontAwesome's within my SCSS files

This example is based on [Bootstrap Alerts](https://getbootstrap.com/docs/4.0/components/alerts/).

### HTML
```
<div class="alert alert-warning with-icon">
    <i></i>
    <h3>Warning!</h3>
</div>
```

### SCSS
```
@charset "UTF-8";
@import "_import.fontawesome5.scss";
@import "_import.bootstrap4.scss";

.alert {
    &.with-icon {
        display: flex;
        align-items: center;
        min-height: 3rem;
        padding-left: 4rem;
        //
        & > i {
            position: absolute;
            top: 0.5rem;
            left: 1rem;
            @include fa-icon;
            @extend .fas !optional; // this mixins used to be buggy so I had the `font-weight` after as a backup
            font-weight: 900;
            font-size: 2rem;
            text-shadow: 0px 0px 10px rgba(white, 0.9); // this allow more contrast
        }
        // Red
        &.alert-danger > i::before {
            content: fa-content($fa-var-exclamation-circle);
            color: $danger;
        }
        // Blue
        &.alert-info > i::before {
            content: fa-content($fa-var-exclamation-circle);
            color: $info;
        }
        // Green
        &.alert-success > i::before {
            content: fa-content($fa-var-check-circle);
            color: $success;
        }
        // Yellow
        &.alert-warning > i::before {
            content: fa-content($fa-var-exclamation-triangle);
            color: $warning;
        }
    }
}
```

