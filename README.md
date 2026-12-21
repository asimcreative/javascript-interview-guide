# JavaScript Interview Guide: 108 questions with answers and runnable examples

JavaScript Interview Guide is a free, open-source set of **108 JavaScript interview questions** for junior to senior developers, with **clear, accurate answers and runnable examples**. Every answer is hidden in a collapsible block so you can test yourself first, and every example marked as runnable is **executed by the test suite**, so the output shown in the comments is the output you will actually get. Written by [Muhammad Asim Saleem](https://www.asimsaleem.dev).

**Start reading:** [Chapter 1: Types and Coercion](chapters/01-types-and-coercion.md) · **Run the checks:** `git clone https://github.com/asimcreative/javascript-interview-guide.git && cd javascript-interview-guide && npm test`

[![CI](https://github.com/asimcreative/javascript-interview-guide/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/javascript-interview-guide/actions/workflows/ci.yml)

Answers target **modern JavaScript (ES2022 to ES2025)** in current browsers and **Node.js 22+**: `let`/`const`, classes with private fields, `async`/`await`, ES modules, iterator helpers, the new `Set` methods and `Object.groupBy`.

## Features

- **108 questions in 16 chapters**, from types and coercion to the event loop, promises, modules, performance and security.
- **Tagged by level**: every question is marked `Junior`, `Mid` or `Senior`.
- **Answers hidden until you open them**, so you can practise first.
- **Runnable, tested examples**: blocks marked `js run` are executed with Node by `npm test` and their output is compared with the comments.
- **Modern JavaScript only**: ES2022 to ES2025 and Node.js 22+.

## Contents

| # | Chapter | Questions | Covers |
| --- | --- | --- | --- |
| 1 | [Types and Coercion](chapters/01-types-and-coercion.md) | 8 | Primitives, `typeof null`, `==` vs `===`, implicit coercion, truthy and falsy, `NaN`, floating point and `BigInt`, `??` and `?.` |
| 2 | [Scope, Hoisting and the TDZ](chapters/02-scope-hoisting-tdz.md) | 7 | `var`/`let`/`const`, hoisting, the temporal dead zone, lexical scope, loops with closures, declarations vs expressions, accidental globals |
| 3 | [Closures](chapters/03-closures.md) | 6 | What a closure is, private state, stale closures, memory leaks, currying, `once` and `memoize` |
| 4 | [The `this` Keyword](chapters/04-this-keyword.md) | 6 | Binding rules, arrow functions, `call`/`apply`/`bind`, lost `this` in callbacks, classes, modules vs scripts |
| 5 | [Prototypes and Classes](chapters/05-prototypes-and-classes.md) | 8 | The prototype chain, `prototype` vs `__proto__`, `new`, classes vs constructor functions, private fields, static blocks, `instanceof`, composition |
| 6 | [The Event Loop](chapters/06-event-loop.md) | 7 | Call stack and queues, microtasks vs macrotasks, `async`/`await` ordering, `queueMicrotask`, `process.nextTick` and `setImmediate`, long tasks, microtask starvation |
| 7 | [Promises and Async/Await](chapters/07-promises-async-await.md) | 8 | Promise states, `all`/`allSettled`/`race`/`any`, parallel vs sequential, timeouts and `AbortController`, unhandled rejections, promisifying, common mistakes |
| 8 | [Error Handling](chapters/08-error-handling.md) | 6 | `try`/`catch`/`finally`, built-in error types, custom errors, `error.cause`, async errors, throwing non-errors |
| 9 | [Modules](chapters/09-modules.md) | 6 | ESM vs CommonJS, named vs default exports, live bindings, dynamic `import()`, tree shaking, how Node picks a module system |
| 10 | [Iterators and Generators](chapters/10-iterators-generators.md) | 6 | Iteration protocols, generators, `next`/`return`/`throw`, async iteration, lazy sequences, iterator helpers |
| 11 | [Map, Set, WeakMap and WeakRef](chapters/11-map-set-weakmap.md) | 6 | `Map` vs objects, set methods, `WeakMap`, `WeakRef` and `FinalizationRegistry`, key equality, `Object.groupBy` |
| 12 | [Immutability and Copying](chapters/12-immutability.md) | 5 | Shallow vs deep copies, `structuredClone`, `Object.freeze`, `toSorted`/`with`, immutable updates for UI state |
| 13 | [DOM and Events](chapters/13-dom-and-events.md) | 8 | Capturing and bubbling, event delegation, `target` vs `currentTarget`, stopping events, listener options, layout thrashing, `innerHTML` vs `textContent`, `defer` vs `async` |
| 14 | [Performance](chapters/14-performance.md) | 7 | Debounce vs throttle with implementations, memoization and LRU caches, measuring and Core Web Vitals, code splitting, Web Workers |
| 15 | [Security](chapters/15-security.md) | 7 | XSS types and prevention, Content Security Policy, Trusted Types, prototype pollution, token storage and CSRF, what CORS does not do |
| 16 | [Modern JavaScript Features](chapters/16-modern-features.md) | 7 | ES2022, ES2023, ES2024 and ES2025 features, ES2026 at a glance, tagged templates, symbols, `Proxy` and `Reflect` |

Each question is tagged with a level: `Junior`, `Mid` or `Senior`.

## How to use this guide

- **Preparing for an interview:** read the question, answer out loud or on paper, then open the answer. For the event loop and coercion questions, predict the output before you look. Mark the ones you missed and come back to them.
- **Interviewing candidates:** pick a few questions per level and use the answers as a reference. The best follow-ups are "why?" and "what would break if...?"
- **Learning:** copy any runnable example into a file and run it with `node example.cjs`, then change it and see what happens. The examples are small and self-contained on purpose.

The answers are deliberately concise. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript) and the [ECMAScript specification](https://tc39.es/ecma262/) are the source of truth.

## FAQ

### What is a closure in JavaScript?

A closure is a function together with the variables of the scope it was created in. Because JavaScript uses lexical scope, an inner function keeps access to the outer function's variables even after the outer function has returned. See [Closures](chapters/03-closures.md).

### What is the difference between `==` and `===`?

`===` (strict equality) compares without type conversion, so different types are never equal. `==` (loose equality) first coerces the operands to a common type, which produces surprising results such as `0 == ''` being `true`. See [Types and Coercion](chapters/01-types-and-coercion.md).

### What is the difference between microtasks and macrotasks?

When the call stack is empty, the event loop runs all queued microtasks (such as promise callbacks) before it takes the next macrotask (such as a `setTimeout` callback). The [Event Loop](chapters/06-event-loop.md) chapter shows the exact order with examples that are executed by the test suite.

### Which JavaScript versions do the answers cover?

Modern JavaScript from ES2022 to ES2025 in current browsers and Node.js 22 or newer, with a [short overview of ES2026](chapters/16-modern-features.md#es2026-at-a-glance). Runnable examples are checked with Node.js 22+.

### Is the guide free to use?

Yes. The text is licensed under CC BY 4.0, so you can share and adapt it with credit, and the code examples and scripts are MIT licensed, so you can use the snippets in your own projects.

## Runnable examples and checks

```bash
npm test
```

`scripts/check.mjs` (Node 22+, no dependencies) does five things:

1. Verifies that every relative Markdown link resolves, including `#anchors` to headings.
2. Verifies that every `<details>` has a matching `</details>` and a `<summary>`, and that each question has exactly one answer.
3. Verifies that question numbering has no gaps, that no question title appears twice and that every question has a `Junior`, `Mid` or `Senior` tag.
4. Verifies that the question counts in this README (the Contents table and the totals) match the chapters.
5. Extracts every code block marked `js run`, executes it with Node, and compares the real output with the expected output written in the block's comments.

The expected output is written in one of two ways:

````markdown
```js run
console.log(typeof null); // → object
```

```js run
setTimeout(() => console.log('timeout'));
Promise.resolve().then(() => console.log('microtask'));
// Output:
// microtask
// timeout
```
````

Use `// →` when each line prints in source order, and an `// Output:` block when the order of execution is the point of the example. Blocks marked `js run` run as CommonJS scripts; blocks marked `js run module` run as ES modules. Plain `js` blocks (for example, browser-only DOM code) are not executed.

## Contributing

Corrections and new questions are welcome.

- **Found a mistake or an outdated answer?** Open an issue or a pull request with a link to MDN, the specification or another reliable source.
- **Adding a question:** add it to the right chapter, continue the numbering, tag the level, update the counts in this README, and follow the existing format:

  ````markdown
  ### 9. Your question here? `Mid`

  <details>
  <summary>Show answer</summary>

  A concise answer, then a small example if it helps.

  ```js run
  console.log([1, 2, 3].at(-1)); // → 3
  ```

  </details>
  ````

- Make examples runnable whenever they do not need a browser, keep them self-contained (no imports from other files, no network), and make the output deterministic (no timing-dependent results or random values).
- Update the question count in the table above and the total in the title and intro, then run `npm test` before opening a pull request.

## License

The guide's text is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): you may share and adapt it, including commercially, as long as you give appropriate credit. The code examples and the scripts in this repository are licensed under the [MIT License](LICENSE-CODE), so you can use the snippets freely in your own projects.

Copyright © 2026 Muhammad Asim Saleem.

Written by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a senior full-stack developer. More open-source work on [GitHub](https://github.com/asimcreative).
