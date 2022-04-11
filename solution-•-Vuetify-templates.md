&#91;&nbsp; [VueJS](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-frontend-framework)  &nbsp;&#93;&#91;&nbsp; _Vuetify templates_  &nbsp;&#93;&#91;&nbsp; [VueJS and Vuetify solution set-up](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-Vuetify-set-up)  &nbsp;&#93;

# Vuetify

* [vuetifyjs.com}(https://vuetifyjs.com/)
* [Features guide](https://vuetifyjs.com/en/introduction/why-vuetify/#feature-guides)
   * [Sass.scss variables](https://vuetifyjs.com/en/features/sass-variables/)
   * [Programmatic scrolling](https://vuetifyjs.com/en/features/scrolling/) via `goTo()`.
* Components
   * [Application](https://vuetifyjs.com/en/components/application/) to help create the main [`<v-app.vue`](https://vuetifyjs.com/en/api/v-app/) file that will contain the [`<v-main>`](https://vuetifyjs.com/en/api/v-main/) and probably the [`<navigation-drawer>`](https://vuetifyjs.com/en/components/navigation-drawers/).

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


&nbsp;

## vue.config.js

This file is located at the root of the project.

Basic config
```js
module.exports = {
  …
  chainWebpack: (config) => {
    config.plugin("html").tap((args) => {
      args[0].title = "HTML_HEAD_TITLE";
      return args;
    });
  },

  runtimeCompiler: true,
};
```

### Configure Vuetify to import your custom Sass files globally

The `prependData` will load `_app.variables.scss` and `_app.mixins.scss` first in the stylesheets cascade to make them [globally available](https://vueschool.io/articles/vuejs-tutorials/globally-load-sass-into-your-vue-js-applications/) with component's `<style lang="scss" scoped>`.

```js
module.exports = {
  …
  css: {
    sourceMap: true,
    loaderOptions: {
      scss: {
        prependData: `@import "@/styles/_app.variables.scss";`,
        prependData: `@import "@/styles/_app.mixins.scss";`,
      },
    },
  },
  …
  runtimeCompiler: true,
};
```

### Configure Vuetify for multilingual

Supporting multiple languages requires the i18n plugin.

```js
module.exports = {
  …
  pluginOptions: {
    i18n: {
      locale: "en",
      fallbackLocale: "en",
      localeDir: "locales",
      enableInSFC: false,
    },
  },
  …
  runtimeCompiler: true,
};
```


## Utility classes

* [Border radius](https://vuetifyjs.com/en/styles/border-radius/)
* [Flex](https://vuetifyjs.com/en/styles/flex/)
* [Spacing](https://vuetifyjs.com/en/styles/spacing/) margin and padding

## [Vuetify Grid](https://vuetifyjs.com/en/components/grids/)

Same logic as [Bootsatrp (v4) Grid System](https://getbootstrap.com/docs/4.0/layout/grid/) where you have a `<v-container>` within a `<v-row>` where the set of `<v-columns>` exists.

![Vuetify Breakpoints](https://i.imgur.com/mypeTSX.png)

* Live examples:
   * Align: https://codepen.io/pen/?&editors=101



## Vue templates

### Load on DOM ready

`[v-cloak](https://vuejs.org/api/built-in-directives.html#v-cloak)` is an HTML attribute to add on the app container for preventing the rendering of the DOM until all Vue `{{…}}` is process in the browser. So the users don's see a jump effect in the page.
```html
<template>
  <div id="app" v-cloak>
    …
  </div>
</template>
…
<style>
[v-cloak] {
  display: none;
}
</style>
```

### Typical `DemoFile.vue`
```js
<!-- eslint-disable @intlify/vue-i18n/no-raw-text -->
<template>
  <div class="container" :class="">
    <h3>{{ propStringExample }}</h3>
    <p>{{ dataStringExample }}</p>
  </div>
</template>

<script>
import RequiredComponent from "@/components/RequiredComponent";

export default {
  name: "DemoFile",
  components: { RequiredComponent },
  
  props: {
    propStringExample: {
      type: String,
      default: "This is a string example",
    },
  },
  data() {
    return {
      dataStringExample: "Static Data String",
    };
  },
};
</script>

<style lang="scss" scoped>
.container {
  h3 {
    color: red;
  }
}
</style>
```

### Importing Vue file within Vue file

> **`ImportThisComponentFile.vue` = `<import-this-component-file />`**<br>_Remember that VueJS components requires [PascalCase](/martindubenet/wed-dev-design/wiki#typographical-convention-for-coding) nomenclature while within the `<template>` those same components are translated to [snake-case](/martindubenet/wed-dev-design/wiki#typographical-convention-for-coding) nomenclature:_.

`ChildComponent.vue`
```html
<template>
  <li>Child component item to be included</li>
</template>
<script>
export default {
  name: "ChildComponent",
};
</script>
```
`ParentComponent.vue`
```html
<template>
  <h1>Parent component container</h1>
  <ol>

    <child-component />
    <child-component />

  </ol>
</template>
<script>
import ChildComponent from "@/components/ChildComponent.vue";

export default {
  name: "ParentComponent",
  components: {
    ChildComponent,
  },
};
</script>
```

&nbsp;

## Dealing with `{{ mustache.key }}`

### [a11y strings within ternary operators](https://vuetifyjs.com/en/features/accessibility/#activator-slots)

Passing down the necessary a11y options [through the **slots scope**](https://vuetifyjs.com/en/features/accessibility/#activator-slots) allow us to print mustache key within ternary operator.

