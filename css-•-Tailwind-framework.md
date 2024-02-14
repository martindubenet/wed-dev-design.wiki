# Tailwind CSS framework


## Set-up


### Install Tailwind locally

1. Find the **npm install** commands that match your Framework : https://tailwindcss.com/docs/installation.
   1. Initialize it in your project : `npx tailwindcss init`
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

#### `base` layer
What affects the styling of the entire app such as color palets, `font-size`, `a,a:hover,a:focus` etc.

#### `component` layer
Reusable modular styles

#### `utilities` layer
Any short hand class that are not covered natively by Tailwind.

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


### [Responsive breakpoints](https://tailwindcss.com/docs/responsive-design)

_React.JSX example_

> ```jsx
> <div className=‘$breakpoint:class’ />
> ```
> ```scss
> @media (min-width: $pixelValue) { … }
> ```

| `$breakpoint` | Bootstrap convention | device | `$pixelValue` (_default_)
| :--- | :--- | :--- | :---
| - | _Extra small_ | Phone | -
| `sm` | _Small_ | Phone | `640px`
| `md` | _Medium_ | Phone horizontal + Tablet vertical | `768px`
| `lg` | _Large_ | Tablet vertical + Laptop screen | `1024px` 
| `xl` | _Extra Large_ | Tablet horizontal + Laptop and Desktop screens | `1280px` 
| `2xl` | _Extra Extra Large_ | Desktop screen and 4K TV | `1536px` 

### Theme customization

#### Extending our custom class to a Tailwind/React project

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
