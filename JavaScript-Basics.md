### Variables

New variables in JavaScript are declared using one of three keywords: `let`, `const`, or `var`.

1. `let` allows you to declare block-level variables. The declared variable is available from the block it is enclosed in.
1. `const` allows you to declare variables whose values are never intended to change. The variable is available from the block it is declared in.
1. `var` is the most common declarative keyword. It does not have the restrictions that the other two keywords have. This is because it was traditionally the only way to declare a variable in JavaScript. A variable declared with the `var` keyword is available from the function it is declared in.

> If you declare a variable without assigning any value to it, its **type** is `undefined`.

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



