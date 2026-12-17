# JavaScript Interview Guide

[![CI](https://github.com/asimcreative/javascript-interview-guide/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/javascript-interview-guide/actions/workflows/ci.yml)

Over 100 JavaScript interview questions with **clear, accurate answers and runnable examples**, from junior to senior level. Every answer is hidden in a collapsible block so you can test yourself first, and every example marked as runnable is **executed by the test suite**, so the output shown in the comments is the output you will actually get.

Answers target **modern JavaScript (ES2022 to ES2025)** in current browsers and **Node.js 22+**: `let`/`const`, classes with private fields, `async`/`await`, ES modules, iterator helpers, the new `Set` methods and `Object.groupBy`.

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
| 16 | [Modern JavaScript Features](chapters/16-modern-features.md) | 7 | ES2022, ES2023, ES2024 and ES2025 features, tagged templates, symbols, `Proxy` and `Reflect` |

Each question is tagged with a level: `Junior`, `Mid` or `Senior`.

## How to use this guide

- **Preparing for an interview:** read the question, answer out loud or on paper, then open the answer. For the event loop and coercion questions, predict the output before you look. Mark the ones you missed and come back to them.
- **Interviewing candidates:** pick a few questions per level and use the answers as a reference. The best follow-ups are "why?" and "what would break if...?"
- **Learning:** copy any runnable example into a file and run it with `node example.cjs`, then change it and see what happens. The examples are small and self-contained on purpose.

The answers are deliberately concise. [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript) and the [ECMAScript specification](https://tc39.es/ecma262/) are the source of truth.

## Runnable examples and checks

```bash
npm test
```

`scripts/check.mjs` (Node 22+, no dependencies) does four things:

1. Verifies that every relative Markdown link resolves, including `#anchors` to headings.
2. Verifies that every `<details>` has a matching `</details>` and a `<summary>`, and that each question has exactly one answer.
3. Verifies that question numbering has no gaps and that no question title appears twice.
4. Extracts every code block marked `js run`, executes it with Node, and compares the real output with the expected output written in the block's comments.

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
- **Adding a question:** add it to the right chapter, continue the numbering, tag the level, and follow the existing format:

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
- Update the question count in the table above and run `npm test` before opening a pull request.

## License

The guide's text is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): you may share and adapt it, including commercially, as long as you give appropriate credit. The code examples and the scripts in this repository are licensed under the [MIT License](LICENSE-CODE), so you can use the snippets freely in your own projects.

Copyright © 2026 Muhammad Asim Saleem.

Written by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a senior full-stack developer. More open-source work on [GitHub](https://github.com/asimcreative).
