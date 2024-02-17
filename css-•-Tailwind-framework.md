# Tailwind CSS framework


## Set-up


### Install Tailwind locally

1. Find the **npm install** commands that match your Framework : https://tailwindcss.com/docs/installation.
   1. Install it in your project's package : `npm install -D tailwindcss`
   1. Initialize it : `npx tailwindcss init`
   1. Set it up : `~/tailwind.config.js`
   1. Build your CSS : `npx tailwindcss build -o output.css`
1. Add the optional **node module** [`prettier-plugin—tailwindcss`](https://www.npmjs.com/package/prettier-plugin-tailwindcss)
   > When running the build script, this Prettier plugin looks for Tailwind classes in your templates to sort your CSS according to the recommanded layer VS class order.
1. Install this **VS Code plugin** [_Tailwind CSS Intellisense_](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
   > This plugin displays the detailed CSS code of a particular class when you mouse-hover it.
1. Import the 3 Tailwind layers in your project’s main CSS file **`~/index.css`** using Tailwind’s proprietary method `@tailwind`.
   > ```css
   > @tailwind base;
   > @tailwind components;
   > @tailwind utilities;
   >  ```
1. Run your project locally
   >  ```zsh
   >  npm run dev
   >  ```

### `@tailwind` : Importing Tailwind layers in your project

In its core logic, Tailwind is composed of these 3 layers `base`, `components` and `utilities`. You need to import them in the main CSS file located at the root of your project.

<dl>
<dt><code>base</code> layer</dt>
<dd>What affects the styling of the entire app such as color palets, <code>font-size</code>, <code>a,a:hover,a:focus</code> etc.</dd>
<dt><code>component</code> layer</dt>
<dd>Reusable modular styles.</dd>
<dt><code>utilities</code> layer</dt>
<dd>Any short hand class that are not covered natively by Tailwind.</dd>
</dl>

### [Learn the _Preflight_](https://tailwindcss.com/docs/preflight)
« Preflight » is an opinionated set of base styles that comes as default style rules with Tailwind.


&nbsp;

## Coding

###### `~/index.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

* {
  /* this custom style will over-rule stuff from EVERYWHERE in Tailwind */
}

@layer components {
  .card {
    @apply flex items-center justify-center; /* the @apply method extends Tailwind’s class within our own CSS */
    …
  }
}
```
### [Adding Base Styles](https://tailwindcss.com/docs/adding-custom-styles)

#### `addBase` for custom plugin
You can also add base styles by [writing a plugin](https://tailwindcss.com/docs/plugins#adding-base-styles) and [using the `addBase` function](https://tailwindcss.com/docs/adding-custom-styles#writing-plugins).

### Colors

#### Color classes

1. [Backgrounds](https://tailwindcss.com/docs/background-color) : `bg-{color}`
1. [Borders](https://tailwindcss.com/docs/border-color) : `border-{color}`
1. [Text](https://tailwindcss.com/docs/text-color) : `text-{color}`

#### [Custom color palet](https://tailwindcss.com/docs/customizing-colors#using-custom-colors)
###### `~/tailwind.config.js`
> ```jsx
> module.exports = {
>   theme: {
>     colors: {
>       transparent: 'transparent',
>       current: 'currentColor',
>       'brand': {
>         light: 'hsl(147, 50%, 60%)',
>         DEFAULT: 'hsl(147, 50%, 47%);',
>         dark: 'hsl(147, 50%, 35%);',
>       }
>     }
>   }
> }


### Extending our custom class to a Tailwind/React project

Class names are _snake-case_ and needs to be organized by sub-arrays of sceme within the `theme` array.

###### `~/tailwind.config.js`
> ```jsx
> export default {
>   content: { … }
>   theme: {
>     extend: {
>       colors: {
>         my-color-example: #faf,
>       }
>     }
>   }
> }


### [Responsive breakpoints](https://tailwindcss.com/docs/responsive-design)

#### `@media minimum` (default)
> ```html
> <div class="$breakpoint:class-name" />
> ```
> ```scss
> @media (min-width: $pixelValue) { … }
> ```
> 
> | `$breakpoint` | Bootstrap convention | device | `$pixelValue` (_default_)
> | :--- | :--- | :--- | :---
> | - | _Extra small_ | Phone | -
> | `sm` | _Small_ | Phone | `640px`
> | `md` | _Medium_ | Phone horizontal + Tablet vertical | `768px`
> | `lg` | _Large_ | Tablet vertical + Laptop screen | `1024px` 
> | `xl` | _Extra Large_ | Tablet horizontal + Laptop and Desktop screens | `1280px` 
> | `2xl` | _Extra Extra Large_ | Desktop screen and 4K TV | `1536px` 

#### `@media maximum`
An example of a `div` that is `{display: flex}` from _Medium_ (`min-width: 768px`) to _Large_ (`max-width: 1024px`) breakpoints only.
> ```html
> <div class="md:max-lg:flex" />
> ```

#### `@container`
In Tailwind the [`container` class](https://tailwindcss.com/docs/container) is NOT exactly like the [CSS `@container`](https://developer.mozilla.org/en-US/docs/Web/CSS/@container); In the later it sets the `max-width` of an element to match the `min-width` of the current breakpoint.

#### [Grid columns and gap](https://tailwindcss.com/docs/columns)
Use the `columns-{count}` utilities to set the number of columns that should be created for the childs within the parent element. The column width will be automatically adjusted to accommodate that number.

To specify the width between columns, you can use the [`gap-x`](https://tailwindcss.com/docs/gap) utilities.

> ```html
> <div class="columns-3 gap-8 …">
>   <img class="w-full aspect-video …" src="…" />
>   <img class="w-full aspect-square …" src="…" />
>   <!-- … -->
> </div>
> ```


### [Theming _Dark_ VS _Light_ modes](https://tailwindcss.com/docs/dark-mode)

_**⚠ IMPORTANT!**_<br />Tailwind is **by default a Light mode scheme**. As of the current version of Tailwind CSS (v2.2), there is no built-in `light:` variant like there is a `dark:` class prefix. So fundamentally « _Dark mode_ » is ALWAYS the exception.

> ```jsx
> <div className="bg-black dark:bg-white" />
> ```

You can also build sites that support toggling dark mode manually using the [`class` strategy](https://tailwindcss.com/docs/dark-mode#toggling-dark-mode-manually).

> ```js
> module.exports = {
>   darkMode: 'class',
>   …
> }
> ```

Read about « [_Supporting system preference and manual selection_](https://tailwindcss.com/docs/dark-mode#supporting-system-preference-and-manual-selection) » to know how you can support Light VS Dark mode, as well as respecting the operating system preference.

### Typographie

1. **[Font Family](https://tailwindcss.com/docs/font-family#setting-the-font-family) :** By default, Tailwind provides three font family utilities: a cross-browser **sans-serif** stack (`font-sans`), a cross-browser **serif** stack (`font-serif`), and a cross-browser **monospaced** stack (`font-mono`). [Custom font families can be manage](https://tailwindcss.com/docs/font-family#customizing-your-theme) either from « `~/tailwind.config.js`» or with `@layer components{}` in the main CSS file.
1. **[Hover, Focus and other link states](https://tailwindcss.com/docs/font-family#hover-focus-and-other-states)**
   ```jsx
   <div class="font-sans hover:font-serif" />
   ```
1. 



&nbsp;

## More ressources

### Dynamic Cheatsheets

1. https://flowbite.com/tools/tailwind-cheat-sheet/

### Prebuild components

* [material-tailwind.com](https://www.material-tailwind.com/) : An open-source library that uses the power of Tailwind CSS and React to help you build unique web projects faster and easier.
* [tailwindcomponents.com](https://tailwindcomponents.com) : A free repository for community components using Tailwind CSS.
* [flowbite.com](https://flowbite.com) : Prebuild components on top of Tailwind CSS.

&nbsp;

&nbsp;
