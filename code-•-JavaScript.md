## UX tricks

### Smooth scrolling
This scrools to a particular set of coordinates within the document. ([_reference_](https://developer.mozilla.org/en-US/docs/Web/API/Window/scrollTo))
```js
window.scrollTo({ top: 500, behavior: 'smooth' });
```

&nbsp;

## SEO tricks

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

