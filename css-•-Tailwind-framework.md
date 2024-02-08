# Tailwind CSS framework

## Code Editing

### [Responsive breakpoints](https://tailwindcss.com/docs/responsive-design)

```jsx
<div className=‘$breakpoint:class’ />
```
```scss
@media (min-width: $pixelValue) { … }
```

| `$breakpoint` | Bootstrap convention | device | `$pixelValue` (_default_)
| :-- | :-- | :—- | :—-
| . | _Extra small_ | Phone | .
| `sm` | _Small_ | Phone | `640px`
| `md` | _Medium_ | Phone horizontal + Tablet vertical | `768px`
| `lg` | _Large_ | Tablet vertical + Laptop screen | `1024px` 
| `xl` | _Extra Large_ | Tablet horizontal + Laptop and Desktop screens | `1280px` 
| `2xl` | _Extra Extra Large_ | Desktop screen and 4K TV | `1536px` 

## Install

### Node package 

* [`prettier-plugin—tailwindcss`](https://www.npmjs.com/package/prettier-plugin-tailwindcss) from npmjs
   > When running the build script, this Prettier plugin looks for Tailwind classes in your templates to sorts your CSS to optimize the recommanded class order.

### VS Code Plugin

* [Tailwind CSS Intellisense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss) by Tailwind Labs
   > This plugin displays the detailed CSS code of a particular class when you mouse-hover it.