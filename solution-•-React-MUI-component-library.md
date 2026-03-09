&#91;&nbsp; [React TypeScript coding](/martindubenet/wed-dev-design/wiki/solution-•-React-TypeScript-coding)  &nbsp;&#93;&#91;&nbsp; [React JSX templates](https://github.com/martindubenet/wed-dev-design/wiki/solution-•-React-JSX-templates)  &nbsp;&#93;&#91;&nbsp; _React MUI component library_  &nbsp;&#93;&#91;&nbsp; [Gatsby.React on Netlify](/martindubenet/wed-dev-design/wiki/solution-•-Gatsby.React-on-Netlify)  &nbsp;&#93;

# React MUI (_Google Material UI_) component library

[**mui.com**](https://mui.com/) — [All components](https://mui.com/material-ui/all-components/) &nbsp; | &nbsp; My wiki about « [MUI design system _for **Figma**_](/martindubenet/wed-dev-design/wiki/solution-•-MUI-for-Figma-‐-Material-UI-design-system-for-React-components) ».

> Do not confuse with Google's [**Material.io**](https://material.io/). _Material.io_ as it's own design system « [Material 3 Design Kit _for **Figma**_](https://www.figma.com/community/file/1035203688168086460/material-3-design-kit) » that does not exist as a React component library like MUI does.


&nbsp;

## How to use the MUI library

### [MUI Core](https://mui.com/core/)

React components and utilities, ready-to-use, free forever, and with accessibility always in mind. We've built the foundational UI blocks for your design system so you don't have to.

1. [MUI System](https://mui.com/system/getting-started/) : MUI System is **a set of CSS utilities** to help you build custom designs more efficiently using **React properties** (`prop`). It makes it possible to rapidly lay out custom designs.
1. [Base UI](https://mui.com/base-ui/) : Base UI gives you a set of foundational **_headless_ components** that you can build with using any styling solution you choose — _no need to override any default style engine or theme_.
1. [Material UI](https://mui.com/material-ui/) : Material UI is an **open-source React component library** that implements Google's Material Design. It's comprehensive and can be used in production out of the box.

### [MUI X](https://mui.com/x/)

Build complex and data-rich applications using a growing list of advanced React components, like the [Data Grid](https://mui.com/x/react-data-grid/), [Date and Time Pickers](https://mui.com/x/react-date-pickers/), [Charts](https://mui.com/x/react-charts/), [Tree Views](https://mui.com/x/react-tree-view/), etc.

### [Design kits](https://mui.com/design-kits/)

Pick your favorite design tool to enjoy and use Material UI components. Boost consistency and facilitate communication when working with developers.

* [MUI for Figma](https://mui.com/store/items/figma-react/) : A large UI kit with over 600 handcrafted MUI symbols for [Figma](/martindubenet/wed-dev-design/wiki/app-•-Figma).

&nbsp;
## Theme colors in MUI

### Neutral greys

Neutral `grey[]` color variables are used eveywhere in the native library to render UI components. But instead of hacking the cascade of color variables it is safer (for maintenance) to target those main component colors.

| color var | use it for | code example
| :--- | :--- | :---
| divider | All the borders of the UI elements EXCEPT for the [(form) inputs components](https://mui.com/material-ui/all-components/#inputs) | `<Box sx={{ borderBottom: 1, borderColor: 'divider' }}><Tabs /></Box>`

&nbsp;

## Dimensions in MUI

### Code color syntaxe

```react
<typography color="textPrimary">
<typography color={theme.palette.text.primary}>
// ⚠ Note
<typography sx={{ textShadow: `0 -1px 5px ${theme.palette.mode === 'light' ? '#0000001F' : '#00000080'}` }}>
```
> ⚠ Note: It is not recommanded to use #hex color values for theming in your component but it is supported. The best practice is to declare color variables in `themes/Light.ts` and `themes/Dark.ts`.

### Code spacing syntaxe

By default...
* `spacing` calculation units are incremented by **8** : <code>theme.spacing(2); // `${8 * 2}px` = '16px'</code>,
* `spacing` units are [_rem_](/martindubenet/wed-dev-design/wiki/css-•-Typography-and-fonts#rem-vs-em) values based on the `<body>`'s font-size of `16px`.

```react
<Box padding={2}>
<Box style={{ padding: theme.spacing(2) }}>
<Box sx={{ padding: 2 }}>
<Box sx={{ padding: '16px' }}>
<Box sx={{ padding: constConditionExample ? 0 : theme.spacing(2) }}>
<Box sx={{ backgroundColor: theme.elevation[1] }}
```

| spacing | rem | pixels
| ---: | ---: | ---:
| 0.5 | 0.25rem | 4px
| 1 | 0.5rem | 8px
| 2 | 1rem | 16px
| 3 | 1.5rem | 24px
| 4 | 2rem | 32px
| 5 | 2.5rem | 40px
| 6 | 3rem | 48px
| 7 | 3.5rem | 56px
| 7 | 3.5rem | 56px


### Icons

#### MUI icons
```react
import Delete as DeleteIcon from '@mui/icons-material';
export default function SvgMaterialIcons() {
  return (
    <DeleteIcon />
    <IconButton onClick={onClose} titleAccess="Close">
      <DeleteIcon />
    </IconButton>
  );
}
```

#### Custom SVG icons `<SvgIcon>`

1. Design your [**vectorial illutration** using the InkScape app](https://github.com/martindubenet/wed-dev-design/wiki/app-%E2%80%A2-InkScape-for-SVG-and-vectorial-image-editing)
1. Learn how to [code your illustration as an **SVG file**](/martindubenet/wed-dev-design/wiki/code-•-SVG-images)
1. Learn how to [code your SVG file as an MUI **SvgIcon** component](https://mui.com/material-ui/icons/#svgicon)

```react
<SvgIcon htmlColor={theme.primary[400]} fontSize="small">
  <MyCustomIcon />
</SvgIcon>
```

### Dealing with `max-width` for responsive containers
The expected usage of the following code is for designing responsive modal windows and columns that will adjust their width when viewed within small mobile device viewports.

#### Breakpoints VS Containers
In the documentation MUI propose to use breakpoints values on `maxWidth` prop for setting width on [Dialogs](https://mui.com/material-ui/react-dialog) but this is not what breakpoints are design for and on the long term can endup on a nightmare to maintain.

Instead, it is safer to create a custom set of variables in `themes/BaseThemeOptions.ts`. Refer to the existing `breakpoints` syntaxe and fill my proposed values if you don't where to start from.

| Variables | `breakpoints` values | `containersWidth` values
| :--- | :--- | :---
| `xxs` | — | `250`
| `xs` | `444` | `360`
| `sm` | `600` | `480`
| `md` | `900` | `600`
| `lg` | `1200` | `760`
| `xl` | `1536` | `1000`
| `xxl` | `1920` | `1300`
| `false` | `100%` | `100%`

> Notes
> 1. Inner gutters (`padding`) value is usually `spacing(4)` (32px) all around by default.
> 1. Nomenclature to use in your components: `maxWidth: theme.containersWidth.values.sm`


&nbsp;

&nbsp;
