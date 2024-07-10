&#91;&nbsp; [React TypeScript coding](/martindubenet/wed-dev-design/wiki/solution-•-React-TypeScript-coding)  &nbsp;&#93;&#91;&nbsp; _React JSX templates_  &nbsp;&#93;&#91;&nbsp; [React MUI component library](/martindubenet/wed-dev-design/wiki/solution-•-React-MUI-component-library)  &nbsp;&#93;&#91;&nbsp; [_Gatsby.React on Netlify_](/martindubenet/wed-dev-design/wiki/solution-•-Gatsby.React-on-Netlify)  &nbsp;&#93;

# React JSX templates

## React Lexicon

<dl><dt>Components</dt>
<dd>Independent and reusable bits of code. They serve the same purpose as JavaScript functions, but work in isolation and return HTML. Components come in two types, « <i>Class</i> » components and « <i>Function</i> » components.</dd>
<dt>Helmet</dt>
<dd>Refers to the HTML <b><code>&lt;head></code></b> section that contains <code>&lt;meta></code> datas for SEO but also global <code>&lt;link type="stylesheet"></code> files and component relative CSS  <code>&lt;style></code> loaded in the page.</dd>
<dt>JSX</dt>
<dd>Acronyme for « <i>JavaScript XML</i> ». JSX allows us to write HTML in React. JSX makes it easier to write and add HTML in React. This is a commonly used as file extension for <b>React templates</b>.</dd>
<dt>Props</dt>
<dd>Props are <b>arguments</b> passed into React components. Props are passed to components via HTML attributes. props stands for properties.</dd>
<dt></dt>
<dd></dd>
</dl>


&nbsp;

## [React School](https://react.school)

### JSX vs HTML

1. Any HTML element can be used within JSX,
1. JSX requires all (HTML) tags to be closed either by a dedicated closing tag `<*>…</*>` OR by a **self-closing** orphan tag  `<* … />`.
1. HTML tag attributes MUST be « _camelCase_ » and CAN NOT contain [JavaScript reserved words](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#reserved_words).
   > * HTML ~~`class="…"`~~ is `className="…"` in JSX,
   > * HTML ~~`onclick=(…)`~~ is `onClick={…}` in JSX.
1. In JSX, JavaScript expressions can be evaluated when within curly brackets `{…}` but JavaScript statements (like `if`) are invalid.
1. Style attributes must be in object notation and values wrapped in signgle-quotes instead of a plain string within double-quotes of the HTML
   > * HTML : `<div style="margin: 10px; padding: 5px">…</div>`
   > * JSX : `<div style={{margin: '10px'; padding: '5px'}}>…</div>`

## React Components

### Functional component

This is simply a normal JavaScript function
```js
Function FunctionalComponentExample() {
  return <p>This string is a functional component</p>;
}
```

Arrow function example as functional component
```js
const Phrase = () => <p>This string is an arrow functional component</p>;
```

### Styled components

Since it is a bad practice write CSS inside an Object, we avoid using HTML’s inline `style` attributes on components.

Instead using a **`styled-component`** is the preferable practice since this allow us to rely on props flexibility commonly refereed to as « CSS-in-JS ». In these case props allow us to set parameters for our component to follow style guides from designers.



&nbsp;

## Ui Libraries

### Redux

https://react-redux.js.org



&nbsp;

&nbsp;