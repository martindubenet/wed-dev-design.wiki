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

## Background « Barber style » stripped gradient

    @mixin backgroundStriped($color1: transparent, $color2: rgba(255, 255, 255, 0.25)) {
        background-image: repeating-linear-gradient(-45deg, $color1 0rem, $color1 1.5rem, $color2 1.5rem, $color2 3rem);
    }

## CSS variable fallback for IE (previous to Edge) browsers

Kendo script adds a class to identify the browsers on the html tag : `<html class="k-ie k-ie11">`. This mixins rely on that browser detection script.

    @mixin cssVar_ie_fallback($css_property, $default_value, $ie_value: $default_value) {
        #{$css_property}: $default_value;
        html.k-ie & {
            #{$css_property}: $ie_value;
        }
    }

## Placeholder font-style and color

Style input's placeholders to make it look different when not filled. Expending Bootstrap4 `$input-color-placeholder` to more browsers.

> Author: www.stackoverflow.com/questions/20773665/fail-to-change-placeholder-color-with-bootstrap-3

    @mixin placeholder_fontStyleColor ($style: normal, $color: #ccc) {
        // Old Safari and Chrome
        &::-webkit-input-placeholder {
            font-style: $style;
            color: $color;
        }
        // Old Firefox
        &::-moz-placeholder {
            font-style: $style;
            color: $color;
            opacity: 1; // Override Firefox's unusual default opacity; See //github.com/twbs/bootstrap/pull/11526
        }
        // Microsoft IE 10-11
        &:-ms-input-placeholder {
            font-style: $style;
            color: $color;
        }
        // Microsoft Edge
        &::-ms-input-placeholder {
            font-style: $style;
            color: $color;
        }
        // w3c
        &::placeholder {
            font-style: $style;
            color: $color;
        }
    }
