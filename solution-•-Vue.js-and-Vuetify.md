https://forum.vuejs.org/

&nbsp;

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






&nbsp;

# Vue.js

**Documentations**

* Version 2 :
   * [Guide](https://vuejs.org/v2/guide/)
      * Vue [lifecycle diagram](https://vuejs.org/v2/guide/instance.html#Lifecycle-Diagram),
      * Mustache [`{{ * }}` and `v-*` interpolations](https://vuejs.org/v2/guide/syntax.html#Interpolations) for **templating**,
      * [`v-bind`, `v-if`, `v-on:*`](https://vuejs.org/v2/guide/syntax.html#Directives) and other **directives**,
      * [`v-on:click`, `v-on:submit`](https://vuejs.org/v2/guide/syntax.html#Dynamic-Arguments) and other **event** [modifiers like `event.preventDefault()`](https://vuejs.org/v2/guide/syntax.html#Modifiers),
      * [`computed:`](https://vuejs.org/v2/guide/computed.html#Basic-Example) and [basic `watch:`](https://vuejs.org/v2/guide/computed.html#Computed-vs-Watched-Property) **properties**,
      * [`watch`ers](https://vuejs.org/v2/guide/computed.html#Watchers), a generic way to react to **data changes**,
   * [Style guide](https://vuejs.org/v2/style-guide/)
   * [Cookbook](https://vuejs.org/v2/cookbook/)
   * Examples : [Mardown editor](https://vuejs.org/v2/examples/index.html) / [Grid component](https://vuejs.org/v2/examples/grid-component.html) / [Tree view](https://vuejs.org/v2/examples/tree-view.html), [SVG graph](https://vuejs.org/v2/examples/svg.html)
* Version 3 :
   * [Guide](https://v3.vuejs.org/guide/)
   * [Style guide](https://v3.vuejs.org/style-guide/)
   * [Cookbook](https://v3.vuejs.org/cookbook/)
   * Examples : [Markdown editor](https://v3.vuejs.org/examples/markdown.html) / [Grid component](https://v3.vuejs.org/examples/grid-component.html) / [Tree view](https://v3.vuejs.org/examples/tree-view.html), [SVG graph](https://v3.vuejs.org/examples/svg.html)
> [Migrating from v2 to v3](https://v3.vuejs.org/guide/migration/introduction.html)


## Interpolation

Binding the rendered DOM to the underlying Vue instance’s data using these interpolation options:

1. `{{ rawHtml }}` Double curly brackets, or  as I call them, are the default syntaxe to render as **raw text** within DOM.
1. `v-html="rawHtml"` on any HTML tags renders the same as double curly brackets (_mustache_) `{{ }}`
1. [`v-bind`](https://v2.vuejs.org/v2/api/#v-bind) directive as attributes for HTML tags.
   * In case of boolean condition, use **`disable`** attribute on `<span v-bind:disabled>` to render a negative context (`null`, `undefined`, or `false`)
1. We can [use JavaScript Expressions within data bindings](https://v2.vuejs.org/v2/guide/syntax?redirect=true#Using-JavaScript-Expressions).
   ```html
   {{ key ? true : false }}
   {{ key ? 'Yes' : 'No' }}
   <div v-bind:id="'list-' + id"></div>
   ```

## i18n multilingual usage

Locale culture lang strings are stored within jSon files

* `./src/locales/en.json`
* `./src/locales/fr.json`

```js
<template>
  <fragment>

  <p>{{ $t("vueFile.htmlContext.textStringID") }}</p>
  <abbr :title="$t('common.requiredField')">*</abbr>
  <p>{{ computedString }}</p>
  <p>{{ conditionalString }}</p>

  </fragment>
</template>
<script>
export default {
  name: "vueFileExample",
  computed: {
    computedString() {
      return this.$t("vueFileExample.htmlContext.computedStringID");
    },
    conditionalString() {
      return this.value !== null ? $t("vueFileExample.htmlContext.conditionalString.ifTrue") : $t("vueFileExample.htmlContext.conditionalString.ifNull");
    }
  },
};
</script>
```

## Conditional rendering props

### If, else and show
[`v-if`](https://vuejs.org/v2/guide/conditional.html#v-if), [`v-else`](https://vuejs.org/v2/guide/conditional.html#v-else) and [`v-else-if`](https://vuejs.org/v2/guide/conditional.html#v-else-if) are available on elements as we could expect it. But we also have the simpler [**`v-show`**](https://vuejs.org/v2/guide/conditional.html#v-show) that always renders the content in the DOM then manage toggle its visibility with CSS `display` property.

### For loop

[`v-for`](https://vuejs.org/v2/api/#v-for) renders the element or template block multiple times based on the source data.


## `::v-deep` CSS selector

This is a [deep selector](https://vue-loader.vuejs.org/guide/scoped-css.html#deep-selectors) that allows to target styles that are located in a child component.

```scss
::v-deep .child-component .example { … }
```

## Native Vue Components

### [Props](https://vuejs.org/v2/guide/components-props.html)

Props are custom HTML attributes that we can register on our components, which allow us to pass data to our components.

#### camelCase (or PascalCase) vs kebab-case

**HTML** attribute names are **NOT case-sensitive**, so browsers will interpret any uppercase characters as lowercase. That means when you’re using in-DOM templates, camelCased prop names need to use their kebab-cased (hyphen-delimited) equivalents.

> _calmelCase vs PascalCase : The later starts with a capital letter._

#### Types of Props

1. **_Array_**
1. **_Boolean_**
1. _Date_
1. _Function_
1. _Number_
1. **_Object_**
1. **_String_**
1. _Symbol_.


## Form

v-model






&nbsp;

&nbsp;
