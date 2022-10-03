&#91;&nbsp; _JavaScript Basics_  &nbsp;&#93;&#91;&nbsp; [JavaScript Tricks](/martindubenet/wed-dev-design/wiki/code-•-JavaScript-tricks) &nbsp;&#93;&#91;&nbsp; [Vue.js &amp; Vuetify](/martindubenet/wed-dev-design/wiki/solution-•-Vue.js-and-Vuetify) &nbsp;&#93;

# JavaScript Basics

&nbsp;

## Lexicon

1. **CRUD** : Create, Read, Update, and Delete

&nbsp;

## #1. JavaScript nomenclature

Query selector
```html
<script>
    const p = document.querySelector('p');
    console.log('p');
</script>
```


&nbsp;

## #1.1 Variables and Statements

> _Semi-columns `{ }` are code **blocks**._

New variables in JavaScript are declared using one of three keywords: `let`, `const`, or `var`. The first two been more modern (part of ES6) and precise are a *Best Practices* while `var`, who is NOT obsolete but just not a good practice, was traditionally the only way to declare a variable in JavaScript. A variable declared with the `var` keyword is available from the function it is declared in.

| declaration | efficiency | editable | type | level | description
|:---:|:---:|:---:|:---:|:---:|:---
| **`const`**  |★★★|❌| Constant | Block | It allows you to declare variables whose values are _never_ intended to change (_within its original scope_).
| **`let`** |★★☆|✔| Variable | Block | The declared variable is available from the block it is enclosed in.
| **`var`** |★☆☆|✔| Variable | Function | It is also the most common declarative keyword because it dates back from the beginnings of JS. It does not have the restrictions that the other two keywords have.

If you declare a variable without assigning any value to it, its **type** is `undefined`.

We use these variable statements only the first time we declare a variable. Once it is declare just **refer to it by its name without the statement** as prefix.

### Typographical convention

1. ★★★ **c**hamelCase
1. ★★☆ snake_case
1. ★☆☆ **P**ascalCase
1. ☆☆☆ kebab-case ❌

Although *PascalCase* is NOT an error, Good Practice is to **start with a lower chamelCase** character since Uppercase refers to a class.

#### Prefixes: a > z

*Dolor signs* (`$`) and *Underscores* (`_`) are the only NOT alphabetical characters that can be used at the beginning of a variable name BUT you should NOT use them because every time a developer sees these two characters he/she refers to it as:

1. ***Dolor signs*** (`$`) is used by the very popular [jQuery](https://jquery.com/).
2. ***Underscores*** (`_`) is used by an other popular library called [LoDash](https://lodash.com/).

### Summary #1

```js
// Function scoped
var functionVariable    = 'Old fashion editable variable';

// Block scoped
const blockVariable1    = true; // default
let blockVariable2      = 'New editable variable';
```



&nbsp;

## #1.2. Objects

Air quotes or sub-variables contains within an object:
```js
// In file.js
const person = {
  firstName: 'John';
  lastName: 'Tremblay';
  age: 50
};

// In console
person.firstName
//> John
```




&nbsp;

## #1.3. Types

> _JavaScript programs manipulate values, and those values all belong to a **type**._
>
> [developer.mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/A_re-introduction_to_JavaScript)

To know what type of a value (in web inspector console) just type `typeof`. (ex: `typeof thisValue`)

#### Common types:

1. [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#string_type) are sequences of UTF-16 Unicode characters. At it's core a _string_ is an array composed of a simple set of alphanumeric Unicode character values. We can use _strings_ like _objects_. They have _methods_  that allow you to manipulate the string and access information about them.
1. [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#number_type) and it’s [BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#bigint_type) (_Big Interger_) variant.
1. [Boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#boolean_type)
1. [Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#symbol_type) (_new in ES2015_) is a way to do unique identifier in JavaScript.
1. [**Object**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#objects)
   * [Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function)
   * [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
   * [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
   * [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
1. [null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#null_type)
1. [undefined](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#undefined_type)

### String type

#### Backtick «`»
We can compose a **multi-line declaration** when incapsulated within _back-tick_ characters (instead of single or double quotes).

#### Interpolation
Interpolation is when you put **a variable within a string**.

#### Summary
When within backticks (instead of quotes) a string can print an interpolation.
```js
let quotedString          = 'Martin';
const backtickedString    = `Hello my name is ${quotedString}. I am ${2021 - 1971} years old.`;
const backtickedHtmlBlock = `
  <div>
    <p>${backtickedString}</p>
  </div>
`;
document.body.innerHTML = backtickedHtmlBlock;
```

### Number type

We can do maths right from within the web inspector console using `Math.…`. (ex: `Math.PI * myVarTypeNumber`)

#### Mathematical terms translation

||type| [english](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Math) | [french](https://developer.mozilla.org/fr/docs/Learn/JavaScript/First_steps/Math)
| :---: | :---: | :--- | :--- |
|`+`| Operator | Addition | _Addition_
|`++`|| Increment | _Incrémentation_
|`-`| Operator | Subtraction | _Soustraction_
|`--`|| Decrement | _Décrémentation_
|`*`| Operator | Multiplication | _Multiplication_
|`/`| Operator | Division| _Division_
|`%`| Operator | Modulo | _Reste_
|`**`| Operator | Exponent | _Exposant_
|`+=`| Assignmentation | Addition | _Addition_
|`-=`| Assignmentation | Subtraction | _Soustraction_ | 
|`*=`| Assignmentation | Multiplication | _Multiplication_
|`/=`| Assignmentation | Division| _Division_
|`**=`| Assignmentation | Exponent | _Exposant_
|`===`| Comparaison | Strict equality | _Égalité stricte_
|`!==`| Comparaison | Strict-non-equality | _Non-égalité stricte_
|`<`| Comparaison | Less than | _Inférieur à_
|`>`| Comparaison | Greater then | _Supérieur à_
|`<=`| Comparaison | Less than **or** equal to | _Inférieur **ou** égal à_
|`>=`| Comparaison | Greater than **or** equal to | _Supérieur **ou** égal à_
|`!`| Logical | NOT | _ET_
| <code>&#124;&#124;</code> | Logical | OR | _OU_
|`&&`| Logical | AND | _ET_
| <code>&#124;&#124;=</code> | Logical assignment | OR | _Affectation après le_ OU _logique_
|`&&=`| Logical assignment | AND | _Affectation après le_ ET _logique_
|`??=`| Logical assignment | Nullish | _Affectation après la coalescence des nuls_

#### Round
Rounds decimals to a specific number of digits. See [Stackoverflow about this](https://stackoverflow.com/questions/11832914/how-to-round-to-at-most-2-decimal-places-if-necessary)
```js
let myNumber = 99.5599
Math.round(myNumber * 100) / 100
//> 99.56
```
#### Floor -VS- Ceil
```js
Math.floor(20.9999)
//> 20
Math.ceil(20.9999)
//> 21
```
#### Modulo operator `%`
In mathematics _modulo_ is the **left over of a division**
```js
// 10 cyclists for 3 tandem bikes. How many won't ride?
10 % 3
//> 1
```
#### Not a number
`NaN` : «_Not a Number_» is a (type) number!

#### Equals in Boolean type
1. `===` : Checks that both **value** AND **type** are the sames.
1. `==` : Checks ONLY the value.

### Integer VS strings

#### Toggle it [`toString`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toString) or [`parseInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)
```js
let $string = '99';
let $digit  = parseInt($string);
let $string = $digit.toString();
```


&nbsp;

## #1.4 States

| _boolean state_ | `true` | `empty` | `null` | `undefined` | `false`
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Truthy** (`1`) |✅|✅|⬜|⬜|⬜
| **Falsy** (`0`) |⬜|⬜|❎|❎|❎

### _Falsy_ -VS- _Truthy_ boolean statements

> _All (declared) values are **truthy** unless they are defined as **falsy**._

* A _falsy_ (sometimes written “falsey”) value is a value that is considered false when encountered in a Boolean context.
* A _truthy_ value is a value that is considered true when encountered also in a Boolean context.

### Null -VS- Undefined -VS- Empty statements

* An _undefined_ statement is declared, it exist in the code, but no value as been assigned to it.
* A _null_ statement is both declared and defined but the assigned value is `null`.
* An empty statement is used to provide no statement, although the JavaScript syntax would expect one.

```js
let undefinedVar;
let nullVar = null;
let emptyVar = '';
```
In JavaScript `null` is a primitive value that represents the intentional absence of any object value.

### Conditional (ternary) operator
This operator is frequently used as a shortcut for the `if` statement.
```js
myVar ? positiveState : negativeSate;
myString ? '👍' : '👎';
```


&nbsp;

## #1.5. Properties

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

## #1.6. Methods

> _Methods are functions stored as object properties._
>
> [w3schools](https://www.w3schools.com/js/js_object_methods.asp)

In a function `this` is a reserve keyword that refer to the _owner_ of that function.

### Object Methods

```js
const objectName = {
    staticProperty: 'This is a string stored as an object property',
    dynamicProperty: {
        return 'This is a function stored as an object property';
    }
}
```

To access an object method : `objectName.dynamicProperty()`

* `name = objectName.dynamicProperty();` : **Access** the method (_to execute the function_),
* `name = objectName.dynamicProperty;` : **Returns** the function definition.



&nbsp;

## #2. Functions

> « _What hapens in a function stays in a function_ »

A particularity of JavaScript is the ability to pass functions within functions which is not a common feature in programming languages.

## #2.1 Parameters and Arguments

1. _Parameters_ are variables listed as a part of the function definition.
1. _Arguments_ are values passed to the function when it is invoked.

A [_parameter_](https://developer.mozilla.org/en-US/docs/Glossary/Parameter) is a named variable passed into a function. Parameter variables are used to import [arguments](https://developer.mozilla.org/en-US/docs/Glossary/Argument) into functions.

**An _argument_ can be a parameter OR an object**

> _In this case it is implicitly passed just like the `this` **parameter**. It is a local variable accessible within all functions and contains an entry for each argument passed to that function. The **arguments object** is an array-like construct which can be used to access arguments passed to the function even if a matching parameter isn’t explicitly defined._<br> ([source](https://codeburst.io/parameters-arguments-in-javascript-eb1d8bd0ef04))


```js
function nameOfFunction(parameter) {
  console.log(parameter); // Output = foo
}

const argument = 'foo';

nameOfFunction(argument);
```

By default Function's variables are NOT accessible outside of the body of that function.
To have access to the function results you have to:

1. **Define** a `function`,
1. **Name** the function,
1. **Return** it from within the function body ([_Implecit return_](https://waylonwalker.com/explicit-vs-implicit-returns-in-javascript/)),
1. **Call** (_or **Run**_) it from outside the function body,
1. **Capture** the returned function as a new global variable.

> _In a function anything declared AFTER the `return` line will get ignore because the return declares the end of the processing._

```js
// Definition of the function
function nameOfFunction() {
    // Body of the function (or Block)
    const functionVariable = 100 * 1.13;

    return nameOfFunction;
}

// Capture the called function as a global variable
const globalVariable = nameOfFunction();
```

Arguments
```js
function nameOfFunction(functionArgument) {
    return `The function argument is ${functionArgument}`;
}
```

## #2.2 Expressions and Operators

### Expressions VS Statements

> _Any unit of code that can be evaluated to a value is an **expression**. Since expressions produce values, they can appear anywhere in a program where JavaScript expects a value such as the arguments of a function invocation._
>
> _A **statement** is an instruction to perform a specific action. Such actions include creating a variable or a function, looping through an array of elements, evaluating code based on a specific condition etc. JavaScript programs are actually a sequence of statements._


### Hoisting

> «_Functions are [first class citizen](https://en.wikipedia.org/wiki/First-class_citizen), they are happy when privileged!_»

Anonymous function is **NOT valid** in JavaScript …
```js
function(anonymousFunction) {
    return `This ${anonymousFunction} is NOT valid!`;
}
```
… But an anonymous function contained within a variable _IS VALID_ even if it gives you errors …
```js
const containedFunctionVariable = function(anonymousFunction) {
    return `This contained ${anonymousFunction} is VALID but gives errors.`;
}
```
… But if you declare it in a regular declaration format it turns out **VALID without errors** …
```js
function declaringFunction(anonymousFunction) {
    return `This declared ${anonymousFunction} is VALID without errors!`;
}
```
… This is because **functions are [hoisted](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting)** and variables are NOT.

> _Hoisting is JavaScript’s default behavior of moving declarations to the top._

### Arrow functions

The fat arrow `=>`, a function inception symbol
> _In programming `=>` is called a **fat arrow** -VS- `->` are skinny arrow._

No brackets shorthand method
> _Some arrow functions use parentheses `()` while others use braces (_curly brackets_) `{}` . This key difference is that parentheses will **implicitly return** the last statement while **braces require an [explicit return](https://waylonwalker.com/explicit-vs-implicit-returns-in-javascript/)** statement._

This method of declaring functions in JavaScript dates from ES6 (2015). Arrow functions introduced a new way of writing concise functions.
It’s like a _one line_ method of declaring functions contained within variables.

```js
// 1. Original function
function inchToCm(inches) {
    const cm = inches * 2.54;
    return cm;
}

// 2. Slightly optimised function
function inchToCm(inches) {
    return inches * 2.54;
}

// 3. Make this a variable contained function
const inchToCm = function(inches) {
    return inches * 2.54;
}

// 4. A more concise (explicit return) method
const inchToCm = (inches) => {
    return inches * 2.54;
}

// 5. Implecit return method (one line without curly brackets)
const inchToCm = (inches) => inches * 2.54;

// 6. When only one argument it does NOT requires parentheses
const inchToCm = inches => inches * 2.54;
```

### Immediately Invoked Function Expression (_IIFE_)

> _In JavaScript parenthesis `()` are prioritised for the rendering order._

The following function is NOT valid because it is NOT run first…
```js
function() {
   return 'NOT Valid function generates an ERROR';
}
```
… Wrap the same undefined function within parenthesis `()` will make it run first…
```js
(function() {
   return 'OK function';
});
```
… Add an other set of parenthesis `()` at the end and _VOILÀ!_
```js
(function() {
   return 'VALID function!';
})();
```

### Closures

JavaScript is able to create functions within a function and can still reach outside to the parent function scope even when this parent is done running. It's values are still in memory, so accessible at a later time. Useful for **complex context** where a same function deserve a larger needs.



&nbsp;

# #3. Debugging tools

## Console log options
```js
console.log('Any string of text');
console.error('This displayes a RED flag');
console.warning('This displays a YELLOW flag');
console.table([{th1:'td1', th2:'td2', th3:3}]);
console.dir(document);

console.clear();

console.group('Any group identifier');
console.log('First item');
console.log('Second item');
console.groupEnd('Any group identifier');

console.time('Counter');
for(var i = 0; i < 2000; i++){
  console.log(i);
}
console.timeEnd('Counter');
```

## Browser web inspectors

* **Chrome**
   * [_Debugging JavaScript using DevTools 101_](https://www.youtube.com/watch?v=H0XScE08hy8) tutorial

&nbsp;

# #4. Object Oriented Programming (_OOP_)

[Object oriented method](https://www.freecodecamp.org/news/state-in-javascript-explained-by-cooking-a-simple-meal-2baf10a787ee/#object-oriented-method-using-state-)


&nbsp;

&nbsp;
