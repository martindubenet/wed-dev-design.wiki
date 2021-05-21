### Ressources
* [Native properties and methods objects](https://www.w3schools.com/jsref/dom_obj_all.asp) to access the DOM.
* [Using .find() and .some()](https://link.medium.com/sF4khWzmrgb)

<p>&nbsp;</p>

## Basic block

```
<script></scipt>
```
Create the DIV element dynamically to work around GTM
```
<script>
    var chatDiv = document.createElement('div');
    chatDiv.className = 'fb-customerchat';
    chatDiv.setAttribute('page_id', '1234567890123');
    document.body.appendChild(chatDiv);
</script>
```