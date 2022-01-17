### [Trim function to control the ponctuation of array values](https://stackoverflow.com/questions/12837472/concat-with-glue-join-using-mustache-js/26109250)

> Original problem gets a trailing coma : `Item 1, Item 2, Item 3, Item 4,`

```js
/**
 * Mustache function file
 */
{
  "items": [
    {"display": "Item 1"},
    {"display": "Item 2"},
    {"display": "Item 3"},
    {"display": "Item 4"}
  ],
  "trim": function () {
    return function (text, render) {
      return render(text).replace(/(,\s*$)/g, ''); // trim trailing comma and whitespace 
    }
  }
}
```
```js
/**
 * Mustache template file
 */
{{#items}}{{display}}, {{/items}}

```
```html
<!--
 * DOM rendered (without coma after the last value of the array)
 -->
Item 1, Item 2, Item 3, Item 4
```