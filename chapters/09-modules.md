# 9. Modules

ES modules vs CommonJS, named and default exports, live bindings, dynamic `import()`, tree shaking, and how Node decides which module system a file uses.

[Back to contents](../README.md#contents)

---

### 1. What is the difference between ES modules and CommonJS? `Mid`

<details>
<summary>Show answer</summary>

| | ES modules (ESM) | CommonJS (CJS) |
| --- | --- | --- |
| Syntax | `import` / `export` | `require()` / `module.exports` |
| Standard | Part of the language, works in browsers and Node | Node's original module system |
| Loading | Static structure, resolved and linked **before** code runs; loading can be asynchronous | `require` is a synchronous function call at runtime |
| Exports | **Live bindings** to the exporter's variables | A copy of whatever `module.exports` holds when you read it |
| Top-level `await` | Supported | Not supported |
| Strict mode | Always | Only with `'use strict'` |
| Top-level `this` | `undefined` | `module.exports` |
| `__dirname`, `__filename`, `require` | Not available; use `import.meta.dirname`, `import.meta.filename`, `import.meta.url` (Node 20.11+) | Available |

Because ESM imports are static, tools can analyse the dependency graph without running the code, which enables tree shaking and better tooling. Prefer ESM for new code; you will still meet CJS in older Node packages and tooling.

```js run module
console.log(typeof require);           // → undefined
console.log(typeof import.meta.url);   // → string
console.log(this);                     // → undefined
```

</details>

### 2. What is the difference between named and default exports? `Junior`

<details>
<summary>Show answer</summary>

```js
// math.js
export const PI = 3.14159;            // named export
export function area(r) {             // named export
  return PI * r * r;
}
export default function circle(r) {   // default export (at most one per module)
  return { r, area: area(r) };
}

// app.js
import circle, { PI, area as circleArea } from './math.js';
import * as math from './math.js';    // namespace object: math.PI, math.default
```

- **Named exports**: imported with the exact name (or renamed with `as`). Typos are caught at link time, editors can auto-import them, and refactoring tools can rename them across files.
- **Default export**: imported under **any name** you choose, which is convenient but leads to the same thing being called differently across a codebase.

Many teams prefer named exports for those reasons, and use default exports only where a framework expects them (for example, route or page components in some frameworks, or lazily loaded components).

</details>

### 3. What are live bindings in ES modules? `Senior`

<details>
<summary>Show answer</summary>

An ES module import is not a copy of a value; it is a **read-only view of the exporting module's variable**. When the exporter changes the variable, importers see the new value. Importers cannot assign to it.

```js
// counter.js
export let count = 0;
export function increment() {
  count++;
}

// main.js
import { count, increment } from './counter.js';
console.log(count); // 0
increment();
console.log(count); // 1 (the binding is live)
count = 10;         // TypeError: Assignment to constant variable.
```

With CommonJS, destructuring `const { count } = require('./counter')` copies the current value, so later changes are not visible.

Live bindings are also what make **circular imports** work in ESM: a module can import a binding that is not initialized yet, as long as it is not accessed before initialization (accessing it too early throws a `ReferenceError`, the TDZ again). Circular dependencies are still a design smell; break them by moving shared code into a third module.

</details>

### 4. What is dynamic `import()` and when would you use it? `Mid`

<details>
<summary>Show answer</summary>

`import(specifier)` is a function-like expression that loads a module **at runtime** and returns a promise for its namespace object. It works in both ES modules and CommonJS.

Use it to:

- **Code-split**: load heavy features (a chart library, an editor, an admin panel) only when needed, so the initial bundle is smaller;
- load a module **conditionally** (by feature flag, locale or platform);
- import an ES module from CommonJS code.

```js run
async function formatReport(data, { pretty }) {
  if (!pretty) return JSON.stringify(data);
  const { inspect } = await import('node:util'); // loaded only on this path
  return inspect(data, { compact: true });
}

formatReport({ total: 3 }, { pretty: false }).then(console.log); // → {"total":3}
```

In the browser:

```js
button.addEventListener('click', async () => {
  const { openEditor } = await import('./editor.js');
  openEditor();
});
```

Bundlers turn each dynamic import into a separate chunk. Keep the specifier a static string (or a predictable template) so the bundler can find it.

</details>

### 5. What is tree shaking, and what prevents it from working? `Mid`

<details>
<summary>Show answer</summary>

Tree shaking is **dead-code elimination based on static imports and exports**: the bundler includes only the exports that are actually imported somewhere. It relies on the static structure of ES modules.

Things that defeat it:

- **CommonJS** modules (`require` and `module.exports` are dynamic, so bundlers generally include the whole module);
- **side effects at the top level** of a module (patching globals, registering things, importing CSS): the bundler must keep code it cannot prove is unused. Mark side-effect-free packages with `"sideEffects": false` (or a list of files that do have side effects) in `package.json`;
- importing a whole namespace and using it dynamically (`utils[name]()`);
- **barrel files** (`index.js` re-exporting everything) combined with side effects, which can pull in far more than you use;
- libraries shipped as a single pre-bundled object.

```js
// Tree-shakable: only debounce ends up in the bundle
import { debounce } from 'lodash-es';

// Not tree-shakable: the whole CommonJS build is included
import _ from 'lodash';
```

Check the result with a bundle analyser rather than assuming.

</details>

### 6. How does Node.js decide whether a file is an ES module or CommonJS? `Mid`

<details>
<summary>Show answer</summary>

1. **`.mjs`** files are always ES modules; **`.cjs`** files are always CommonJS.
2. **`.js`** files follow the nearest `package.json`'s **`"type"`** field: `"module"` means ESM, `"commonjs"` (or no field) means CJS.
3. Recent Node versions can also detect ESM syntax in an ambiguous `.js` file with no `"type"` field, but relying on this is slower and less clear than declaring `"type"`.

Interoperability:

- ESM can `import` CommonJS modules; `module.exports` becomes the default export (named exports are detected when possible).
- CommonJS can always load ESM with `await import()`. Since Node 22.12, `require()` of a synchronous ES module (one without top-level `await`) also works by default.
- Packages control what consumers get with the `"exports"` field in `package.json`, including separate entry points for `import` and `require`.

JSON modules use import attributes (ES2025): `import config from './config.json' with { type: 'json' };`.

```js run
// In a CommonJS file:
console.log(typeof require, typeof module.exports); // → function object
import('node:path').then((path) => console.log(path.extname('index.mjs'))); // → .mjs
```

</details>

---

[&larr; Previous: Error Handling](08-error-handling.md) | [Next: Iterators and Generators &rarr;](10-iterators-generators.md)
