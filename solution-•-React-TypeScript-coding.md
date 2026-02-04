&#91;&nbsp; _React TypeScript coding_  &nbsp;&#93;&#91;&nbsp; [React JSX templates](/martindubenet/wed-dev-design/wiki/solution-•-React-JSX-templates)  &nbsp;&#93;&#91;&nbsp; [React MUI component library](/martindubenet/wed-dev-design/wiki/solution-•-React-MUI-component-library)  &nbsp;&#93;&#91;&nbsp; [Gatsby.React on Netlify](/martindubenet/wed-dev-design/wiki/solution-•-Gatsby.React-on-Netlify)  &nbsp;&#93;

# React coding

## [React Router](https://luqmanshaban.medium.com/react-router-a-step-by-step-guide-4c5ec964d2e9)

React Router is a popular library for managing client-side routing in React applications. It allows you to create complex, multi-page web applications that feel like traditional websites while still being single-page applications (SPAs) under the hood. With React Router, you can define and manage routes, enabling users to navigate through different views of your application without having to request a new HTML page from the server.

### _Using React Router to make content visible only if the URL contains localhost_

1. Google Gimini = https://g.co/gemini/share/ab9b8348a7d9
1. Stackoverflow : [How to setup react-router to work on localhost and deployment URL under path](https://stackoverflow.com/questions/46186542/how-to-setup-react-router-to-work-on-localhost-and-deployment-url-under-path)


&nbsp;

## Models.ts

### Export methods

* Type : `export type PropertyName {}`
* Interface : ` export interface PropertyName {}`

> **Github Copilot =** Both `interface` and `type` can be used to define object types in TypeScript. It ultimately depends on your personal preference and the specific requirements of your project.

&nbsp;

## Models.tsx

### Importing

```react
import {
  Paper,
  SvgIcon,
  useMediaQuery
} from '@mui/material';
import {
  CloseFullscreen as CloseFullScreenIcon,
  OpenInFull as OpenInFullScreenIcon
} from '@mui/icons-material';
```

&nbsp;

## Dev tips and tricks

### When you get EsLint errors in VS Code Editor view:
   1. Position your cursor hover that (red underlined) error and click <kbd>⌃Ctrl</kbd>+<kbd>.</kbd>,
   2. The pop-up will appear with a list of proposed actions to click to fix this error.


### Scroll to in React

> [Scroll To An Element On Click In React](https://medium.com/@taraparakj75/scroll-to-an-element-on-click-in-react-2be0fdd21129#2c56) using [`Element.Scrollintoview()` method](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView) to target an element from the DOM.


&nbsp;

&nbsp;