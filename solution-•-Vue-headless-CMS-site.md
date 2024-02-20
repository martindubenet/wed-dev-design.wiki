&#91;&nbsp; [Vue.js coding](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-coding)  &nbsp;&#93;&#91;&nbsp; [Vuetify templates](/martindubenet/wed-dev-design/wiki/solution-•-Vuetify-templates)  &nbsp;&#93;&#91;&nbsp; [Vue.js setup for Vuetify](/martindubenet/wed-dev-design/wiki/solution-•-VueJS-setup-for-Vuetify)  &nbsp;&#93;&#91;&nbsp; _Vue headless CMS site_  &nbsp;&#93;

# Vue headless CMS site

Minimal setup with markdown files compiled as a static website. The simplicity of Markdown contents helps author focussing on writing while the Vue system streamline the contents navigation as a single page application (SAP) without depending on a database maintenance.

## VuePress and VitePress variants

**VuePress v2** (refered as _next_) is the latest iteration of Vue's headless CMS maintained by its community. **VitePress** is gonna stay focus on performance and maintained by Vue developers.

| Feature | VuePress (v1) | VuePress v2 | VitePress (v1)
| :--- | :-- | :--- | :---
| GitHub | [vuepress](https://github.com/vuejs/vuepress) | [vuepress/vuepress-next](https://github.com/vuepress/vuepress-next) | [vitepress](https://github.com/vuejs/vitepress/)
| Versions | [vuepress](https://github.com/vuejs/vuepress/releases/) | [vuepress-next](https://github.com/vuepress/vuepress-next/releases/) | [vitepress](https://github.com/vuejs/vitepress/releases/)
| Guide | [Starter](https://vuepress.vuejs.org/guide/getting-started.html) | [v2 Starter](https://v2.vuepress.vuejs.org/guide/getting-started.html) | [Vite Starter](https://vitepress.dev/guide/getting-started)
| Multi languages (i18n) | [Config](https://vuepress.vuejs.org/guide/i18n.html) | [Config](https://v2.vuepress.vuejs.org/guide/i18n.html) | [Config](https://vitepress.dev/guide/i18n)
| Vue version | v2 | v3 | v3
| Vuetify support | v2 |?|?



&nbsp;

## Tools

### References
   * [Command Line Interface (_CLI_)](https://vuepress.github.io/reference/cli.html)

### Plugins

Basic plugins are proposed in the nav of the official VuePress website.

Here's a list of lest popular npm packages that may suit my needs:
1. [vuepress-markdown-it-wikilink](https://www.npmjs.com/package/vuepress-markdown-it-wikilink)

### Tutorials

1. [Building the Code Monkeys Blog with VuePress](https://www.youtube.com/watch?v=RvIb2BJAbz8&list=PLGR7Axzvu1uyrMhld39BK1BqP7ncPkTaV)
1. [How to create a custom VuePress theme with **Vuetify** (v1)](https://medium.com/vue-mastery/how-to-create-a-custom-vuepress-theme-with-vuetify-651b7d7e5092)



&nbsp;

## VuePress on Netlify

Netlify offers **FREE hosting and compiling** of Vue headless CMS (_VuePress Markdown contents_) solution from GutHub sourced project.

Follow step-by-step instructions « [_Deploying a VuePress site to Netlify_](https://vuepressbook.com/netlify.html#download-and-install-git) » on vuepressbook.com.

> 1. Login your Github account and create your new repository for this project (_named `vpdemo1` in this tutorial_),
> 1. On your workstation, `git clone` the GitHub directory your just created online.
> 1. Make sure your local `~/.gitconfig` file contains your `user.name` and `user.email`. If not [follow these instructions](/martindubenet/wed-dev-design/wiki/app-•-Git#-user-name-and-email).
> 1. At the root, create a first content file (required to be named) `README.md` :
>      ```md
>      # First VuePress site
>   
>      hello, world.
>      ```
> 1. Next commit this new file and push it to GitHub
>      ```zsh
>      git remote add origin git@github.com:yourUserId/vpdemo1
>      ```
> 1. Initialize [nodeJS in your project](https://vuepressbook.com/netlify.html#make-your-project-a-node-module) and update your `./package.json` file details.
>
>      _You may use the **optional** `--force` suffixe to skip npm questions and apply sensible defaults for a fast start._
>      ```zsh
>      npm init
>      ```
> 1. Findout what version of VuePress you have:
>      ```zsh
>      vuepress -V
>      ```
