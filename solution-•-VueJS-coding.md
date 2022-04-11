&#91;&nbsp; _Vue.js coding_  &nbsp;&#93;&#91;&nbsp; [Vuetify templates](/martindubenet/wed-dev-design/wiki/solution-•-Vuetify-templates)  &nbsp;&#93;&#91;&nbsp; [Vue.js setup for Vuetify](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-setup-for-Vuetify)  &nbsp;&#93;

# Vue.js

Although Vue.JS is a complete JavaScript [middleware framework](https://www.sciencedirect.com/topics/computer-science/middleware-framework#:~:text=Basically%2C%20a%20middleware%20framework%20consists,and%20methods%20of%20a%20component.), this documentation will only address the front-end coding part of the solution.

> _Basically, a **middleware framework** consists of four parts: an interface definition language (IDL), an interoperability protocol, an object request broker (ORB), and additional supporting services._ - [sciencedirect.com](https://www.sciencedirect.com/topics/computer-science/middleware-framework#:~:text=Basically%2C%20a%20middleware%20framework%20consists,and%20methods%20of%20a%20component.)

&nbsp;

## References

### Forums

* https://forum.vuejs.org/

### Official documentation

* **Version 2** :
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
* **Version 3** :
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
