&#91;&nbsp; [Vue.js coding](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-coding)  &nbsp;&#93;&#91;&nbsp; [Vuetify templates](/martindubenet/wed-dev-design/wiki/solution-•-Vuetify-templates)  &nbsp;&#93;&#91;&nbsp; _Vue.js setup for Vuetify_  &nbsp;&#93;&#91;&nbsp; [Vue headless CMS site](/martindubenet/wed-dev-design/wiki/solution-•-Vue-headless-CMS-site)  &nbsp;&#93;&#91;&nbsp; [Vue Tailwind json](/martindubenet/wed-dev-design/wiki/solution-•-Vue-Tailwind-and-json-content) &nbsp;&#93;

# Vue.js setup for Vuetify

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