# Tailwind CSS framework


## Set-up


### Install Tailwind

1. Find the **npm install** command that match your Framework : https://tailwindcss.com/docs/installation
1. Add the **node module** [`prettier-plugin—tailwindcss`](https://www.npmjs.com/package/prettier-plugin-tailwindcss) from npmjs
   > When running the build script, this Prettier plugin looks for Tailwind classes in your templates to sorts your CSS to optimize the recommanded class order.
1. Install this **VS Code plugin** [Tailwind CSS Intellisense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) by Tailwind Labs
   > This plugin displays the detailed CSS code of a particular class when you mouse-hover it.

### `@import` Tailwind in your project

It its core logic, Tailwind is composed of these 3 layers `base`, `components` and `utilities`. You need to import theme in your **`~/index.css`** using Tailwind’s proprietary method `@tailwind`.

#### `base` layer
What affects the styling of the entire app such as color palets, `font-size`, `a,a:hover,a:focus` etc.

#### `component` layer
Reusable modular styles

#### `utilities` layer
Any short hand class that are not covered natively by Tailwind.

###### `~/index.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```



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
| :-- | :-- | :—- | :—-
| . | _Extra small_ | Phone | .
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

&nbsp;
