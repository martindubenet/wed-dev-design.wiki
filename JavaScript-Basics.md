#### querySelector

```html
<script async defer>
    const p = document.querySelector('p');
    console.log('p');
</script>
```

#### When DOM is ready

Parameters to delay the execution of JavaScript when within the **head tag** : `sync difer`

```html
<head>
    <script src="…" sync defer></script>
</head>
```

&nbsp;

## Variables and Statements

> _Semi-columns `{ }` are code **blocks**._

New variables in JavaScript are declared using one of three keywords: `let`, `const`, or `var`. The first two been more modern (part of ES6) and precise are a *Best Practices* while `var`, who is NOT obsolete but just not a good practice, was traditionally the only way to declare a variable in JavaScript. A variable declared with the `var` keyword is available from the function it is declared in.

| variable | editable | level | description | efficiency
| :---: | :---: | :---: | :---  | :---:
| **`const`** |❌| Block | It allows you to declare variables whose values are never intended to change (within its original scope). | ★★★
| **`let`** |✔| Block | The declared variable is available from the block it is enclosed in. | ★★☆
| **`var`** |✔| Function | It is also the most common declarative keyword because it dates back from the beginnings of JS. It does not have the restrictions that the other two keywords have. | ★☆☆

1. **`const` (_constance_)** is the default block-level variable declaration. It allows you to declare variables whose values are never intended to change (within its original scope).
1. **`let`** is a block-level editable variable. The declared variable is available from the block it is enclosed in.
1. **`var`** is a function-level editable variable. It is also the most common declarative keyword because it dates back from the beginnings of JS. It does not have the restrictions that the other two keywords have.

If you declare a variable without assigning any value to it, its **type** is `undefined`.

We use these variable statements only the first time we declare a variable. Once it is declare just **refer to it by its name without the statement** as prefix.

### Typographical convention

1. ★★★ **c**hamelCase
1. ★★☆ snake_case
1. ★☆☆ **P**ascalCase
1. ☆☆☆ kebab-case ❌

All tho *PascalCase* is NOT an error, Good Practice is to **start with a lower chamelCase** _character since Uppercase refers to a class.

#### Prefixes: a > z

*Dolor signs* (`$`) and *Underscores* (`_`) are the only NOT alphabetical characters that can be used at the beginning of a variable name BUT you should NOT use them because every time a developer sees these two characters he/she refers to it as:

1. ***Dolor signs*** (`$`) is used by the very popular [jQuery](https://jquery.com/).
2. ***Underscores*** (`_`) is used by an other popular library called [LoDash](https://lodash.com/).

#### Résumé

```js
// Function scoped
var functionVariable    = 'Old fashion editable variable';

// Block scoped
const blockVariable1    = true; // default
let blockVariable2      = 'New editable variable';
```

&nbsp;

## Types

> _JavaScript programs manipulate values, and those values all belong to a **type**._
>
> [developer.mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)

#### Common types:

* **_Arrays_** are special a kind of object,
* **_Functions_** are just a special type of object,
* **_Strings_** are sequences of UTF-16 Unicode characters. At it's core a _string_ is an array composed of a simple set of alphanumeric Unicode character values. We can use _strings_ like _objects_. They have _methods_  that allow you to manipulate the string and access information about them.
* _Numbers_
   * **NaN** : _Not a Number_



&nbsp;

## Properties

> _Properties are the values associated with a JavaScript object._<br>
> _A JavaScript object is a collection of unordered properties._<br>
> _Properties can usually be changed, added, and deleted, but some are read only._
>
> [w3schools](https://www.w3schools.com/js/js_object_properties.asp)

Access nested objects using either _dot_ or brackets:

* `myObj.cars.car2;`
* `myObj.cars["car2"];`
* `myObj["cars"]["car2"];`



&nbsp;

## Methods

> _JavaScript methods are actions that can be performed on objects._<br>
> _A JavaScript method is a property containing a function definition._<br>
> _**Methods are functions stored as object properties.**_
>
> [w3schools](https://www.w3schools.com/js/js_object_methods.asp)

In a function `this` is a reserve keyword that refer to the _owner_ of that function.

### Object Methods

To access an object method : `objectName.methodName()`

* `name = person.fullName();` : Accesse the method,
* `name = person.fullName;` : Returns the function definition.



