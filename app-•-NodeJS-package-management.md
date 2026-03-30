# NodeJS

NodeJS includs _NPM_ but these are two different applications. _NPM_ is known to be the best **package management system for javascript** but it is not the only option for doing so. **Yarn**, **Webpack** are the latest trends.

## Download and install
1. NodeJS and nvm latest (LTS) versions : [NodeJS.org ➥ Download](https://nodejs.org/en/download/)
1. Yarn : `npm install --global yarn`

### First check what you have
```zsh
node -v
npm -v
```

### Start fresh: Reset your node modules!

| _Step by step_ | npm | yarn
| :--- | :--- | :---
| **#1** Delete modules | `rm -rf node_modules package-lock.json` | `rm -rf node_modules yarn.lock`
| **#2** Clear cache | `npm cache clean --force` | `yarn cache clean`
| **#3** Re-install modules | `npm install` | `yarn install`


&nbsp;

## NVM (_Node Version Manager_) alternative

* https://nvm.sh

« **nvm** » is the common alternative to quickly install and use different versions of node via CLI. It allow developers to [switch to different versions of node (and npm)](https://github.com/nvm-sh/nvm#intro) for specific repositories on your workstation using command line « `nvm ls-remote` » to list all the versions of NodeJs available to install.

#### [Usage](https://github.com/nvm-sh/nvm/blob/master/README.md#usage)
```zsh
nvm install 18
nvm use 18
  ## Now using node v18.19.0 (npm v10.2.3)
nvm use 14
  ## Now using node v14.18.0 (npm v6.14.15)
nvm use 18
  ## Now using node v18.19.0 (npm v10.2.3)
  ## You can confirm by looking for the node and/or npm version
node -v
npm -v
```
> _Type_ `nvm --help` to see all the options



&nbsp;

## npm (_Node Package Management_)

* _To update to latest [npm](https://www.npmjs.com/get-npm) version :_ `npm install npm@latest -g`<br>
* _To launch NPM in a project :_ `npm init`

### npm VS yarn
* _NPM_ keeps track of all the packages and their versions and allows the developer to easily update or remove these dependencies.
   > « _Best package management system for javascript_ », « _Open-source_ » and « _Great community_ » are the key factors why developers consider **npm**.
* _Yarn_ is a superset of _NPM_
   > _It **solves many problems that _npm_ has**._
* _Webpack_
   > « _Most powerful bundler_ », « _Built-in dev server with livereload_ » and « _Can handle all types of assets_ » are the primary reasons why **Webpack** is favored.
* _NPM_ vs _Webpack_: https://stackshare.io/stackups/npm-vs-webpack


### Start a project via npm

This example is for a new Wordpress Theme

1. `cd /wp-content/theme/{MY_THEME}`
1. `npm init -y`
1. `npm install {-g} {PACKAGE_NAME}`
1. `npm install`

> _Note: At the 2nd command line above, the «_`-y`_» stands for «answer yes to all questions»_


### Maintenance of your dependencies

List which package depend on a specific package
```
npm ls {PACKAGE_NAME}
```

Get an overview of your packages
```
npm audit
```

&nbsp;

## Common installation issues

### Getting an ERROR !?

If you get an error message about **Access Rights** (on macOS probebly) copy/paste the following line. You can read more here : « [_How to fix the "Missing write access" error when using npm_](https://flaviocopes.com/npm-fix-missing-write-access-error/) ».
```
sudo chown -R $USER /usr/local/lib/node_modules
```

#### « _You must install peer dependencies yourself_ »

If you get the following message from npm it simply means that you are missing `{whatever}` in your « package.json➥`devDependencies` ». To fix this simply use the following command line syntaxe.

> « _`npm WARN {this} requires a peer of {whatever} but none is installed. You must install peer dependencies yourself.`_ »
>
> ```
> npm install --save-dev "{whatever}"
>```


&nbsp;

## node files and parameters

### Package files

> Both files are automatically generated but at different moment.

| file | generated&nbsp;by | edit | description
| :--- | :--- | :--- | :---
| <pre>[package.json](https://docs.npmjs.com/cli/v6/configuring-npm/package-json)</pre> | <p>`npm init `</p><p>`yarn init `</p> | manually | <p>The main file for npm to install `npm_modules` and execute npm scripts.</p><p>Commands like `npm install` and the dependency sections in the `package.json` use a package name specifier. This can be many different things that all refer to a «`package`». Examples include a package name, git url, tarball, or local directory. These will generally be referred to as «[package-spec](https://docs.npmjs.com/cli/v8/using-npm/package-spec)» in the help output for the npm commands that use this package name specifier.</p>
| <pre>[package-lock.json](https://docs.npmjs.com/cli/v6/configuring-npm/package-locks)</pre> | <p>`npm install`</p><p>`yarn install`</p> | **auto-generated** | <p>Your node package manager (npm/yarn) generates this child file based on what is configure in the parent `package.json` file.</p><p>_NPM_ [highly recommend to commit the generated package lock](https://docs.npmjs.com/cli/v6/configuring-npm/package-locks#using-locked-packages) to (git) source control, so **do NOT** list this file in ~`.gitignore`~.</p><p>**Note:**<br>If a `package-lock.json` file already exist in the project the `npm install` command will read this file instead of the original `package.jon`. So make sure to [delete **both** `node_mudules` and `package-lock`](#start-fresh-reset-your-node-modules) if you are shaking the tree to clean-up your project from deprecated dependencies.</p>

### Parameters

> _By default a package is saved as a core dependency for the solution. Therefor it is expected as required on the server either for build scripts or simply for the solution to run on the servers._
>
> _**If you don't need the package on the remote server** for any reason; Example maybe your Sass files are compiled locally so only CSS are required on server. Then it is a good practice to set that package as a « save for development only » by adding the following [`--save-dev` instruction](https://docs.npmjs.com/specifying-dependencies-and-devdependencies-in-a-package-json-file#adding-dependencies-to-a-packagejson-file-from-the-command-line) at the end of the install command line of a package._

| Normal | Shorthand | Definition
| :--- | :---: | :---
| `install` | `i` | _Self explanatory_
| `--global` | `-g` | Global installation for all users of your workstation. May **required `sudo`** as prefix.
| `--no-save` || Prevents saving to `dependencies`.
| `--save` | | List the package within `dependencies`. Project’s packages required by your application in production server.
| `--save-dev` | `-D` | List the package within `devDependencies`. This package is required **for developers work stations ONLY**. It is not required to run the solution on the server so no need to push on the servers.`
| `--save-exact` | `-E` | Saved dependencies will be configured with an exact version rather than using npm's default semver range operator.
| `--save-prod` | `-P` | Installs the package in the root directory.

* [Shorthands and Other CLI Niceties](https://docs.npmjs.com/cli/v8/using-npm/config#shorthands-and-other-cli-niceties) related to **npm-config**.



### Rules for modules

For versioning `node_modules` listed in **package.json**

| Rule | Definition
| :---: | :---
| `^` | It will only do updates that do not change the **leftmost non-zero number** i.e there can be changes in minor version or patch version but not in major version. If you write `^13.1.0`, when running npm update, it can update to `13.2.0`, `13.3.0` even `13.3.1`, `13.3.2` and so on, but not to `14.0.0` or above.
| `~` | If you write ~0.13.0 when running npm update it can update to **patch releases**: `0.13.1` is ok, but `0.14.0` is not.
| `>` | You accept any version **higher than** the one you specify.
| `>=` | You accept any version **equal to or higher than** the one you specify.
| `<=` | You accept any version **equal or lower** to the one you specify.
| `<` | You accept any version **lower than** the one you specify.
| `=` | You accept that **exact version**.
| `-` | You accept a **range of versions**. Example: `2.1.0 - 2.6.2`.
| `\|\|` | You **combine** sets. Example: `< 2.1 \|\| > 2.6`.


&nbsp;

## Common npm packages

* [serve](https://www.npmjs.com/package/serve) 
* [bootstrap](https://www.npmjs.com/package/bootstrap)
* [cli-real-favicon](https://www.npmjs.com/package/cli-real-favicon) generates a multiplatform favicon with [RealFaviconGenerator](https://realfavicongenerator.net/).
* [concat](https://www.npmjs.com/package/concat) to Concatenate multiple files into one.
* [dart sass](https://www.npmjs.com/package/sass) but install it globally : `npm install -g node-sass`.
* [eslint](https://www.npmjs.com/package/eslint)
* [fontawesome](https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers#installing-free)
* [npm-run-all](https://www.npmjs.com/package/npm-run-all)
* [prettier](https://www.npmjs.com/package/prettier)
* [webp-converter](https://www.npmjs.com/package/webp-converter) to convert `base64`, `gif`, `png`, `jpg` image files to or from `*.webp`. images.

&nbsp;

## Netlify builds

* [Manage Node.js and JavaScript dependencies for build](https://docs.netlify.com/configure-builds/manage-dependencies/)



&nbsp;

&nbsp;

