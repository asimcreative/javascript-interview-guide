# 13. DOM and Events

Event propagation (capturing, target, bubbling), event delegation, `target` vs `currentTarget`, stopping events, listener options, layout thrashing, safe DOM text APIs and script loading. These examples need a browser, so they are not executed by `npm test`.

[Back to contents](../README.md#contents)

---

### 1. What are the capturing, target and bubbling phases of an event? `Junior`

<details>
<summary>Show answer</summary>

When an event is dispatched on an element, it travels through the DOM in three phases:

1. **Capturing**: from `window` down through the ancestors to the target's parent.
2. **Target**: at the element where the event happened.
3. **Bubbling**: back up from the target through its ancestors to `window`.

`addEventListener(type, handler)` listens during the **bubbling** phase by default. Pass `{ capture: true }` (or `true`) to listen during capturing.

```html
<div id="outer">
  <button id="inner">Click</button>
</div>
<script>
  const log = (label) => () => console.log(label);
  outer.addEventListener('click', log('outer capture'), { capture: true });
  outer.addEventListener('click', log('outer bubble'));
  inner.addEventListener('click', log('button'));
  // Clicking the button logs: outer capture, button, outer bubble
</script>
```

Not every event bubbles: `focus`, `blur`, `mouseenter`, `mouseleave`, `load` and `scroll` (on elements) do not. Use their bubbling counterparts when you need delegation: `focusin`/`focusout` instead of `focus`/`blur`, `mouseover`/`mouseout` instead of `mouseenter`/`mouseleave`. You can check `event.bubbles` at runtime.

</details>

### 2. What is event delegation and why is it useful? `Mid`

<details>
<summary>Show answer</summary>

Event delegation means attaching **one listener to a common ancestor** instead of a listener on every child, and using the event's `target` to find out which child was involved. It works because most events bubble.

Benefits:

- one listener instead of hundreds, so less memory and faster setup for long lists;
- **elements added later work automatically**, without re-binding;
- less cleanup when items are removed.

```html
<ul id="todo-list">
  <li data-id="1">Buy milk <button class="delete">Delete</button></li>
  <li data-id="2">Write code <button class="delete">Delete</button></li>
</ul>
<script>
  document.getElementById('todo-list').addEventListener('click', (event) => {
    // target may be a nested element (an icon inside the button), so use closest()
    const button = event.target.closest('button.delete');
    if (!button || !event.currentTarget.contains(button)) return;

    const item = button.closest('li');
    console.log('delete todo', item.dataset.id);
    item.remove();
  });
</script>
```

`closest()` handles clicks on nested elements inside the button, and the `contains` check makes sure the match is inside the list, not in an ancestor above it. Delegation does not work for events that do not bubble (use `focusin` instead of `focus`), and very frequent events such as `mousemove` on a large container may need extra care.

</details>

### 3. What is the difference between `event.target` and `event.currentTarget`? `Junior`

<details>
<summary>Show answer</summary>

- **`event.target`** is the element where the event **originated** (the innermost element that was clicked). It stays the same as the event propagates.
- **`event.currentTarget`** is the element whose listener is **currently running**, which is the element you called `addEventListener` on. It changes as the event moves through the tree, and is `null` after dispatch is over (so read it synchronously).

```html
<button id="save"><img class="icon" src="/icons/save.svg" alt=""> Save</button>
<script>
  save.addEventListener('click', (event) => {
    console.log(event.target.className);   // "icon" if the icon was clicked
    console.log(event.currentTarget.id);   // always "save"
  });
</script>
```

In a regular `function` handler, `this` equals `currentTarget`; in an arrow function handler it does not, so prefer `event.currentTarget` explicitly. With delegation, use `target` (usually with `closest`) to find the item and `currentTarget` to refer to the container.

</details>

### 4. What do `preventDefault`, `stopPropagation` and `stopImmediatePropagation` do? `Junior`

<details>
<summary>Show answer</summary>

- **`event.preventDefault()`** cancels the browser's **default action**: following a link, submitting a form, checking a checkbox, scrolling on `wheel`/`touchmove`. The event still propagates. It only works if `event.cancelable` is `true` and the listener is not passive.
- **`event.stopPropagation()`** stops the event from moving on to **other elements** (further ancestors or descendants). Other listeners on the current element still run.
- **`event.stopImmediatePropagation()`** also prevents the **remaining listeners on the same element** from running.

```js
form.addEventListener('submit', async (event) => {
  event.preventDefault(); // handle the submission with fetch instead of a page load
  await fetch(form.action, { method: 'POST', body: new FormData(form) });
});
```

Use `stopPropagation` sparingly. It breaks delegated listeners higher up, including analytics and "click outside to close" logic that other parts of the app rely on. Often a better approach is to check `event.target` in the outer handler, or to check `event.defaultPrevented`.

</details>

### 5. What are passive listeners, and what do the `once` and `signal` options do? `Mid`

<details>
<summary>Show answer</summary>

`addEventListener(type, handler, options)` accepts an options object:

- **`passive: true`** promises that the handler will never call `preventDefault()`. For `touchstart`, `touchmove` and `wheel`, this lets the browser start scrolling immediately instead of waiting for your handler, which makes scrolling smooth. Major browsers already treat these listeners as passive by default when they are added to `window`, `document` or `body`.
- **`once: true`** removes the listener automatically after it runs once.
- **`signal`** takes an `AbortSignal`; aborting the controller removes the listener. One controller can remove many listeners at once, which is much easier than keeping references to every handler for `removeEventListener`.
- **`capture: true`** listens in the capturing phase.

```js
const controller = new AbortController();
const { signal } = controller;

window.addEventListener('scroll', onScroll, { passive: true, signal });
window.addEventListener('resize', onResize, { signal });
document.addEventListener('keydown', onKeydown, { signal });
dialog.addEventListener('close', () => console.log('closed'), { once: true });

// Later, for example when a component unmounts: removes all three listeners
controller.abort();
```

Remember that `removeEventListener` only works with the **same function reference** (and the same `capture` value) that was used to add it, so inline arrow functions cannot be removed that way.

</details>

### 6. What is layout thrashing, and how do you avoid it? `Senior`

<details>
<summary>Show answer</summary>

When you change styles or the DOM, the browser marks layout as dirty and recalculates it lazily. Reading a geometry property (`offsetHeight`, `getBoundingClientRect()`, `scrollTop`, `getComputedStyle`) forces it to **calculate layout synchronously** so that it can return a correct value. Alternating writes and reads in a loop forces a layout on every iteration: **layout thrashing** (also called forced synchronous layout).

```js
// Bad: read, write, read, write... forces a layout per item
for (const box of boxes) {
  box.style.width = `${box.parentElement.offsetWidth / 2}px`;
}

// Good: batch all reads, then all writes
const widths = boxes.map((box) => box.parentElement.offsetWidth);
boxes.forEach((box, i) => {
  box.style.width = `${widths[i] / 2}px`;
});
```

Other techniques:

- schedule visual writes in `requestAnimationFrame`, so they happen right before the next paint;
- animate `transform` and `opacity`, which can usually skip layout and paint, rather than `top`, `left`, `width` or `height`;
- use `ResizeObserver` and `IntersectionObserver` instead of polling sizes and scroll positions;
- use CSS `contain` or `content-visibility` to limit how much of the page a change affects.

The Performance panel in DevTools highlights forced reflows with warnings, which is how you find these in practice.

</details>

### 7. What is the difference between `innerHTML`, `textContent` and `innerText`? `Junior`

<details>
<summary>Show answer</summary>

- **`innerHTML`** reads or writes the element's content **as HTML**. Writing it parses the string and creates elements, so inserting untrusted data with it is a classic **XSS** hole. It also destroys and recreates existing child nodes (losing their listeners and state).
- **`textContent`** reads or writes **raw text**. Writing it never parses HTML, so it is safe for untrusted data and fast. Reading it returns the text of all descendants, including hidden elements and `<script>` content.
- **`innerText`** returns the **rendered** text, as the user sees it: it respects CSS (hidden elements are excluded, line breaks follow layout). Because of that, reading it triggers layout and is slower.

```js
const comment = '<img src=x onerror="alert(document.cookie)">';

output.innerHTML = comment;   // dangerous: the onerror handler runs
output.textContent = comment; // safe: displayed as literal text
```

Rule of thumb: use `textContent` to display data, build elements with `document.createElement` and `append`, and only use `innerHTML` with trusted or sanitized markup (see [Security](15-security.md)).

</details>

### 8. What is the difference between `defer` and `async` on a script tag? `Mid`

<details>
<summary>Show answer</summary>

A plain `<script src>` in the `<head>` **blocks HTML parsing** while it downloads and runs.

- **`defer`**: downloads in parallel with parsing, runs **after the document is parsed**, just before `DOMContentLoaded`, and deferred scripts run **in document order**. Best for scripts that work with the DOM or depend on each other.
- **`async`**: downloads in parallel and runs **as soon as it arrives**, pausing the parser at that moment, in **no guaranteed order**. Best for independent scripts like analytics.
- **`type="module"`** scripts are deferred by default; adding `async` makes them run as soon as they and their imports are ready.

```html
<script src="/js/analytics.js" async></script>
<script src="/js/vendor.js" defer></script>
<script src="/js/app.js" defer></script> <!-- runs after vendor.js -->
<script type="module" src="/js/main.js"></script>
```

Related events: **`DOMContentLoaded`** fires when the HTML is parsed and deferred scripts have run; **`load`** fires when all resources, including images and stylesheets, have finished loading.

</details>

---

[&larr; Previous: Immutability and Copying](12-immutability.md) | [Next: Performance &rarr;](14-performance.md)
