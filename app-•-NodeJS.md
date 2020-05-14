Download [NodeJS](https://nodejs.org/en/download/)

> _To update to latest [npm](https://www.npmjs.com/get-npm) version :_ `npm install npm@latest -g`

# Start a project

This example is for a new Wordpress Theme

1. `cd /wp-content/theme/{MY_THEME}`
2. `npm init`
3. `npm install {-g} {PACKAGE_NAME}` (common package: [bootstrap](https://www.npmjs.com/package/bootstrap) & [font awesome](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers#installing-free))
4. `npm install`

### « _You must install peer dependencies yourself_ »
If you get this type of message: « `npm WARN {this} requires a peer of {whatever} but none is installed. You must install peer dependencies yourself.` » it simply means that you are missing `{whatever}` in your « package.json➥`devDependencies` ». To fix this simply use the following syntaxe:

```
npm install --save-dev "{whatever}"
```

# Options

## Useful packages

* `npm i bootstrap` : Install [bootstrap](https://www.npmjs.com/package/bootstrap) in my project.
* `npm i concat` : Install [concat](https://www.npmjs.com/package/concat) in my project.
* `npm install --save-dev @fortawesome/fontawesome-free`: Install [FontAwesome](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers#installing-free) in my project.
* `npm install --save-dev node-sass` : Install [node-sass](https://www.npmjs.com/package/node-sass/v/4.11.0) globally

***

# Tutorials

* « [_An Absolute Beginner's Guide to Using npm_](https://nodesource.com/blog/an-absolute-beginners-guide-to-using-npm/) » from nodesource.com.
* « [_11 Simple npm Tricks That Will Knock Your Wombat Socks Off_](https://nodesource.com/blog/eleven-npm-tricks-that-will-knock-your-wombat-socks-off) » from nodesource.com.
* « [_Using NPM script as a build tool_](https://deliciousbrains.com/npm-build-script/) » from deliciousbrains.com.
* « [_How to use node-sass to compile Sass files in an npm script_](https://sunlightmedia.org/using-node-sass-to-compile-sass-files-in-an-npm-script/) » from sunlightmedia.org.

## References

* [Shorthands and Other CLI Niceties](https://docs.npmjs.com/misc/config#shorthands-and-other-cli-niceties) related to **npm-config**.

### npm command lines reminder

| Normal | Shorthand | Definition |
| :--- | :---: | --- |
| --global | -g | Global installation for all users of your workstation. **Requires `sudo`**. |
| --save | | List the package within `dependencies` |
| --save-dev | | List the package within `devDependencies` |
| install | i | _Self explanatory_ |

# Great npm packages

* [bootstrap](https://www.npmjs.com/package/bootstrap)
* [cli-real-favicon](https://www.npmjs.com/package/cli-real-favicon) replicates the webapp functionalities of [RealFaviconGenerator.net](https://realfavicongenerator.net/) from within your project.
* [concat](https://www.npmjs.com/package/concat) to Concatenate multiple files into one.
* [fontawesome](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers#installing-free)
* [node-sass](https://www.npmjs.com/package/node-sass) but install it globally : `npm install -g node-sass`.