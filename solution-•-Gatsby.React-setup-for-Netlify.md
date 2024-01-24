&#91;&nbsp; [_React TypeScript coding_](/martindubenet/wed-dev-design/wiki/solution-•-React-TypeScript-coding)  &nbsp;&#93;&#91;&nbsp; [_React JSX templates_](/martindubenet/wed-dev-design/wiki/solution-•-React-JSX-templates)  &nbsp;&#93;&#91;&nbsp; Gatsby.React setup for Netlify  &nbsp;&#93;&#91;&nbsp; [_React headless CMS Gatsby on Netlify_](/martindubenet/wed-dev-design/wiki/solution-•-React-headless-CMS-Gatsby-on-Netlify)  &nbsp;&#93;

# React setup for Gatsby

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

This GitHub repo [gatsby-netlify-i18n-workaround](https://github.com/P233/gatsby-netlify-i18n-workaround) seems like a clean approach my only **concerns** is that this GitHub repository have NOT been updated since 2019 and that the [gatsby-plugin-i18n](https://github.com/angeloocana/gatsby-plugin-i18n/issues) it depends on last update dates back to 2021.
