# 11ty

Eleventy is a simpler static site generator that allow you to create a static CMS website without database.

* https://www.11ty.dev/
* https://www.11ty.dev/docs/get-started/

## 11ty workflow logic according to Kevin Powel's tutorial « _Turn static HTML/CSS into a blog with CMS using the JAMStack_ »

1. Install and run 11ty in your project,
1. Organise your template's logic using a templating language (`njk` or else),
1. Create contents as Markdown file,
1. Compile your site locally,
1. Upload your project files on GitHub (or other git sources manager),
1. Host your project on [Netlify](https://app.netlify.com/),
1. Setup Netlify to (re)build your site everytime your push a change on your `main` branch,
1. Setup a dynamic Markdown content generator on [DecapCMS](https://decapcms.org/docs/add-to-your-site/) to transform your project as a CMS,
1. Setup your domain name's DNS to redirect to your Netlify project.

## Multi langual projects

* https://www.11ty.dev/docs/i18n/

you can use [Netlify’s Redirects and Rewrites features](https://docs.netlify.com/routing/redirects/)

## Ressources

See [**11ty Rocks**](https://11ty.rocks) for more possibilities.