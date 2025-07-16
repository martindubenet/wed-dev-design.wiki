## Popover modals
Popover is an **HTML attribute** (`popover`, `popovertarget` and optionally [`popovertargetaction`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/popoverTargetAction) on a form [`<input type="button">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/button)) that can be **applied on different Ui (aria) elements** such as _menu_, _listbox_, _tree_, _grid_, and _dialog_. It relies on some reserved HTML properties and CSS pseudo-classes to style it.

> _Some examples below are based on this_ [1hr Youtube tutorial](https://youtu.be/oXSFwix7eR8?si=jP70OwMnPCtJxy1G) _about **modern CSS** published in November 2024 about this_ [Github project](https://github.com/google/io-connect-2024-ui-workshop/tree/main).
> ```html
> <button type="button" popovertarget="lightbox">Open lightbox<button>
> <figure id="lightbox" class="modal" popover></figure>
> ```
> ```css
> ::backdrop { /* the shadow layer behind the popover modal */ }
> :popover-open { /* style popover content when in active mode */ }
> ```
> Read more about [Popover API](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API).

Real life usage :
* [Popover positionning](https://mdn.github.io/dom-examples/popover-api/popover-positioning/) is ideal for displaying **Alert Message** or [**Help** or **🛈 Info**](https://mdn.github.io/dom-examples/popover-api/toggle-help-ui/) in a corner of the viewport.
* [Nested popovers](https://mdn.github.io/dom-examples/popover-api/nested-popovers/) is ideal for **Navigation Menu**.
* [Popover hints](https://mdn.github.io/dom-examples/popover-api/popover-hint/) is ideal pour **Tootltips**.


&nbsp;

## Dialog modals
The `<dialog>` is an HTML element that is a type of `popover` with the design particularity of always been **centered position** to the viewport and **isolating interaction** to the inner dialog contents. Any click event out of the dialog is closing it.
> ```html
> <button type="button" role="button" aria-haspopup="dialog" popovertarget="DialogExample">Show dialog<button>
> <dialog id="DialogExample" class="modal" aria-modal="true" popover>
>  <header>
>    <h1>Dialog title</h1>
>    <button type="button" role="button" aria-label="Close this window" autofocus>&otimes;</button>
>  </header>
>  <p>Lorem ipsum paragraph</p>
> </dialog>
> ```
> Read more about [_Clarifying the relationship between Popovers and Dialogs_](https://css-tricks.com/clarifying-the-relationship-between-popovers-and-dialogs/) or technical reference about [_Creating a modal dialog_](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog#creating_a_modal_dialog).
