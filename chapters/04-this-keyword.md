# 4. The `this` Keyword

How `this` is decided at call time, why arrow functions behave differently, `call`/`apply`/`bind`, lost `this` in callbacks, and `this` in classes and modules.

[Back to contents](../README.md#contents)

---

### 1. How is the value of `this` determined? `Junior`

<details>
<summary>Show answer</summary>

For regular functions, `this` is decided by **how the function is called**, not where it is defined. Check these rules in order:

1. **`new`**: `new Fn()` sets `this` to the newly created object.
2. **Explicit binding**: `fn.call(obj)`, `fn.apply(obj)` or a function created with `fn.bind(obj)` use `obj`.
3. **Implicit binding**: `obj.method()` sets `this` to `obj`, the object before the dot.
4. **Default binding**: a plain call `fn()` gives `undefined` in strict mode, or the global object in sloppy mode.

**Arrow functions** ignore all of these rules: they take `this` from the enclosing scope (lexical `this`).

```js run
'use strict';

function whoAmI() {
  return this?.name ?? String(this);
}

const ali = { name: 'Ali', whoAmI };
const sara = { name: 'Sara' };

console.log(ali.whoAmI());            // → Ali
console.log(whoAmI.call(sara));       // → Sara
console.log(whoAmI());                // → undefined
console.log(new (function () { this.name = 'new object'; })().name); // → new object
```

</details>

### 2. How do arrow functions handle `this`? `Junior`

<details>
<summary>Show answer</summary>

Arrow functions do not have their own `this`. They use the `this` of the scope they were **defined** in, and `call`, `apply` and `bind` cannot change it.

That makes them ideal for callbacks inside methods, and a poor choice for methods themselves:

```js run
const timer = {
  seconds: 0,
  start() {
    // the arrow function uses start()'s `this`, which is `timer`
    [1, 2, 3].forEach(() => this.seconds++);
    return this.seconds;
  },
  broken: () => typeof this, // `this` of the surrounding module/script scope
};

console.log(timer.start()); // → 3
console.log(timer.broken()); // → object
```

In a CommonJS module, top-level `this` is `module.exports` (an empty object), which is why `broken` prints `object` here; in an ES module it would be `undefined`. Either way it is **not** `timer`.

Arrow functions also have no `arguments` object and cannot be called with `new`.

</details>

### 3. What is the difference between `call`, `apply` and `bind`? `Junior`

<details>
<summary>Show answer</summary>

All three set `this` explicitly:

- **`call(thisArg, a, b)`** calls the function immediately with arguments listed one by one.
- **`apply(thisArg, [a, b])`** calls it immediately with arguments as an array.
- **`bind(thisArg, a)`** does not call it; it returns a **new function** with `this` (and optionally the first arguments) permanently fixed.

```js run
function introduce(greeting, punctuation) {
  return `${greeting}, I am ${this.name}${punctuation}`;
}
const person = { name: 'Ayesha' };

console.log(introduce.call(person, 'Hi', '!'));    // → Hi, I am Ayesha!
console.log(introduce.apply(person, ['Hey', '.'])); // → Hey, I am Ayesha.

const bound = introduce.bind(person, 'Hello');
console.log(bound('?'));                           // → Hello, I am Ayesha?
console.log(bound.call({ name: 'Other' }, '!'));   // → Hello, I am Ayesha!
```

A bound function cannot be re-bound: the last line still uses `person`. (The exception is `new bound()`, which ignores the bound `this`.)

With spread syntax, `apply` is rarely needed: `Math.max(...numbers)` replaces `Math.max.apply(null, numbers)`.

</details>

### 4. Why is `this` lost when you pass a method as a callback? `Mid`

<details>
<summary>Show answer</summary>

`obj.method` is just a reference to a function. When it is passed somewhere else and later called as a plain function (`callback()`), the implicit binding is gone, so the default binding applies: `undefined` in strict code (classes are always strict), or the global object in sloppy code.

```js run
class Counter {
  count = 0;
  increment() {
    this.count++;
    return this.count;
  }
}

const counter = new Counter();
const callback = counter.increment;

try {
  callback();
} catch (error) {
  console.log(error.name); // → TypeError
}

// Fix 1: bind
const bound = counter.increment.bind(counter);
console.log(bound()); // → 1

// Fix 2: wrap in an arrow function
const wrapped = () => counter.increment();
console.log(wrapped()); // → 2
```

The same thing happens with `setTimeout(obj.method, 100)`, `element.addEventListener('click', obj.method)` and `array.map(obj.method)`. A third fix is to define the method as a class field arrow function (see the next question).

</details>

### 5. How does `this` work in classes, and when should you use arrow function class fields? `Mid`

<details>
<summary>Show answer</summary>

Class bodies are strict mode. Methods are defined on the prototype and get `this` from the call site like any regular function, so they lose `this` when detached.

A **class field initialized with an arrow function** is created per instance in the constructor, and the arrow captures the instance as `this`, so it can be passed around safely:

```js run
class Button {
  label = 'Save';

  // on the prototype, shared, `this` depends on the call
  describe() {
    return `Button: ${this.label}`;
  }

  // per instance, `this` is always this instance
  handleClick = () => `Clicked ${this.label}`;
}

const button = new Button();
const { handleClick } = button;
console.log(handleClick()); // → Clicked Save
console.log(Object.hasOwn(button, 'handleClick')); // → true
console.log(Object.hasOwn(button, 'describe'));    // → false
```

Trade-offs of arrow fields: each instance gets its own function (more memory with many instances), they are not on the prototype (so subclasses cannot call them with `super.handleClick()`), and they are harder to mock on the prototype in tests. Use them for callbacks you pass around; use normal methods otherwise.

</details>

### 6. What is `this` at the top level of a script, a CommonJS module and an ES module? `Mid`

<details>
<summary>Show answer</summary>

| Context | Top-level `this` |
| --- | --- |
| Classic browser `<script>` | `window` (the global object) |
| ES module (browser or Node) | `undefined` |
| CommonJS module in Node | `module.exports` |

In CommonJS:

```js run
console.log(this === module.exports); // → true
console.log(this === globalThis);     // → false
```

In an ES module:

```js run module
console.log(this);                       // → undefined
console.log(typeof globalThis.setTimeout); // → function
```

Do not rely on top-level `this` to reach the global object. Use **`globalThis`**, which works in browsers, workers and Node.

</details>

---

[&larr; Previous: Closures](03-closures.md) | [Next: Prototypes and Classes &rarr;](05-prototypes-and-classes.md)
