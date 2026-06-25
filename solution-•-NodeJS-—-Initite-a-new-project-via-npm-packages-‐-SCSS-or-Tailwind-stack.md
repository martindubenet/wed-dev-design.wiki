> NOTE: _The dollar signs <kbd>$</kbd> mean a new command lines in your CLI Terminal._

## Initite the project

### Create the folder
```
$ cd ~/projects
$ mkdir project_folder
$ cd project_folder
```

### Generate the package.json for Node

This next command will launch the utility that will walk you through creating a `package.json` file.
It only covers the most common items, and tries to guess sensible defaults.

```
$ npm init
```

1. `package name` : _Leave default value_
1. `version` : _Leave default value_
1. `description` : _Describe this project_
1. `entry point` : _**index.html**_
1. `test command` : _Leave empty_
1. `git repository` : _Optional_
1. `keywords` : _Leave empty_
1. `author` : _My name_
1. `licence` : _Leave empty_

&nbsp;

---

## Option A — SCSS stack via Sass (_Dart Sass_)

> Use this approach when you need a **custom SCSS architecture** with variables, mixins, and partials.

### Add npm dependencies

1. [autoprefixer](https://www.npmjs.com/package/autoprefixer) to add vendor prefixes where needed.
1. [browser-sync](https://www.npmjs.com/package/browser-sync) to live-reload the browser on file changes.
1. [clean-css-cli](https://www.npmjs.com/package/clean-css-cli) to create minified CSS versions.
1. [sass](https://www.npmjs.com/package/sass) _(Dart Sass)_ to compile `.scss` files to `.css`.
1. [postcss-cli](https://www.npmjs.com/package/postcss-cli) to run autoprefixer via CLI.
1. [stylelint](https://www.npmjs.com/package/stylelint) to check the code for mistakes.

`$ npm install <package_name> -D`

> _Note: The trailing `-D` flag saves the package as a `devDependency` in `package.json`_

#### One at a time
```
$ npm install autoprefixer -D
$ npm install clean-css-cli -D
$ npm install sass -D
$ npm install postcss-cli -D
$ npm install stylelint stylelint-scss stylelint-order stylelint-config-standard-scss -D
$ npm install browser-sync concurrently
```

#### Or all at once
```
npm install sass clean-css-cli autoprefixer postcss-cli stylelint stylelint-scss stylelint-order stylelint-config-standard-scss -D && npm install browser-sync concurrently
```

### Set _**Browser Sync**_

This package will refresh only the part of the page affected by the latest compiled SCSS (_CSS injection_ method), making the page reload faster.

```json
"scripts": {
    "sass:watch": "sass --watch src/scss:dist/css --embed-sources",
    "sass:build": "sass src/scss:dist/css --style=compressed",
    "bs": "browser-sync start --proxy 'localhost:8080' --files 'dist/css/**/*.css, **/*.html'",
    "dev": "concurrently \"npm run sass:watch\" \"npm run bs\""
}
```

&nbsp;

### Configuring the tools

#### Stylelint

All those _Style Lint Rules_ define what is allowed and what will throw an error.
For example, `"max-empty-lines": 2` will throw an error if you have more than 2 consecutive empty lines.

1. Create the config file: `$ touch .stylelintrc.json`
1. Paste the following minimal config:

```json
{
  "extends": ["stylelint-config-standard-scss"],
  "rules": {
    "max-empty-lines": 2,
    "color-named": "never"
  }
}
```

#### PostCSS

PostCSS is required to run autoprefixer, which adds vendor prefixes automatically based on your `browserslist`.

Create the config file:
```
$ touch postcss.config.mjs
```

Paste this code:
```js
export default {
  plugins: {
    autoprefixer: {},
  },
}
```

Add a `browserslist` array to your `package.json` to define which browsers to support:
```json
"browserslist": [
  "last 2 major versions",
  ">= 1%",
  "Chrome >= 109",
  "Firefox >= 115",
  "Edge >= 109",
  "Safari >= 16",
  "iOS >= 16",
  "Android >= 109",
  "Opera >= 95",
  "not dead"
],
```

&nbsp;

### Set-up the SCSS folder structure

```
$ mkdir -p src/scss/layout
$ cd src/scss
$ touch main.scss _variables.scss _mixins.scss _layout.scss
$ cd layout
$ touch _header.scss _footer.scss
```

### Edit `main.scss`

```scss
// MAIN ENTRY POINT
// Load all partials in order

@use 'variables' as *;
@use 'mixins' as *;
@use 'layout';
@use 'layout/header';
@use 'layout/footer';
```

> _Note: `@use` replaces the deprecated `@import` rule as of Dart Sass v1.23+.
> Variables and mixins imported with `@use` are namespaced by default (e.g. `variables.$color`)._

&nbsp;

---

## Option B — Tailwind CSS v4 (utility-class only)

> Use this approach when you want **utility-first CSS** without writing custom SCSS.
> ⚠️ Tailwind CSS v4 is **incompatible with Sass/SCSS preprocessors** — choose one or the other.

### Install Tailwind CSS v4 via PostCSS

```
$ npm install tailwindcss @tailwindcss/postcss postcss -D
```

### Configure PostCSS

Create the config file:
```
$ touch postcss.config.mjs
```

Paste this code:
```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
}
```

### Create the CSS entry file

```
$ mkdir -p src/css
$ touch src/css/main.css
```

Add this single line at the top of `src/css/main.css`:
```css
@import "tailwindcss";
```

> _That's it — no `tailwind.config.js` needed in v4. Tailwind detects your template files automatically._

### Customize the theme (optional)

All customizations are done directly in CSS using the `@theme` directive, right after the import:

```css
@import "tailwindcss";

@theme {
  --font-sans: "Inter", sans-serif;
  --color-brand: oklch(0.55 0.22 260);
  --breakpoint-xs: 480px;
}
```

### Set up npm scripts

```json
"scripts": {
  "dev": "postcss src/css/main.css -o dist/css/main.css --watch",
  "build": "NODE_ENV=production postcss src/css/main.css -o dist/css/main.css"
}
```

### Link the compiled CSS in your HTML

```html
<head>
  <link rel="stylesheet" href="/dist/css/main.css">
</head>
```

Then start using Tailwind utility classes directly in your markup:
```html
<h1 class="text-3xl font-bold text-brand underline">Hello world!</h1>
```

## Other useful package

1. [Microsoft Clarury](https://www.npmjs.com/package/@microsoft/clarity) for tracking your site's user insights.