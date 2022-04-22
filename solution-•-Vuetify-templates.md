&#91;&nbsp; [Vue.js coding](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-coding)  &nbsp;&#93;&#91;&nbsp; _Vuetify templates_  &nbsp;&#93;&#91;&nbsp; [Vue.js setup for Vuetify](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-setup-for-Vuetify)  &nbsp;&#93;

# Vuetify

> https://vuetifyjs.com/

* [Features guide](https://vuetifyjs.com/en/introduction/why-vuetify/#feature-guides)
   * [Sass.scss variables](https://vuetifyjs.com/en/features/sass-variables/)
   * [Programmatic scrolling](https://vuetifyjs.com/en/features/scrolling/) via `goTo()`.
* Components
   * [Application](https://vuetifyjs.com/en/components/application/) to help create the main [`<v-app.vue`](https://vuetifyjs.com/en/api/v-app/) file that will contain the [`<v-main>`](https://vuetifyjs.com/en/api/v-main/) and probably the [`<navigation-drawer>`](https://vuetifyjs.com/en/components/navigation-drawers/).


&nbsp;

## [Scoped CSS selector](https://vue-loader.vuejs.org/guide/scoped-css.html)

> `<style lang="scss" scoped>`

### `::v-deep`

This is a [deep selector](https://vue-loader.vuejs.org/guide/scoped-css.html#deep-selectors) that allows to target styles from within a parent or grand-parent to a child component. We _could_ resume the logic of `::v-deep` to some kind of CSS `!important` declaration where they both kind of bypass the cascading logic of CSS.

```scss
::v-deep .child-component .example { … }
.parent-component::v-deep .child-component .example { … }
```


&nbsp;

## @import Vuetify Sass

This is how Vuetify propose in their doc about [_Sass Material Color Pack_](https://vuetifyjs.com/en/styles/colors/#sass-color-pack) to import their Sass files in order to customise some parameters for our solution **_BEFORE_ compiling** it.

```scss
// src/sass/yourFile.scss 

// Parameter
$color-pack: false;

// Load Vuetify within your Sass
@import '~vuetify/src/styles/main.sass';
```


&nbsp;

## Utility classes

* [Border radius](https://vuetifyjs.com/en/styles/border-radius/)
* [Flex](https://vuetifyjs.com/en/styles/flex/)
* [Spacing](https://vuetifyjs.com/en/styles/spacing/) margin and padding


&nbsp;

## [Vuetify Responsive Grid](https://vuetifyjs.com/en/components/grids/)

Same logic as [Bootsatrp (v4) Grid System](https://getbootstrap.com/docs/4.0/layout/grid/) with it's own methods of declaring [Breakpoints](https://vuetifyjs.com/en/features/breakpoints/) where you have a [`<v-container fluid>`](https://vuetifyjs.com/en/api/v-container/) within a [`<v-row>`](https://vuetifyjs.com/en/api/v-row/) where the set of [`<v-col cols="12">`](https://vuetifyjs.com/en/api/v-col/) exists. We also have a [`<v-spacer>`](https://vuetifyjs.com/en/api/v-spacer/) to offset some containers if required.

### Default Breakpoints

<table><tbody><tr><th>XS</th><td>0</td><td><code>@media screen and (min-width:0)</code></td><td rowspan="6"><img src="https://i.imgur.com/mWOeets.png" alt="Breakpoints"></td></tr><tr><th>SM</th><td>600</td><td><code>@media screen and (min-width:600px)</code></td></tr><tr><th>MD</th><td>960</td><td><code>@media screen and (min-width:960px)</code></td></tr><tr><th>LG</th><td>1264</td><td><code>@media screen and (min-width:1264px)</code></td></tr><tr><th>XL</th><td>1904</td><td><code>@media screen and (min-width:1904px)</code></td></tr><tr><th>XXL</th><td colspan="2"><code>&lt;* class="container-fluid"&gt;</code></td></tr></tbody></table>




&nbsp;

&nbsp;

