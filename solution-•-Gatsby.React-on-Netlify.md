&#91;&nbsp; [React TypeScript coding](/martindubenet/wed-dev-design/wiki/solution-•-React-TypeScript-coding)  &nbsp;&#93;&#91;&nbsp; [React JSX templates](/martindubenet/wed-dev-design/wiki/solution-•-React-JSX-templates)  &nbsp;&#93;&#91;&nbsp; [React MUI component library](/martindubenet/wed-dev-design/wiki/solution-•-React-MUI-component-library) &nbsp;&#93;&#91;&nbsp; _Gatsby.React on Netlify_  &nbsp;&#93;

# Gatsby.React on Netlify
**Gatsby** is a React-based, open source static site generator that pulls in data using a GraphQL API layer that can connect to a wide array of content sources. It provides several key features that are beneficial for sites and apps, especially those built and deployed with **Netlify**… [_Read more_](https://docs.netlify.com/integrations/frameworks/gatsby/)

&nbsp;

## Setup a Gatsby project locally

### Install Gatsby CLI globally

* https://www.gatsbyjs.com/docs/reference/gatsby-cli/#how-to-use-gatsby-cli

Installing it globally on my workstation allows us to use the `cd MY_PROJECT && gatsby new` to install Gatsby in « _MY_PROJECT_ » via Terminal's command line.
> ```zsh
> npm install -g gatsby-cli
> ```
But I can also install Gatsby as a dependency to « _MY_PROJECT_ » by instead using the basic install command `npm i gatsby-cli` [from npmjs.com](https://www.npmjs.com/package/gatsby-cli). But doing so I loose the benefit of the the API command lines.

#### Gatsby API commands

[`gatsby new`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#new), [`gatsby new`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#new), [`gatsby develop`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#develop), [`gatsby build`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#build), [`gatsby serve`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#serve), [`gatsby info`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#info), [`gatsby clean`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#clean), [`gatsby repl`](https://www.gatsbyjs.com/docs/reference/gatsby-cli/#repl).

All the documentation for the above commands is available in the tool by running « `gatsby --help` » within your Terminal.

### Create your new Gatsby projet
Now using the installer from Gatsby CLI you just have to answer questions 

> ```zsh
> gatsby new
> ```

#### Installer questions
> 1. What would you like to call your site?
> 1. What would you like to name the folder where your site will be created?
> 1. Will you be using JavaScript or TypeScript? (_boolean_)
> 1. Will you be using a CMS? (_choose one_)
> 1. Would you like to install a styling system? (_choose one_)
> 1. Would you like to install additional features with other plugins? (_multiple choice_)
>    * Add the Google gtag script for e.g. Google Analytics
>    * Add responsive images
>    * Add an automatic sitemap
>    * Generate a manifest file
>    * Add Markdown and MDX support
>    * Add Markdown support (without MDX)
>    * _**Done**_

### Set the **Node** version required via [Multiple Node Version](/martindubenet/wed-dev-design/wiki/app-%E2%80%A2-NodeJS---npm#multiple-node-version-nvm)
You can find the required Node version for deploying in your Netlify site dasboard under <kbd>Site configuration</kbd> ➥ <kbd>Build and Deploy</kbd> ➥ <kbd>Continuous deployment</kbd> in the « **_Dependency management_** » section.
> ```zsh
> mnv install 18
> mnv run 18
> ```

### Install the `node_modules`
> ```zsh
> npm install
> ```

### Run your project locally
Compiles and serves a development build of your site that reflects your source code changes in the browser in real time.
> ```zsh
> gatsby develop
> ```


&nbsp;

## Optional ressources for Gatsby

1. [gatsby-plugin-react-helmet](https://www.npmjs.com/package/gatsby-plugin-react-helmet) is a component which lets you control your document's `<head>` content like SEO `meta` tags using their React component.




&nbsp;

## Gatsby via Netlify plugin

> Key features:
> 
> #### Content aggregation
> Gatsby provides a diverse ecosystem of data plugins that allow developers to use a centralized GraphQL API to pull in content from files, APIs, and SaaS platforms. This makes development feel familiar, even if content sources are completely different.
> #### Performance optimizations
> By default, Gatsby optimizes JavaScript bundles, adds preloading and browser optimizations, and includes other performance enhancements. In general, Gatsby sites are performant and fast.
> #### Image optimization
> Gatsby ships an image component that works with the GraphQL data layer to generate highly optimized images. The images are lazy-loaded and configured for different viewport sizes. This cuts down on page load times and bandwidth usage. You can also use the [Gatsby Image CDN on Netlify](https://docs.netlify.com/integrations/frameworks/gatsby?utm_content=ask-netlify#gatsby-image-cdn-on-netlify).
> #### Serverless functions
> Gatsby includes an integrated [Functions](https://www.gatsbyjs.com/docs/reference/functions/?utm_content=ask-netlify) feature to help create an API for a site or application.
> #### _Server-side rendering_ (SSR)** and deferred static generation (DSG)
> You can choose between several rendering modes, including SSR and DSG. This means you can pick the rendering mode that makes sense for your site.
> To enable SSR rendering, Gatsby redirects, and asset caching rules, you must also install the Gatsby plugin [gatsby-plugin-netlify](https://www.gatsbyjs.org/plugins/gatsby-plugin-netlify/?utm_content=ask-netlify). Here's how to install it:
> 
> 1. Add the package as a dependency.
>    ```title="Terminal"
>    npm install -D gatsby-plugin-netlify
>    ```
> 
> 1. Add gatsby-plugin-netlify to your gatsby-config.js file’s plugins array.
>    ```title="Terminal"
>    module.exports = {
>       plugins: ["gatsby-plugin-netlify"],
>    }
>    ```
> 
> For more information, including optional plugin configuration, check out the [gatsby-plugin-netlify docs](https://github.com/netlify/gatsby-plugin-netlify/?utm_content=ask-netlify#readme).
> 
> When you link a repository for a Gatsby project, Netlify provides a suggested build command and publish directory: gatsby build and public. If you’re using the CLI to run [Netlify Dev](https://docs.netlify.com/cli/local-development/?utm_content=ask-netlify) for a local development environment, Netlify suggests a dev command and port: `gatsby develop and 8000`. You can override suggested values or set them in a configuration file instead, but suggested values from automatic framework detection may help simplify the process of setting up a Gatsby site on Netlify.
> 
> For manual configuration, check out the [typical build settings](https://docs.netlify.com/integrations/frameworks/?utm_content=ask-netlify#gatsby) for Gatsby.
>
> ### Sources
> * [Gatsby on Netlify](https://docs.netlify.com/integrations/frameworks/gatsby?utm_content=ask-netlify)
> * [Install the Gatsby plugin for Netlify](https://docs.netlify.com/integrations/frameworks/gatsby?utm_content=ask-netlify#install-the-gatsby-plugin-for-netlify)
> * [Suggested configuration values](https://docs.netlify.com/integrations/frameworks/gatsby?utm_content=ask-netlify#suggested-configuration-values)
> 
> _— **Netlify's chatbot**_


&nbsp;

## Set-up multilingual (i18n) contents

At this moment it Gatsby does not offer a clean solution to support more then one language in a (Markdown) type of headless CMS website. 

### Dead simple internationalization with Gatsby + Netlify CMS

```html
example.com/article
example.com/de/article
```

[This answer on StackOverflow from Anastasiia Norenko](https://stackoverflow.com/questions/50914448/how-to-provide-internationalization-properly-using-gatsby-netlify-cms#answer-60132122) seems like a great workaround. The author offers an [example repo](https://github.com/ponchique/gatsby-netlify-cms-multilanguage/tree/master), a [demo](https://gatsby-netlify-csm-multilanguage.netlify.app/) and an [article on Medium](https://medium.com/@ponchique/dead-simple-internationalization-with-gatsby-netlify-cms-d66dc4ecdac4)

### Gatsby Netlify i18n workaround

```html
example.com/en/article
example.com/de/article
```

#### ⚠ _i18n workaround_ warning
This GitHub repo [gatsby-netlify-i18n-workaround](https://github.com/P233/gatsby-netlify-i18n-workaround) seems like a clean approach my only **concerns** is that this GitHub repository have NOT been updated since 2019 and that the [gatsby-plugin-i18n](https://github.com/angeloocana/gatsby-plugin-i18n/issues) it depends on last update dates back to 2021.





&nbsp;

&nbsp;
