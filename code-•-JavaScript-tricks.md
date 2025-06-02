&#91;&nbsp; [JavaScript Basics](/martindubenet/wed-dev-design/wiki/JavaScript-Basics)  &nbsp;&#93;&#91;&nbsp; _JavaScript Tricks_  &nbsp;&#93;&#91;&nbsp; [Vue.js &amp; Vuetify](/martindubenet/wed-dev-design/wiki/solution-•-Vue.js-and-Vuetify) &nbsp;&#93;

# JavaScript Tricks

* [Native properties and methods objects](https://www.w3schools.com/jsref/dom_obj_all.asp) to access HTML elements from the DOM.
* Methods for digging within an Array by [Étienne Talbot ](https://medium.com/@etiennetalbot):
   * [Using .filter() .map() and .reduce()](https://medium.com/poka-techblog/simplify-your-javascript-use-map-reduce-and-filter-bd02c593cc2d)
   * [Using .find() and .some()](https://medium.com/poka-techblog/simplify-your-javascript-use-some-and-find-f9fb9826ddfd)


&nbsp;

## Performance

### When DOM is ready

Parameters to delay the execution of JavaScript declared within the **head tag** of an HTML document : `sync difer`
```html
<head>
    <script src="…" sync defer></script>
</head>
```

Or encapsulate the code within a function that gets loaded _after_, ounce the DOM is loaded.
```js
function init() {
    const p = document.querySelector('p');
    console.log(p);
}
document.addEventListener('DOMContentLoaded', init);
```


&nbsp;

## UX

### Smooth scrolling
This scrools to a particular set of coordinates within the document. ([_reference_](https://developer.mozilla.org/en-US/docs/Web/API/Window/scrollTo))
```js
window.scrollTo({ top: 500, behavior: 'smooth' });
```
This [YouTuber tutorial](https://youtu.be/9nh0snfJ7Ao?t=234) is more detailed on how to acheive a _global_ smooth srolling experience with page anchors. He also shared his [tutorial code in **CodePen**](https://codepen.io/codefoxx/pen/eYWbBWw).
```js
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        document.querySelector(this.getAttribute('href')).scrollIntoView({
            behavior: 'smooth'
        });
    });
});
```


&nbsp;

## SEO

### Google Tag Manager (_GTM_)

Create the DIV element dynamically to work around GTM
```html
<script>
    var chatDiv = document.createElement('div');
    chatDiv.className = 'fb-customerchat';
    chatDiv.setAttribute('page_id', '1234567890123');
    document.body.appendChild(chatDiv);
</script>
```

### Print text strings in different formats

#### From PascalCase to kebab-case
Useful to convert a copy/pasted ReactJS file name as variable complient to CSS `className` in the DOM.

> Gemini 2.5 Flash
> ```js
> function pascalToKebabCase(pascalCaseString: string): string {
>   if (!pascalCaseString) {
>     return '';
>   }
>   return pascalCaseString
>     .replace(/([a-z0-9]|(?=[A-Z]))([A-Z])/g, '$1-$2')
>     .toLowerCase();
> }
> 
> // Usage examples :
> console.log(pascalToKebabCase('HelloWorld'));         // "hello-world"
> console.log(pascalToKebabCase(''));                   // ""
> console.log(pascalToKebabCase('Solo'));               // "solo"
> ```


&nbsp;

## Trustworthy JS Libraries

* https://github.com/alpinejs/alpine
