# NodeJS

NodeJS includs _NPM_ but these are two different applications. _NPM_ is known to be the best **package management system for javascript** but it is not the only option for doing so. **Yarn**, **Webpack**

**Download [NodeJS](https://nodejs.org/en/download/)**

**Check your versions**
```bash
node -v
npm -v
```

# npm (_Node Package Management_)

* _To update to latest [npm](https://www.npmjs.com/get-npm) version :_ `npm install npm@latest -g`<br>
* _To launch NPM in a project :_ `npm init`

> « _Best package management system for javascript_ », « _Open-source_ » and « _Great community_ » are the key factors why developers consider **npm**;<br>Whereas « _Most powerful bundler_ », « _Built-in dev server with livereload_ » and « _Can handle all types of assets_ » are the primary reasons why **Webpack** is favored.

1. _NPM_ keeps track of all the packages and their versions and allows the developer to easily update or remove these dependencies.
1. Yarn is a superset of _NPM_ that solves many problems the later has.
1. [NPM vs Webpack](https://stackshare.io/stackups/npm-vs-webpack)

## npm common parameters

| parameter | title | description |
| :--- | :--- | :---
| `--save`  | Save this dependancy | _This package is core dependency for the solution. **It is required** on the server either for **build scripts** or simply for the solution to **run on the servers**._
| `--save-dev` | Saves as development dependancy | _This package is required **for developpers work stations ONLY**. It is not required to run the solution on the server so no need to push on the servers._

# Start a project

This example is for a new Wordpress Theme

1. `cd /wp-content/theme/{MY_THEME}`
1. `npm init -y`
1. `npm install {-g} {PACKAGE_NAME}`
1. `npm install`

> _Note: At the 2nd command line above, the «_`-y`_» stands for «answer yes to all questions»_

### Getting an ERROR !?

If you get an error message about **Access Rights** (on macOS probebly) copy/paste the following line. You can read more here : « [_How to fix the "Missing write access" error when using npm_](https://flaviocopes.com/npm-fix-missing-write-access-error/) ».
```
sudo chown -R $USER /usr/local/lib/node_modules
```

### « _You must install peer dependencies yourself_ »
If you get this type of message: « `npm WARN {this} requires a peer of {whatever} but none is installed. You must install peer dependencies yourself.` » it simply means that you are missing `{whatever}` in your « package.json➥`devDependencies` ». To fix this simply use the following syntaxe:

```
npm install --save-dev "{whatever}"
```

# Options

## Useful packages

> The present set of package is « saved for development » since the CSS will be compiled locally **before uploaded** to the server.

* `npm install --save-dev bootstrap` : Install [bootstrap](https://www.npmjs.com/package/bootstrap) in my project.
* `npm install --save-dev @fortawesome/fontawesome-free`: Install [FontAwesome](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers#installing-free) in my project.
* `npm install --save-dev concat` : Install [concat](https://www.npmjs.com/package/concat) in your project as a developpement dependancy.
* `npm install --save-dev dart-sass` : Install [Dar Sasssass](https://www.npmjs.com/package/dart-sass) in your project as a developpement dependancy.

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
* [fontawesome](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers#installing-free)
* [clean-css-cli](https://www.npmjs.com/package/clean-css-cli) CSS optimizer for Node.
* [cli-real-favicon](https://www.npmjs.com/package/cli-real-favicon) generates a multiplatform favicon with [RealFaviconGenerator](https://realfavicongenerator.net/).
* [concat](https://www.npmjs.com/package/concat) to Concatenate multiple files into one.
* [node-sass](https://www.npmjs.com/package/node-sass) but install it globally : `npm install -g node-sass`.
* [webp-converter](https://www.npmjs.com/package/webp-converter) to convert `base64`, `gif`, `png`, `jpg` image files to or from `*.webp`. images.