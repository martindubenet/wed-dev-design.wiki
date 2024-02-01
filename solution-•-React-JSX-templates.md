&#91;&nbsp; [_React TypeScript coding_](/martindubenet/wed-dev-design/wiki/solution-•-React-TypeScript-coding)  &nbsp;&#93;&#91;&nbsp; React JSX templates  &nbsp;&#93;&#91;&nbsp; [_Gatsby.React headless CMS on Netlify_](/martindubenet/wed-dev-design/wiki/solution-•-Gatsby.React-headless-CMS-on-Netlify)  &nbsp;&#93;

# React JSX templates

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