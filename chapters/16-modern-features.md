# 16. Modern JavaScript Features

What each recent edition of ECMAScript added (ES2022 to ES2025, with an overview of ES2026), plus tagged templates, symbols, and `Proxy`/`Reflect`. Runnable examples use only features available in Node 22; features newer than that are shown as plain code.

[Back to contents](../README.md#contents)

---

### 1. Which features did ES2022 add? `Mid`

<details>
<summary>Show answer</summary>

- **Class fields**, **private fields and methods** (`#x`), **static fields** and **static initialization blocks**.
- **Ergonomic brand checks**: `#x in obj`.
- **Top-level `await`** in ES modules.
- **`.at()`** on arrays, strings and typed arrays, with negative indexes counting from the end.
- **`Object.hasOwn(obj, key)`**, a safer replacement for `obj.hasOwnProperty(key)`, which fails on null-prototype objects or objects that override `hasOwnProperty`.
- **Error `cause`**: `new Error(message, { cause })`.
- **RegExp match indices** with the `d` flag (`match.indices`).

```js run
const items = ['first', 'middle', 'last'];
console.log(items.at(-1));                    // → last

const dict = Object.create(null);
dict.key = 1;
console.log(Object.hasOwn(dict, 'key'));       // → true
console.log(typeof dict.hasOwnProperty);       // → undefined

const match = /(?<year>\d{4})/d.exec('Released in 2025');
console.log(match.indices.groups.year.join('-')); // → 12-16
```

</details>

### 2. Which features did ES2023 add? `Mid`

<details>
<summary>Show answer</summary>

- **`findLast()` and `findLastIndex()`** on arrays and typed arrays: search from the end.
- **Change array by copy**: `toSorted()`, `toReversed()`, `toSpliced()` and `with()` return new arrays (see [Immutability](12-immutability.md#4-which-array-methods-return-a-new-array-instead-of-mutating-the-original-junior)).
- **Hashbang grammar**: `#!/usr/bin/env node` at the start of a script or module is officially valid syntax.
- **Symbols as `WeakMap` keys** (non-registered symbols only).

```js run
const events = [
  { type: 'login', at: 1 },
  { type: 'click', at: 2 },
  { type: 'login', at: 3 },
];

console.log(events.findLast((e) => e.type === 'login').at);  // → 3
console.log(events.findLastIndex((e) => e.type === 'logout')); // → -1

const weak = new WeakMap();
const token = Symbol('token');
weak.set(token, 'metadata');
console.log(weak.get(token)); // → metadata
```

</details>

### 3. Which features did ES2024 add? `Mid`

<details>
<summary>Show answer</summary>

- **`Object.groupBy()` and `Map.groupBy()`** (see [Map, Set, WeakMap and WeakRef](11-map-set-weakmap.md)).
- **`Promise.withResolvers()`**: returns `{ promise, resolve, reject }`, useful when the promise is settled from outside a callback.
- **RegExp `v` flag**: an upgraded Unicode mode with set operations in character classes (`[\p{L}--[a-z]]`) and properties of strings such as `\p{RGI_Emoji}`.
- **Resizable and transferable `ArrayBuffer`**: `new ArrayBuffer(8, { maxByteLength: 64 })`, `buffer.resize()`, `buffer.transfer()`.
- **`String.prototype.isWellFormed()` and `toWellFormed()`**: detect and fix lone surrogates before passing strings to APIs such as `encodeURIComponent`.
- **`Atomics.waitAsync()`** for shared-memory coordination without blocking.

```js run
console.log(/^[\p{L}--[a-z]]+$/v.test('ÄÖÜ')); // → true
console.log(/^[\p{L}--[a-z]]+$/v.test('abc')); // → false

console.log('ok\uD800'.isWellFormed());              // → false
console.log('ok\uD800'.toWellFormed() === 'ok\uFFFD'); // → true

const buffer = new ArrayBuffer(4, { maxByteLength: 16 });
buffer.resize(12);
console.log(buffer.byteLength, buffer.resizable); // → 12 true

const { promise, resolve } = Promise.withResolvers();
setTimeout(() => resolve('settled from outside'), 10);
promise.then((value) => console.log(value)); // → settled from outside
```

</details>

### 4. Which features did ES2025 add? `Mid`

<details>
<summary>Show answer</summary>

- **Iterator helpers**: `map`, `filter`, `take`, `drop`, `flatMap`, `reduce`, `toArray` and more on iterators, plus `Iterator.from()` (see [Iterators and Generators](10-iterators-generators.md#6-what-are-iterator-helpers-mid)).
- **New `Set` methods**: `union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf`, `isDisjointFrom`.
- **Import attributes and JSON modules**: `import data from './data.json' with { type: 'json' };`.
- **`RegExp.escape()`**: safely turn user input into a literal regular expression pattern.
- **RegExp pattern modifiers**: change flags for part of a pattern, such as `(?i:abc)`.
- **Duplicate named capture groups** in different alternatives of a pattern.
- **`Promise.try()`**: run a function that may be synchronous or asynchronous and always get a promise, with synchronous throws turned into rejections.
- **`Float16Array`**, `Math.f16round()` and `DataView` half-float methods.

```js run
// Available in Node 22: iterator helpers and Set methods
console.log([1, 2, 3, 4].values().map((n) => n * n).filter((n) => n > 4).toArray()); // → [ 9, 16 ]
console.log([...new Set([1, 2]).union(new Set([2, 3]))]); // → [ 1, 2, 3 ]
```

```js
// Newer than Node 22: check support in your target runtimes before using
const pattern = new RegExp(`^${RegExp.escape(userInput)}$`);

const result = await Promise.try(() => maybeSyncOrAsync(id));

const dateRe = /(?<year>\d{4})-\d{2}|\d{2}\/(?<year>\d{4})/; // same group name in both alternatives
```

New features usually land in browsers and Node before or around the time the specification is published, but support varies. Check compatibility tables (MDN, caniuse) for the runtimes you target, and remember that transpilers can convert syntax but cannot always polyfill built-ins.

</details>

### ES2026 at a glance

The 2026 edition was published in June 2026, so interviewers may ask what is new in it:

- **`Array.fromAsync(source, mapFn)`**: builds an array from an async iterable, or from an iterable of promises, awaiting the items one after another.
- **`JSON.parse` source text access**: the reviver gets a third argument whose `source` is the original text of a primitive value, so long numbers no longer lose digits. `JSON.rawJSON(text)` does the same for `JSON.stringify`.
- **`Map.prototype.getOrInsert(key, value)`** and `getOrInsertComputed(key, fn)`, also on `WeakMap`: read an entry, or insert a default first.
- **`Error.isError(value)`**: a reliable check that also works for errors from another realm, where `instanceof Error` is `false`.
- **`Iterator.concat(...iterables)`**: chains iterables lazily.
- **`Uint8Array` to and from Base64 and hex**: `bytes.toBase64()`, `bytes.toHex()`, `Uint8Array.fromBase64(text)`, `Uint8Array.fromHex(text)`.
- **`Math.sumPrecise(iterable)`**: adds numbers without losing precision in the intermediate steps.

```js run
// Available in Node 22: Array.fromAsync and JSON.parse source text access
const json = '{"id": 12345678901234567890, "qty": 2}';
const keepBigInts = (key, value, { source }) =>
  typeof value === 'number' && !Number.isSafeInteger(value) ? BigInt(source) : value;

console.log(JSON.parse(json).id);              // → 12345678901234567000
console.log(JSON.parse(json, keepBigInts));    // → { id: 12345678901234567890n, qty: 2 }
console.log(JSON.stringify({ id: JSON.rawJSON('12345678901234567890') })); // → {"id":12345678901234567890}

async function* pages() {
  yield ['a', 'b'];
  yield ['c'];
}
Array.fromAsync(pages(), (page) => page.length).then((sizes) => console.log(sizes)); // → [ 2, 1 ]
```

```js
// Newer than Node 22: check support in your target runtimes before using
const counts = new Map();
for (const word of ['a', 'b', 'a']) counts.set(word, counts.getOrInsert(word, 0) + 1); // a: 2, b: 1

Iterator.concat([1, 2], new Set([3])).toArray(); // [1, 2, 3]
new Uint8Array([72, 105]).toBase64();            // 'SGk='

[1e20, 0.1, -1e20].reduce((a, b) => a + b, 0);   // 0
Math.sumPrecise([1e20, 0.1, -1e20]);             // 0.1
```

`Math.sumPrecise([0.1, 0.2])` is still `0.30000000000000004`: the inputs themselves are already rounded (see [Types and Coercion](01-types-and-coercion.md#7-why-is-01--02--03-and-how-do-you-handle-money-and-large-integers-mid)). `Temporal` and explicit resource management (`using`) are finished too, but belong to the next edition, ES2027.

### 5. What are tagged template literals? `Mid`

<details>
<summary>Show answer</summary>

A **tag** is a function placed before a template literal. Instead of producing a string directly, the template calls the tag with an array of the literal string parts and the interpolated values as separate arguments. The tag can return anything.

Uses: escaping values (HTML, SQL parameters), building queries safely, CSS-in-JS (`styled.div`...``), GraphQL (`gql`...``), internationalization, and `String.raw`.

```js run
function sql(strings, ...values) {
  // Build a parameterized query instead of concatenating user input
  const text = strings.reduce((query, part, i) => query + '$' + i + part);
  return { text, values };
}

const email = "x' OR '1'='1";
const query = sql`SELECT * FROM users WHERE email = ${email} AND active = ${true}`;
console.log(query.text);   // → SELECT * FROM users WHERE email = $1 AND active = $2
console.log(query.values); // → [ "x' OR '1'='1", true ]

console.log(String.raw`C:\new\table`); // → C:\new\table

function tagInfo(strings, ...values) {
  return `${strings.length} strings, ${values.length} values, raw: ${strings.raw[0]}`;
}
console.log(tagInfo`a\n${1}b${2}`); // → 3 strings, 2 values, raw: a\n
```

The `strings` array is frozen and is the **same object** every time the same template literal is evaluated, which tags can use as a cache key.

</details>

### 6. What are symbols and well-known symbols used for? `Mid`

<details>
<summary>Show answer</summary>

A `Symbol` is a unique, immutable primitive. Every `Symbol('description')` call creates a new value, even with the same description. Typical uses:

- **Collision-free property keys**: libraries can attach data to objects without clashing with other properties. Symbol keys are skipped by `for...in`, `Object.keys` and `JSON.stringify` (but they are not private: `Object.getOwnPropertySymbols` finds them).
- **Global symbols**: `Symbol.for('app.id')` returns the same symbol everywhere, not only across modules but also across realms (iframes, or Node's `vm` contexts), because all realms share one symbol registry. Well-known symbols such as `Symbol.iterator` are shared between realms too.
- **Well-known symbols** let your objects hook into language behaviour: `Symbol.iterator` (iteration), `Symbol.asyncIterator`, `Symbol.toPrimitive` (conversion), `Symbol.toStringTag` (`Object.prototype.toString` output) and `Symbol.hasInstance` (`instanceof`).

```js run
const id = Symbol('id');
const user = { name: 'Ali', [id]: 42 };

console.log(Object.keys(user));       // → [ 'name' ]
console.log(JSON.stringify(user));    // → {"name":"Ali"}
console.log(user[id]);                // → 42
console.log(Symbol('id') === Symbol('id'));         // → false
console.log(Symbol.for('app') === Symbol.for('app')); // → true

// Another realm has its own Array and Object, but the same symbol registry
const other = require('node:vm').runInNewContext('({ sym: Symbol.for("app"), Array })');
console.log(other.Array === Array);                  // → false
console.log(other.sym === Symbol.for('app'));        // → true

class Temperature {
  constructor(celsius) {
    this.celsius = celsius;
  }
  get [Symbol.toStringTag]() {
    return 'Temperature';
  }
  [Symbol.toPrimitive](hint) {
    return hint === 'string' ? `${this.celsius}°C` : this.celsius;
  }
}

const t = new Temperature(25);
console.log(Object.prototype.toString.call(t)); // → [object Temperature]
console.log(`${t}`, t + 5);                      // → 25°C 30
```

</details>

### 7. What are `Proxy` and `Reflect` used for? `Senior`

<details>
<summary>Show answer</summary>

A **`Proxy`** wraps an object and intercepts fundamental operations through **traps**: `get`, `set`, `has`, `deleteProperty`, `ownKeys`, `apply`, `construct` and more. **`Reflect`** provides methods with the same names that perform the default behaviour, so traps can add logic and then forward the operation correctly (including the `receiver` for getters and setters).

Real uses: validation, change tracking and reactivity (Vue 3 and MobX use proxies), default values, logging and debugging, access control, and API clients with dynamic method names.

```js run
function createValidated(target, schema) {
  return new Proxy(target, {
    set(obj, key, value, receiver) {
      const check = schema[key];
      if (check && !check(value)) throw new TypeError(`Invalid value for ${String(key)}: ${value}`);
      return Reflect.set(obj, key, value, receiver);
    },
    get(obj, key, receiver) {
      if (!(key in obj)) return `(no ${String(key)})`;
      return Reflect.get(obj, key, receiver);
    },
  });
}

const user = createValidated({}, {
  age: (v) => Number.isInteger(v) && v >= 0,
});

user.age = 30;
console.log(user.age);   // → 30
console.log(user.email); // → (no email)

try {
  user.age = -5;
} catch (error) {
  console.log(error.message); // → Invalid value for age: -5
}
```

Caveats: proxies add overhead to every intercepted operation, so avoid them on hot paths; a proxy is a different identity from its target (`proxy !== target`); and built-ins with internal slots (`Map`, `Date`, private class fields) do not work through a proxy unless methods are bound to the original target.

</details>

---

[&larr; Previous: Security](15-security.md) | [Back to contents](../README.md#contents)
