&#91;&nbsp; [Vue.js coding](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-coding)  &nbsp;&#93;&#91;&nbsp; _Vuetify templates_  &nbsp;&#93;&#91;&nbsp; [Vue.js setup for Vuetify](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-setup-for-Vuetify)  &nbsp;&#93;

# Vuetify

> https://vuetifyjs.com/

* [Features guide](https://vuetifyjs.com/en/introduction/why-vuetify/#feature-guides)
   * [Sass.scss variables](https://vuetifyjs.com/en/features/sass-variables/)
   * [Programmatic scrolling](https://vuetifyjs.com/en/features/scrolling/) via `goTo()`.
* Components
   * [Application](https://vuetifyjs.com/en/components/application/) to help create the main [`<v-app.vue`](https://vuetifyjs.com/en/api/v-app/) file that will contain the [`<v-main>`](https://vuetifyjs.com/en/api/v-main/) and probably the [`<navigation-drawer>`](https://vuetifyjs.com/en/components/navigation-drawers/).


&nbsp;

## `::v-deep` CSS selector

This is a [deep selector](https://vue-loader.vuejs.org/guide/scoped-css.html#deep-selectors) that allows to target styles that are located in a child component.

```scss
::v-deep .child-component .example { … }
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

## `$emit`, Emitted event

Unlike components and props, [(_emitted_) event](https://v2.vuejs.org/v2/guide/components-custom-events.html) names don’t provide any automatic case transformation. Instead, the name of an **emitted event** must exactly match the name used to listen to that event. For example, if emitting a camelCased event name:

The logic of using `$emit` is when you want to pass data from the child to its parent against a normal «_prop flow_», where info usually pass from parent to child.





## Utility classes

* [Border radius](https://vuetifyjs.com/en/styles/border-radius/)
* [Flex](https://vuetifyjs.com/en/styles/flex/)
* [Spacing](https://vuetifyjs.com/en/styles/spacing/) margin and padding

## [Vuetify Responsive Grid](https://vuetifyjs.com/en/components/grids/)

Same logic as [Bootsatrp (v4) Grid System](https://getbootstrap.com/docs/4.0/layout/grid/) with it's own methods of declaring [Breakpoints](https://vuetifyjs.com/en/features/breakpoints/) where you have a `<v-container>` within a `<v-row>` where the set of `<v-columns>` exists.

### Default Breakpoints

<table><tbody><tr><th>XS</th><td>0</td><td><code>@media screen and (min-width: 0)</code></td><td rowspan="6"><img src="https://i.imgur.com/mWOeets.png" alt="Breakpoints"></td></tr><tr><th>SM</th><td>600</td><td><code>@media screen and (min-width: 600px)</code></td></tr><tr><th>MD</th><td>960</td><td><code>@media screen and (min-width: 960px)</code></td></tr><tr><th>LG</th><td>1264</td><td><code>@media screen and (min-width: 1264px)</code></td></tr><tr><th>XL</th><td>1904 &gt; ∞</td><td><code>@media screen and (min-width: 1904px)</code></td></tr><tr><th>XXL</th><td colspan="2"><code>&lt;* class="container-fluid"&gt;</code></td></tr></tbody></table>

* Live examples:
   * Align: https://codepen.io/pen/?&editors=101




&nbsp;

## Dealing with `{{ mustache.key }}`

### [a11y strings within ternary operators](https://vuetifyjs.com/en/features/accessibility/#activator-slots)

Passing down the necessary a11y options [through the **slots scope**](https://vuetifyjs.com/en/features/accessibility/#activator-slots) allow us to print mustache key within ternary operator.

