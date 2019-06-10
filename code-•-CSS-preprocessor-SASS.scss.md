# BEM my SCSS

How to code CSS using [BEM nomenclature](http://getbem.com/introduction/) on SASS preprocessor stylesheets

### HTML

    <p class="main-style">Main style example</p>
    <p class="main-style--variant-style">Variant style example</p>
    <div class="main-style">
        <p class="main-style__child-style">Child within main style example</p>
    </div>

### How does it translate in SASS.scss

    .main-style {
        color: gray;
        //
        &--variant-style {
            color: orange;
        }
        &__child-style {
            color: blue;
        }
    }

# At Root

« @at-root » to combine a unique class to different HTML tags at the same time.

### Distinctive HTML tags examples

**SCSS vs CSS**

    .thisClass {                          .thisClass {
        background: gray;                      background: gray;
        //                                }
        @at-root a#{&} {                  a.thisClass { 
            background: blue;                  background: blue;
        }                                 }
        @at-root div#{&} {                div.thisClass {
            background: black;                 background: black;
        }                                 }
    }

### Different contexts

**SCSS vs CSS**

    a {                                   a {
        text-decoration: underline;           text-decoration: underline;
        //                                }
        @at-root header #{&},             header a,
        @at-root footer #{&},             footer a,
        @at-root .teaser #{&} {           .teaser a {
            text-decoration: none;            text-decoration: none;
        }                                 }
    }

# Looping through an array with `@each`

This loop is to assign any color from Bootstrap Theme to a custom call

    @each $themeColor, $value in $theme-colors {
      .link-hover--#{$themeColor} {
        @include hover-focus(){
          color: $value !important;
        }
      }
    }

# Useful mixins

## CSS arrows

    @mixin arrow-setup($size, $borderWidth:1px, $rotation:-45deg, $padding: floor($size /2)) {
      display: inline-block;
      width: $size;
      height: $size;
      padding: $padding;
      border: solid blue;
      border-width: 0 $borderWidth $borderWidth 0;
      transform: rotate($rotation);
    }
    //
    .icon {
      // <i.icon-arrow-to-right>,
      // <i.icon-arrow-to-left>
      &-arrow-to {
        &-right {
          @include arrow-setup(5px, 2px);
          margin-left: 0.75rem;
        }
        &-left {
          @include arrow-setup(5px, 2px, 135deg);
          margin-right: 0.75rem;
        }
      }
    }