&#91;&nbsp; [React TypeScript coding](/martindubenet/wed-dev-design/wiki/solution-•-React-TypeScript-coding)  &nbsp;&#93;&#91;&nbsp; [React JSX templates](https://github.com/martindubenet/wed-dev-design/wiki/solution-•-React-JSX-templates)  &nbsp;&#93;&#91;&nbsp; _React MUI component library_  &nbsp;&#93;&#91;&nbsp; [Gatsby.React on Netlify](/martindubenet/wed-dev-design/wiki/solution-•-Gatsby.React-on-Netlify)  &nbsp;&#93;

# React MUI (_Google Material UI_) component library

* [**mui.com**](https://mui.com/)
* Google's [**material.io**](https://material.io/) and it's [Material Design Kit for _Figma_](https://www.figma.com/community/file/1035203688168086460/material-3-design-kit)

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

## Dimensions in MUI

### Theme spacing syntaxe

```react
<Box padding={2}>
<Box sx={{ padding: '16px' }}>
<Box sx={{ padding: theme.spacing(2) }}>
<Box sx={{ paddingTop: 2 }}>
<Box sx={{ paddingTop: 2, boxShadow: `0 -1px 5px ${theme.palette.mode === 'light' ? '#0000001F' : '#00000080'}` }}>
```

BY default the spacing calculation units are incremented by 8.
```react
| Absolute | Pixels
| :---: | :---
| 0.5 | 4px
| 1 | 8px
| 2 | 16px
| 3 | 24px

### [MUI Dialogs](https://mui.com/material-ui/react-dialog) `maxWidth` prop dimensions

> Gutters (`margin`) value is always `32px` all around.

| Vars | Max-width dimensions
| :--- | :---
| `false` | `100%`
| `xs` | `444px`
| `sm` | `600px`
| `md` | `900px`
| `lg` | `1200px`
| `xl` | `1536px`



&nbsp;

&nbsp;
