# 12. Immutability and Copying

Shallow vs deep copies, `structuredClone`, `Object.freeze`, the ES2023 change-array-by-copy methods, and why immutable updates matter for UI state.

[Back to contents](../README.md#contents)

---

### 1. What is the difference between a shallow copy and a deep copy? `Junior`

<details>
<summary>Show answer</summary>

- A **shallow copy** creates a new top-level object, but nested objects are **shared** with the original. Spread (`{ ...obj }`, `[...arr]`), `Object.assign`, `Array.from` and `arr.slice()` are shallow.
- A **deep copy** recursively copies nested objects too, so the copy and the original share nothing mutable. Use `structuredClone` (see the next question).

```js run
const original = { name: 'Ali', address: { city: 'Lahore' }, tags: ['admin'] };

const shallow = { ...original };
shallow.name = 'Sara';             // top level: independent
shallow.address.city = 'Karachi';  // nested: shared with the original!

console.log(original.name);         // → Ali
console.log(original.address.city); // → Karachi

const deep = structuredClone(original);
deep.tags.push('editor');
console.log(original.tags.length, deep.tags.length); // → 1 2
```

`JSON.parse(JSON.stringify(obj))` is an old deep-copy trick, but it drops `undefined` and functions, turns `Date` objects into strings, fails on `BigInt` and circular references, and loses `Map`/`Set` contents. Prefer `structuredClone`.

</details>

### 2. What can `structuredClone` copy, and what can it not? `Mid`

<details>
<summary>Show answer</summary>

`structuredClone` uses the **structured clone algorithm** (the same one used by `postMessage` and IndexedDB). It is available in browsers and Node 17+.

It **supports**: primitives (except symbols), plain objects, arrays, `Date`, `RegExp`, `Map`, `Set`, `ArrayBuffer` and typed arrays, `Blob`/`File`, errors, and **circular references**.

It **does not support**: functions, DOM nodes, symbols, and some host objects (these throw a `DataCloneError`). Class instances are copied as **plain objects** (the prototype, getters/setters and private fields are lost), and property descriptors are not preserved.

```js run
const source = {
  createdAt: new Date('2026-01-01T00:00:00Z'),
  roles: new Set(['admin']),
  scores: new Map([['math', 90]]),
};
source.self = source; // circular

const copy = structuredClone(source);
console.log(copy.createdAt instanceof Date, copy.createdAt.getUTCFullYear()); // → true 2026
console.log(copy.roles.has('admin'), copy.scores.get('math'));               // → true 90
console.log(copy.self === copy);                                              // → true

class Point {
  constructor(x) {
    this.x = x;
  }
}
console.log(structuredClone(new Point(1)) instanceof Point); // → false

try {
  structuredClone({ fn() {} });
} catch (error) {
  console.log(error.name); // → DataCloneError
}
```

</details>

### 3. What does `Object.freeze` do, and what are its limits? `Mid`

<details>
<summary>Show answer</summary>

`Object.freeze(obj)` makes an object's **own properties** non-writable and non-configurable, and prevents adding new ones. Modifications are silently ignored in sloppy mode and throw a `TypeError` in strict mode.

Its limits:

- It is **shallow**: nested objects are still mutable unless you freeze them too ("deep freeze").
- It does not affect variables: a `let` holding a frozen object can be reassigned.
- `Map`, `Set` and `Date` keep their internal state outside properties, so `Object.freeze(new Map())` does not stop `.set()`.

```js run
'use strict';

const config = Object.freeze({ api: 'https://example.com', limits: { retries: 3 } });

try {
  config.api = 'changed';
} catch (error) {
  console.log(error.name); // → TypeError
}

config.limits.retries = 10;        // nested object is not frozen
console.log(config.limits.retries); // → 10
console.log(Object.isFrozen(config), Object.isFrozen(config.limits)); // → true false

function deepFreeze(value) {
  if (value && typeof value === 'object' && !Object.isFrozen(value)) {
    Object.freeze(value);
    Object.values(value).forEach(deepFreeze);
  }
  return value;
}
const settings = deepFreeze({ nested: { level: 1 } });
console.log(Object.isFrozen(settings.nested)); // → true
```

Related: `Object.seal` prevents adding or removing properties but allows changing existing ones; `Object.preventExtensions` only prevents adding. In TypeScript, `readonly` and `as const` give compile-time immutability without runtime cost.

</details>

### 4. Which array methods return a new array instead of mutating the original? `Junior`

<details>
<summary>Show answer</summary>

Mutating methods: `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`, `copyWithin`.

Non-mutating methods: `map`, `filter`, `slice`, `concat`, `flat`, `flatMap`, plus the **ES2023 "change array by copy"** methods, which are copying versions of the classic mutators:

| Mutates | Returns a copy |
| --- | --- |
| `sort()` | `toSorted()` |
| `reverse()` | `toReversed()` |
| `splice()` | `toSpliced()` |
| `arr[i] = x` | `with(i, x)` |

```js run
const scores = [30, 10, 20];

const sorted = scores.toSorted((a, b) => a - b);
console.log(sorted, scores); // → [ 10, 20, 30 ] [ 30, 10, 20 ]

console.log(scores.toReversed()); // → [ 20, 10, 30 ]
console.log(scores.with(1, 99));  // → [ 30, 99, 20 ]
console.log(scores.toSpliced(0, 1, 'a', 'b')); // → [ 'a', 'b', 10, 20 ]
console.log(scores.with(-1, 0));  // → [ 30, 10, 0 ]

// Classic gotcha: sort() without a comparator compares strings
console.log([10, 9, 1].toSorted()); // → [ 1, 10, 9 ]
```

Before ES2023, the common pattern was `[...scores].sort(...)`. Note that `sort()` mutates **and** returns the same array, which hides the mutation from casual readers.

</details>

### 5. Why does immutability matter for UI state and change detection? `Mid`

<details>
<summary>Show answer</summary>

UI libraries such as React, and memoization helpers in general, decide whether something changed by comparing **references** (`Object.is(prev, next)`), because deep comparison of large state trees on every update would be too slow.

If you **mutate** an object, its reference stays the same, so the change is invisible: components do not re-render, memoized selectors return stale results, and undo history is corrupted because the "previous" state was changed in place.

If you create **a new object for every change** (and reuse unchanged parts), a cheap reference check tells you exactly what changed:

```js run
const state = {
  user: { name: 'Ali' },
  todos: [{ id: 1, done: false }, { id: 2, done: false }],
};

// Mutation: same reference, change detection says "nothing changed"
const mutated = state;
mutated.todos[0].done = true;
console.log(Object.is(mutated, state)); // → true

// Immutable update: new objects along the changed path only
const next = {
  ...state,
  todos: state.todos.map((t) => (t.id === 2 ? { ...t, done: true } : t)),
};
console.log(Object.is(next, state));             // → false
console.log(Object.is(next.user, state.user));   // → true
console.log(Object.is(next.todos[0], state.todos[0])); // → true
console.log(next.todos[1].done, state.todos[1].done);  // → true false
```

This "structural sharing" keeps updates cheap. For deeply nested updates, libraries like Immer let you write mutating-looking code that produces immutable results.

</details>

---

[&larr; Previous: Map, Set, WeakMap and WeakRef](11-map-set-weakmap.md) | [Next: DOM and Events &rarr;](13-dom-and-events.md)
