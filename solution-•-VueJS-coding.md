&#91;&nbsp; _Vue.js coding_  &nbsp;&#93;&#91;&nbsp; [Vuetify templates](/martindubenet/wed-dev-design/wiki/solution-•-Vuetify-templates)  &nbsp;&#93;&#91;&nbsp; [Vue.js setup for Vuetify](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-setup-for-Vuetify)  &nbsp;&#93;&#91;&nbsp; [Vue headless CMS site](/martindubenet/wed-dev-design/wiki/solution-•-Vue-headless-CMS-site)  &nbsp;&#93;&#91;&nbsp; [Vue Tailwind json](/martindubenet/wed-dev-design/wiki/solution-•-Vue-Tailwind-and-json-content) &nbsp;&#93;

# Vue.js

Although Vue.JS is a complete JavaScript [middleware framework](https://www.sciencedirect.com/topics/computer-science/middleware-framework#:~:text=Basically%2C%20a%20middleware%20framework%20consists,and%20methods%20of%20a%20component.), this documentation will only address the front-end coding part of the solution.

> _Basically, a **middleware framework** consists of four parts: an interface definition language (IDL), an interoperability protocol, an object request broker (ORB), and additional supporting services._ - [sciencedirect.com](https://www.sciencedirect.com/topics/computer-science/middleware-framework#:~:text=Basically%2C%20a%20middleware%20framework%20consists,and%20methods%20of%20a%20component.)

#### File skeleton

| HTML (DOM) | JavaScript | CSS
| :--- | :--- | :---
| `<template>`<br>`</template>` | `<script>`<br>`</script>` | `<style>`<br>`</style>`

> _Use these optional props by default for Sass:_ `<style lang="scss" scoped>`

<details>
  <summary><mark><b>Click</b> to toggle <code>FileExample.vue</code> code</mark></summary>

```html
<!-- eslint-disable @intlify/vue-i18n/no-raw-text -->
<template>
  <fragment>
    <div class="container" :class="{ 'value-is-true' : valueState }">
      <h3>{{ propStringExample }}</h3>
      <p>{{ dataStringExample }}</p>
    </div>

    <required-component />

  </fragment>
</template>

<script>
import RequiredComponent from "@/components/RequiredComponent";

export default {
  name: "FileExample",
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
      valueState: true,
    };
  },
};
</script>

<style lang="scss" scoped>
.container {
  h3 {
    color: Red;
  }
  &.value-is-true {
    h3 {
      color: Green;
    }
  }
}
</style>
```

<hr /></details>


### Debugging in VS Code

https://v2.vuejs.org/v2/cookbook/debugging-in-vscode.html


### vDOM and refs

Vue, like some other frameworks, uses a _**virtual DOM**_ (VDOM) to manage elements. This means that Vue keeps a representation of all of the nodes in our app in memory. Any updates are first performed on the in-memory nodes, and then all the changes that need to be made to the actual nodes on the page are synced in a batch.

Since reading and writing actual DOM nodes is often more expensive than virtual nodes, this can result in better performance. However, it also means you often should not edit your HTML elements directly through native browser APIs (like [`Document.getElementById`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)) when using frameworks, because it results in the VDOM and real DOM going out of sync.

Instead, if you need to access the **underlying DOM nodes** (like when setting focus), you can use [Vue `refs`](https://vuejs.org/guide/essentials/template-refs.html). For custom Vue components, you can also use refs to directly access the internal structure of a child component, however this should be done with caution as it can make code harder to reason about and understand.

To use a `ref` in a component, you add a ref attribute to the element that you want to access, with a string identifier for the value of the attribute. It's important to note that a ref **needs to be unique** (id) within a component. No two elements rendered at the same time should have the same ref.

— source [MDN](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks/Vue_refs_focus_management#virtual_dom_and_refs)


&nbsp;

## JavaScript Properties

#### name:

Name is a basic single declaration property. As best practices it is expected to match the name of your `.vue` component file.

```
<script>
export default {
  name: "ExampleFile",
}
</script>
```

> _The [`$options` object](https://vuejs.org/api/component-instance.html#options) is the resolved component options used for instantiating the current component instance. It has various metadata, namely the property « `$options.name` » which returns the `name` value, that can be useful within the `<template>`._

#### data()

```
  data() {
    return {
      stringExample: "Lorem ipsum",
      arrayExample: ["primary", "secondary", "neutral"],
    },
  },
```

#### `props:`

Props are custom parameters that we can register on a **customized component** which allow us to pass different types of settings and HTML attributes to the DOM of the rendered components.

##### Types of Props

1. **_Array_**
1. **_Boolean_**
1. _Date_
1. _Function_
1. _Number_
1. **_Object_**
1. **_String_**
1. _Symbol_.

##### Add a new [dynamic prop](https://v2.vuejs.org/v2/guide/components-props.html#Passing-Static-or-Dynamic-Props)

1. Make sure that you can NOT match the required result using existing Vue or Vuetify Props
1. Within `<script>`, under the `name: "",` if not already existing, declare `props: {},`
1. Within `props: {}`, add an array named according to the **_chamelCase_** nomenclature of your `myNewProp: {},`.
1. Declare the `type` (_pick one from the list above_),
1. For validation set your prop `required: true,` or `required: false,`
1. Set either a `default: "value"` (or `false` for an _opt-in_), or declare your prop `required: true` to **set validation**.
1. Make sure every line ends with a coma « `,` » character,
1. Apply it within `<template>`. 

> ```html
> <template>
>   <p v-if="aDynamicHello" :class="{ "dynamic-class-example": isDynamicCssClass }" class="static-class">
>     {{ aDynamicHello }}
>   </p>
>   <p v-else-if="!aDynamicHello && aDynamicDoI" class="static-class">
>     {{ aDynamicDoI }}
>   </p>
>   <p v-else class="static-class">
>     {{ defaultText ? defaultText : "Well goodby then." }}
>   </p>
> <template>
> <script>
> export default {
>   props: {
>     isDynamicCssClass: { 
>       type: Boolean,
>       default: false,
>     },
>     aDynamicHello: { 
>       type: String,
>       required: true,
>       default: "Hello world!",
>     },
>     aDynamicDoI: { 
>       type: String,
>       required: false,
>       default: "Do I know you?",
>     },
> },
> </script>
> ```


### Vue Life Cycle Hooks

1. **Creation**
   1. [`beforeCreated()`](https://vuejs.org/api/options-lifecycle.html#beforecreate) : _Called when the instance **is initialized**._
   1. [`created()`](https://vuejs.org/api/options-lifecycle.html#created) : _Called after the instance **has finished** processing all state-related options._
1. **Mounting**
   1. [`beforeMount()`](https://vuejs.org/api/options-lifecycle.html#beforemount) : _Called right before the component **is to be** mounted._
   1. [`mounted()`](https://vuejs.org/api/options-lifecycle.html#mounted) : _Called after the component **has been** mounted. Could be seen as the javascript `onload` event._
1. **Updating**
   1. [`beforeUpdate()`](https://vuejs.org/api/options-lifecycle.html#beforeupdate) : _Called right before the component is **about to update its DOM** tree due to a reactive state change._
   1. [`updated()`](https://vuejs.org/api/options-lifecycle.html#updated) : _Called after the component **has updated its DOM** tree due to a reactive state change._
1. **Unmounting**
   1. [`beforeUnmount()`](https://vuejs.org/api/options-lifecycle.html#beforeunmount) : _Called right before a component instance **is to be** unmounted._
   1. [`unmounted()`](https://vuejs.org/api/options-lifecycle.html#unmounted) : _Called after the component has been unmounted._
1. **_Miscellaneous_**
   * [`<KeepAlive>`](https://vuejs.org/api/built-in-components.html#keepalive) (_caches dynamically toggled components wrapped inside_)
      1. [`activated()`](https://vuejs.org/api/options-lifecycle.html#activated) : _Called after the component instance is **inserted** into the DOM._
      1. [`deactivated()`](https://vuejs.org/api/options-lifecycle.html#deactivated) : _Called after the component instance is **removed** from the DOM._
   1. [`errorCaptured()`](https://vuejs.org/api/options-lifecycle.html#errorcaptured) : _Called when an error propagating **from a descendent component** has been captured._
   1. [`renderTracked()`](https://vuejs.org/api/options-lifecycle.html#rendertracked) : _Called when a reactive dependency **has been tracked** by the component's render effect._
   1. [`renderTriggered()`](https://vuejs.org/api/options-lifecycle.html#rendertriggered) : _Called when a reactive **dependency triggers the component**'s render effect to be re-run._

When advanced conditions requires more then a simple inline [ternary operator](/martindubenet/wed-dev-design/wiki/JavaScript-Basics#conditional-ternary-operator) we create a function within either the `computed: {}` or `methods: {}` properties or other life cycle hooks.


#### computed:

For complex logic that includes reactive data, it is recommended to use a `computed: {}` property. Those properties are cached based on their reactive dependencies. This means a `computed` property will **only re-evaluate when some of its reactive dependencies have changed**.

Computed properties are by default getter-only. If you attempt to assign a new value to a computed property, you will receive a runtime warning. In the rare cases where you need a "_writable_" computed property, you can create one by providing both a getter (`get()`) and a setter (`set()`) within your `computed` function.

#### methods:

A Vue _method_ is an object associated with the Vue instance. Functions are defined inside the methods object. _Methods_ are useful when you need to perform some action with `v-on` directive on an element to **handle events**. Functions defined inside the `methods` object can be further called for performing actions.

#### watch:

With _Options API_, replaced by [Composition API](https://www.educative.io/answers/how-to-implement-the-composition-api-in-vue3) since Vue v.3, we can use the watch option to trigger a function whenever a reactive property changes.

> «[_Watchers, a generic way to react to **data changes**_](https://vuejs.org/v2/guide/computed.html#Watchers)»

> _See basic examples of [`computed:`](https://vuejs.org/v2/guide/computed.html#Basic-Example) and [`watch:`](https://vuejs.org/v2/guide/computed.html#Computed-vs-Watched-Property) **properties**_.




&nbsp;

## Dealing with Vue Components

> « _Components allow us to split the UI into independent and reusable pieces, and think about each piece in isolation._ »<br/>
> — [Vue Essentials Guide](https://vuejs.org/guide/essentials/component-basics.html)

### Requirements

#### [Typographical convention](https://github.com/martindubenet/wed-dev-design/wiki#typographical-convention-for-coding)

1. **`camelCase`** : Within `<script>` parts of a file,
1. **`kebab-case`** : Within `<template>` and `<style>` parts of a file,
1. **`PascalCase`** : `FileName.vue`.

> _**HTML** attribute names are **NOT case-sensitive**, so browsers will interpret any uppercase characters as lowercase. That means when you’re coding within `<template>` (and `<style>`), `camelCased` nomenclature for prop names need to use their `kebab-cased` (hyphen-delimited) equivalents._
>
> _[`calmelCase` -VS- `PascalCase` typographie](https://github.com/martindubenet/wed-dev-design/wiki#typographical-convention-for-coding) : The later starts with a capital letter._




&nbsp;

## Vue templating 

### [Template syntaxe](https://vuejs.org/guide/essentials/template-syntax.html)

#### Attribute Bindings

[`v-bind`](https://vuejs.org/api/built-in-directives.html#v-bind) : Binding dynamic parameters as attribute to an HTML tag or Vue component.

Syntaxe :
* Default : `v-bind:*`
* Shorthand : `:*` or `.` (when using `.prop` modifier)

Any HTML attributes expected to be interpreted by _Vue.js_ requires the binding shorthand **colon as prefix** (`:*`) otherwise you get either an error or Vue will simply not read it.

```html
// Vue template
<a class="static-class" :class="dynamic-class" :title="$t('example.actionTitle')">

// Rendered in DOM
<a class="static-class dynamic-class" title="Click this link example">
```

#### Template containers : `<template>`

At the first level, template tags are DOM containers. The first level **root** `<template>` is required to interfere within the DOM of an HTML file. Where child `<template>` tags are usually **slot** containers.

But sub `<template>` tags are also used to inject content within slots `<template v-slot:>`.


##### Load on DOM ready

[`v-cloak`](https://vuejs.org/api/built-in-directives.html#v-cloak) attribute added to the app container for prevents the rendering of the DOM until all Vue `{{…}}` is processed in the browser. So the users don’t experience a jump effect in the page.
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

#### Slots : `<slot>` tag or `v-slot:`

Slots are perfect container of repetitive HTML elements that you distribute in different templates. We can see then as kind-of static components all do the y are not static, simply less flexible the component's `<template>`.

```html
<template>
  <fragment>
    …
    <template v-slot:selection="{ item }">
      <span class="time-selector-option">{{ item.title }} </span>
      <span class="time-selector-date ml-1">{{ timeSelectorOptionSuffix(item.queryFor) }}</span>
    </template>
    …
```

* Watch the [video tutorial about `slot`](https://vueschool.io/lessons/vue-3-component-slots)
* [Using Vue.js slots to pass HTML content to components](https://blog.logrocket.com/using-vue-js-slots-pass-html-content-components/)



#### Fragment tags : `<fragment>`

Fragments are basically a root-less components, invisible wrapper tags that do not affect the node structure of the DOM, thereby achieving accessibility. They come useful in many situations where you don't want to pollute the DOM with an other useless `<div>` container, or you want to return many elements at once.

### Conditional rendering markup

#### Interpolation

Binding the rendered DOM to the underlying Vue instance’s data using these boolean options:

1. `{{ rawHtml }}` Double curly brackets, or  as I call them, are the default syntaxe to render as **raw text** within DOM.
1. `v-html="rawHtml"` on any HTML tags renders the same as double curly brackets (_mustache_) `{{ }}`
1. [`v-bind`](https://v2.vuejs.org/v2/api/#v-bind) directive as attributes for HTML tags.
   * In case of boolean condition, use **`disable`** attribute on `<span v-bind:disabled>` to render a negative context (`null`, `undefined`, or `false`)
1. We can [use JavaScript Expressions within data bindings](https://v2.vuejs.org/v2/guide/syntax?redirect=true#Using-JavaScript-Expressions).
   ```html
   {{ key ? true : false }}
   {{ key ? 'Yes' : 'No' }}
   <div v-bind:id="'list-' + id" />
   ```

Real life interpolation examples of conditional `class` declarations within the DOM with keys of different natures :

> `data`
> ```html
> <li class="state-related-item" :class="hardCodedData" />
> <li class="state-related-item" :class="hardCodedData ? 'classname--true' : 'classname--false'" />
> ```
> `prop`
> ```html
> <li class="state-related-item" :class="editableStringProp" />
> <li class="state-related-item" :class="{ 'boolean-prop-classname': booleanProp }" />
> <li class="state-related-item" :class="[editableStringProp, { 'first-boolean-prop-classname': firstBooleanProp }, { 'second-boolean-prop-classname': secondBooleanProp}]" />
> <li class="state-related-item" :class="{ [editableStringProp + '--text']: editableStringProp }" />
> ```

#### If, else and show
[`v-if`](https://vuejs.org/v2/guide/conditional.html#v-if), [`v-else`](https://vuejs.org/v2/guide/conditional.html#v-else) and [`v-else-if`](https://vuejs.org/v2/guide/conditional.html#v-else-if) are available on elements as we could expect it.

But we also have the simpler [**`v-show`**](https://vuejs.org/v2/guide/conditional.html#v-show) that always renders the content in the DOM then manage toggle its visibility with CSS `display` property.


#### For loop

[`v-for`](https://vuejs.org/v2/api/#v-for) renders the element or template block multiple times based on the source data.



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


### `$emit`, Emitted event flow

The logic of using `$emit` is when you want to pass data **from the child to its parent** against a normal «_prop flow_», where info usually pass from parent to child.

```js
…
  computed: {
    …
    show: {
      set(value) {
        this.$emit("input", value);
      },
    },
  …
…
```

Unlike components and props, [(_emitted_) event](https://v2.vuejs.org/v2/guide/components-custom-events.html) names don’t provide any automatic case transformation. Instead, the name of an **emitted event must exactly match the name used to listen to that event**. For example, if emitting a camelCased event name:




&nbsp;

## Styling templates

### CSS

All stylesheets are declared within a `<style>` tag, usually the last of the 3 root tags.

### Scoped CSS

When a `<style>` tag has the optional `scoped` attribute, its CSS will apply to elements of the current component only. This is similar to the style encapsulation found in Shadow DOM.

* https://vue-loader.vuejs.org/guide/scoped-css.html



&nbsp;

## Tips &amp; Tricks

### Using `console.log` within Vue

Get console.log on @click event

```
<template>
  <v-btn color="info" x-large @click="atClick_consoleLog">
    atClick_consoleLog
  </v-btn>
</template>
<script>
export default {
  methods: {
    atClick_consoleLog() {
      console.log(this.$vuetify.application.top);
    },
  },
};
</script>
```
To validate form fields

```html
<template>
  <fragment>
    <v-checkbox
      v-model="inspectCheckedValues"
      value="firstCheckBoxValue"
    ></v-checkbox>
    <v-checkbox
      v-model="inspectCheckedValues"
      value="secondCheckBoxValue"
    ></v-checkbox>
  </fragment>
</template>
<script>
export default {
  …
  data() {
    return {
      inspectCheckedValues: [],
    };
  },
  watch: {
    inspectCheckedValues() {
      console.log(this.inspectCheckedValues);
    },
  },
};
</script>
```


&nbsp;

### Conditional slots

Use a conditional statement that if `true` will dynamically load CSS classes on the parent container as well as the slot itself:

> `ChildComponentFile.vue` : _Where the slot is declared_
> ```html
> <template>
>   <section v-if="setDisplayOptionalSection()" :class="optionalSectionClass" class="child-slot-container">
>     <slot name="optional-child-container"></slot>
>   </section>
> </template>
> <script>
> export default {
>   name: "ChildComponentName",
>   props: {
>     displayOptionalSection: {
>       type: Boolean,
>       default: () => false,
>     },
>     optionalSectionClass: {
>       type: String,
>       default: () => "",
>     },
>   },
>   methods: {
>     setDisplayOptionalSection() {
>       return this.displayOptionalSection;
>     },
>   },
> };
> </script>
> ```
> 
> `ParentComponentFile.vue` : _Where the slot is used_
> ```html
> <template>
>   <article>
>     <child-component-file
>       :display-optional-section="true"
>       optional-section-class="d-flex align-center"
>     >
>       <template v-slot:optional-child-container>
>         …
>       </template>
>     </child-component-file>
>   </article>
> </template>
> <script>
> import ChildComponentFile from "@/components/ChildComponentFile";
>
> export default {
>   name: "ParentComponentFile",
> };
> </script>
> <style lang="scss" scoped>
>
> // this class is hard coded in ChildComponentFile.vue
> ::v-deep .child-slot-container {
>   width: 50%;
> }
>
> </style>
> ```


&nbsp;

## i18n multilingual dynamic strings

Locale culture lang strings are stored within jSon files

* `./src/locales/en.json`
* `./src/locales/fr.json`

### Supported string syntaxes

| vue | context
| :--- | :---
| `{{ string }}` | Mustache templating syntaxe (default in Vue)
| `<b>{{ $t("string") }}</b>` | Vue template
| `${ string }`
| &grave;`backtick-concatenated-${ string }`&grave; | Wrapping within [backticks](https://en.wikipedia.org/wiki/Backtick) (instead of single quotes) allow concatenating static code with a dynamic string.
| `{{ this.computedString }}`
| `{{ this.conditionalString }}`
| `:label="stringViaProp"` | Prop `type: String`

Code exmples

```js
<template>
  <fragment>

  <p>{{ $t("vueFile.htmlContext.textStringID") }}</p>
  <abbr :title="$t('common.requiredField')">*</abbr>
  <p>{{ this.computedString }}</p>
  <p>{{ this.conditionalString }}</p>
  <chart-component :options="chartOptions" />

  </fragment>
</template>
<script>
import ChartComponent from "@/components/ChartComponent";
import i18n from "@/i18n";

export default {
  name: "vueFileExample",
  data() {
    return {
      chartOptions: {
        footer: function dataRow(dataRowItem, data) {
          …
          const concatenatedString = `${i18n.t( "computedString", )} : ${liveValue} %`;
          …
          title: function getString() {
            return i18n.t("computedString");
          },
          …
          return dataRowItem.yLabel.toFixed(1) + concatenatedString;
        }
      }
    }
  }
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

### Dealing with `{{ mustache.key }}`

#### [a11y](https://developer.mozilla.org/en-US/docs/Web/Accessibility) translated strings within ternary operators

Passing down the necessary a11y options [through the **slots scope**](https://vuetifyjs.com/en/features/accessibility/#activator-slots) allow us to print mustache key `{{…}}` within ternary operator.


### Integrating multilingual stings

#### As data `...TODO`




&nbsp;

## Vue plugins

### isMobile

Vue.js prototype function `this.$isMobile()` that returns a boolean (`true`/`false`) value depending on whether or not the user is browsing with a mobile phone.

This function is imbedded within [Vuetify](/martindubenet/wed-dev-design/wiki/solution-%E2%80%A2-Vuetify-templates#vuetify-script-for-responsive-design) «`$vuetify.breakpoint.mobile`»

* [`npm i vue-mobile-detection`](https://www.npmjs.com/package/vue-mobile-detection)
* Or `npm i vue-mobile-detection@1.0.0` for Vue v.2



&nbsp;

## References

* https://vueschool.io/lessons

### Forums

* https://forum.vuejs.org/

### Official documentation

> [Migrating from v2 to v3 guide](https://v3.vuejs.org/guide/migration/introduction.html)

* **Guides** :
   * **v.3 Guide** : https://v3.vuejs.org/guide/
   * **v.2 Guide** : https://vuejs.org/v2/guide/
      * Vue [lifecycle diagram](https://vuejs.org/v2/guide/instance.html#Lifecycle-Diagram),
      * Mustache [`{{ * }}` and `v-*` text interpolations](https://vuejs.org/v2/guide/syntax.html#Interpolations) for **templating**,
      * [`v-on:click`, `v-on:submit`](https://vuejs.org/v2/guide/syntax.html#Dynamic-Arguments) and other **event** [modifiers like `event.preventDefault()`](https://vuejs.org/v2/guide/syntax.html#Modifiers),
      * [`computed:`](https://vuejs.org/v2/guide/computed.html#Basic-Example) and [basic `watch:`](https://vuejs.org/v2/guide/computed.html#Computed-vs-Watched-Property) **properties**,
      * [`watch`ers](https://vuejs.org/v2/guide/computed.html#Watchers), a generic way to react to **data changes**,
   * [Style guide](https://vuejs.org/v2/style-guide/)
   * [Cookbook](https://vuejs.org/v2/cookbook/)
   * Examples : [Mardown editor](https://vuejs.org/v2/examples/index.html) / [Grid component](https://vuejs.org/v2/examples/grid-component.html) / [Tree view](https://vuejs.org/v2/examples/tree-view.html), [SVG graph](https://vuejs.org/v2/examples/svg.html)

### Tutorials

* [_How to create a dynamic QR code generator in Vue_](https://blog.logrocket.com/creating-dynamic-qr-code-generator-vue/) — blog.logrocket.com




&nbsp;

&nbsp;
