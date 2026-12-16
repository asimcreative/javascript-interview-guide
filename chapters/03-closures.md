# 3. Closures

What closures are, how they give you private state, where stale closures and memory leaks come from, and how to use them for currying, `once` and memoization.

[Back to contents](../README.md#contents)

---

### 1. What is a closure? `Junior`

<details>
<summary>Show answer</summary>

A closure is a **function together with the variables of the scope it was created in**. Because JavaScript uses lexical scope, an inner function keeps access to the outer function's variables even after the outer function has returned.

```js run
function makeGreeter(greeting) {
  return function (name) {
    return `${greeting}, ${name}!`;
  };
}

const hello = makeGreeter('Hello');
const salaam = makeGreeter('Salaam');
console.log(hello('Ali'));  // → Hello, Ali!
console.log(salaam('Sara')); // → Salaam, Sara!
```

Each call to `makeGreeter` creates a new scope, so `hello` and `salaam` each remember their own `greeting`.

The closure captures the **variable**, not a snapshot of its value: if the variable changes later, the function sees the new value.

Closures are everywhere: event handlers, callbacks, timers, React hooks, module patterns, partially applied functions.

</details>

### 2. How can you use closures to create private state? `Mid`

<details>
<summary>Show answer</summary>

Variables declared inside a function cannot be reached from outside. If you return functions that use those variables, the functions become the only way to read or change them.

```js run
function createCounter(start = 0) {
  let count = start; // private
  return {
    increment: () => ++count,
    decrement: () => --count,
    get value() {
      return count;
    },
  };
}

const counter = createCounter(10);
counter.increment();
counter.increment();
console.log(counter.value); // → 12
console.log(counter.count); // → undefined
```

Modern classes offer the same guarantee with **private fields** (`#count`), which are usually the clearer choice when you need many instances with shared methods (methods live on the prototype instead of being recreated per instance). Closures remain a good fit for small factories, hooks and module-level state.

</details>

### 3. What is a stale closure? `Mid`

<details>
<summary>Show answer</summary>

A stale closure is a function that keeps reading a variable from an **old scope** whose value is no longer the current one. The function is not wrong; it is looking at a different binding than you expect.

The classic case: a long-lived callback (an interval, an event listener, a memoized function) is created once and captures a value that later "changes" by being recreated in a new scope rather than mutated.

```js run
function createLogger(value) {
  // `value` is fixed for this scope
  return () => console.log('value is', value);
}

let state = 1;
const log = createLogger(state);
state = 2; // a new value, but the closure captured the parameter, not `state`
log(); // → value is 1
```

This is exactly what happens in React when an effect or `useCallback` captures the props and state of an older render and its dependency list is wrong. Fixes depend on the context: read the current value at call time (pass it as an argument or read it from a mutable container such as a ref), recreate the function when its inputs change, or use a functional update (`setCount(c => c + 1)`).

</details>

### 4. Can closures cause memory leaks? `Senior`

<details>
<summary>Show answer</summary>

A closure keeps its captured variables alive for as long as the closure itself is reachable. That is not a leak by itself, but it becomes one when a **long-lived** closure holds on to **large or no-longer-needed** data:

- event listeners that are never removed and reference big objects or detached DOM nodes;
- intervals that are never cleared;
- caches stored in a closure that grow without a limit.

```js
function attach(element) {
  const hugeData = new Array(1_000_000).fill('*');
  element.addEventListener('click', () => {
    console.log(hugeData.length); // keeps hugeData alive while the listener exists
  });
}
```

Engines generally keep only the variables that inner functions actually reference, but closures created in the same scope may **share** one context object. So a variable used by one closure can be retained by a sibling closure that outlives it.

How to avoid problems: remove listeners (or pass an `AbortSignal` to `addEventListener`), clear timers, copy only the fields you need into the closure, bound your caches, and use `WeakMap` when you associate data with objects. Find real leaks with heap snapshots in DevTools, comparing snapshots before and after repeating an action.

</details>

### 5. What are currying and partial application? `Mid`

<details>
<summary>Show answer</summary>

- **Partial application** fixes some arguments of a function and returns a function that takes the rest.
- **Currying** transforms a function of N arguments into a chain of N functions that each take one argument: `f(a, b, c)` becomes `f(a)(b)(c)`.

Both rely on closures to remember the arguments supplied so far.

```js run
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) return fn.apply(this, args);
    return (...more) => curried.apply(this, [...args, ...more]);
  };
}

const volume = (l, w, h) => l * w * h;
const curriedVolume = curry(volume);

console.log(curriedVolume(2)(3)(4)); // → 24
console.log(curriedVolume(2, 3)(4)); // → 24

// Partial application with bind:
const double = Math.imul.bind(null, 2);
console.log(double(21)); // → 42
```

`fn.length` counts only parameters before the first one with a default value or a rest parameter, so this simple `curry` does not work with those. In everyday code, partial application (often just an arrow function such as `x => formatPrice('PKR', x)`) is far more common than full currying.

</details>

### 6. How do you implement `once` and `memoize` with closures? `Mid`

<details>
<summary>Show answer</summary>

Both store state in a closure: `once` remembers whether the function already ran, and `memoize` remembers previous results.

```js run
function once(fn) {
  let called = false;
  let result;
  return function (...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args);
    }
    return result;
  };
}

const init = once(() => {
  console.log('initializing');
  return 42;
});
console.log(init()); // initializing, then 42
console.log(init()); // 42 only

function memoize(fn, keyFn = (...args) => JSON.stringify(args)) {
  const cache = new Map();
  return function (...args) {
    const key = keyFn(...args);
    if (!cache.has(key)) cache.set(key, fn.apply(this, args));
    return cache.get(key);
  };
}

let calls = 0;
const slowSquare = (n) => {
  calls++;
  return n * n;
};
const fastSquare = memoize(slowSquare);
fastSquare(9);
fastSquare(9);
console.log(fastSquare(9), 'computed', calls, 'time(s)');
// Output:
// initializing
// 42
// 42
// 81 computed 1 time(s)
```

Points worth mentioning in an interview: `once` sets `called` **before** calling `fn`, so a recursive or re-entrant call does not run it twice; `memoize` with an unbounded `Map` can grow forever (use an LRU limit or a `WeakMap` keyed by objects); and `JSON.stringify` keys do not work for functions, symbols or circular objects.

</details>

---

[&larr; Previous: Scope, Hoisting and the TDZ](02-scope-hoisting-tdz.md) | [Next: The `this` Keyword &rarr;](04-this-keyword.md)
