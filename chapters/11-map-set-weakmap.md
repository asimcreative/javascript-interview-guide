# 11. Map, Set, WeakMap and WeakRef

When to choose `Map` and `Set` over objects and arrays, the ES2025 set methods, key equality, weak collections, `WeakRef`/`FinalizationRegistry`, and grouping with `Object.groupBy` and `Map.groupBy`.

[Back to contents](../README.md#contents)

---

### 1. When should you use a `Map` instead of a plain object? `Junior`

<details>
<summary>Show answer</summary>

Use a **`Map`** when you need a dictionary whose keys are data:

- **Any key type**: objects, functions, numbers and `NaN` stay as they are. Object keys are always converted to strings (or symbols).
- **No inherited keys**: a plain object inherits from `Object.prototype`, so keys like `constructor` or `__proto__` can collide or cause security bugs.
- **Insertion order** is always preserved (objects order integer-like keys first).
- **`size`**, direct iteration (`for...of`, `.entries()`), and methods designed for frequent additions and deletions.

Use a **plain object** for records with a fixed, known shape (`{ id, name, email }`), and when you need JSON serialization directly.

```js run
const visits = new Map();
const user = { id: 1 };

visits.set(user, 3);
visits.set('1', 'string key');
visits.set(1, 'number key');

console.log(visits.get(user)); // → 3
console.log(visits.size);      // → 3
console.log(visits.get(1), '/', visits.get('1')); // → number key / string key

const obj = {};
obj[1] = 'number key';
obj['1'] = 'string key'; // same property: object keys become strings
console.log(Object.keys(obj).length); // → 1

const ordered = { b: 1, 2: 'two', a: 2, 1: 'one' };
console.log(Object.keys(ordered).join(',')); // → 1,2,b,a
console.log(JSON.stringify(Object.fromEntries(new Map([['x', 1]])))); // → {"x":1}
```

</details>

### 2. What is a `Set`, and which set operations does JavaScript support? `Junior`

<details>
<summary>Show answer</summary>

A `Set` stores **unique values** in insertion order, with fast `has`, `add` and `delete`. The quickest way to remove duplicates from an array is `[...new Set(array)]`.

ES2025 added set-algebra methods (available in current browsers and Node 22+): `union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf` and `isDisjointFrom`. They return new sets and do not mutate the original.

```js run
const frontend = new Set(['js', 'css', 'html', 'react']);
const backend = new Set(['js', 'php', 'sql']);

console.log([...new Set([3, 1, 3, 2, 1])]);                   // → [ 3, 1, 2 ]
console.log([...frontend.intersection(backend)]);             // → [ 'js' ]
console.log([...frontend.union(backend)].length);             // → 6
console.log([...backend.difference(frontend)].join(','));     // → php,sql
console.log([...frontend.symmetricDifference(backend)].length); // → 5
console.log(new Set(['js']).isSubsetOf(backend));             // → true
console.log(frontend.has('react'), backend.has('react'));     // → true false
```

`array.includes(x)` scans the whole array on each call, while `set.has(x)` is effectively constant-time, so convert to a `Set` when you check membership many times.

</details>

### 3. What is a `WeakMap`, and when would you use one? `Mid`

<details>
<summary>Show answer</summary>

A `WeakMap` is a map whose **keys must be objects** (or non-registered symbols) and are held **weakly**: if nothing else references a key, it can be garbage-collected and its entry disappears. Because entries can vanish at any time, a `WeakMap` is **not iterable** and has no `size` or `clear`; it only offers `get`, `set`, `has` and `delete`.

Use it to **associate data with objects you do not own, without keeping them alive**:

- caching computed results per object;
- storing metadata for DOM nodes;
- private data for instances (the pre-`#private` technique).

```js run
const cache = new WeakMap();

function expensiveSummary(report) {
  if (!cache.has(report)) {
    cache.set(report, `${report.rows.length} rows, total ${report.rows.reduce((a, b) => a + b, 0)}`);
  }
  return cache.get(report);
}

let report = { rows: [10, 20, 30] };
console.log(expensiveSummary(report)); // → 3 rows, total 60
console.log(cache.has(report));        // → true

report = null; // the cached entry can now be garbage-collected with the object
```

With a regular `Map`, the cache would keep every report object alive forever, which is a memory leak. `WeakSet` is the same idea for membership ("have I already processed this object?").

</details>

### 4. What is the difference between weak collections and `WeakRef`/`FinalizationRegistry`? `Senior`

<details>
<summary>Show answer</summary>

- **`WeakMap`/`WeakSet`** hold keys weakly, but you can only look entries up using the object itself. You can never observe *when* an object was collected.
- **`WeakRef`** (ES2021) wraps an object without keeping it alive; `ref.deref()` returns the object or `undefined` if it has been collected.
- **`FinalizationRegistry`** lets you register a callback that *may* run some time after an object is collected.

```js
const ref = new WeakRef(largeImage);
// later
const image = ref.deref();
if (image) draw(image);
else reload();

const registry = new FinalizationRegistry((key) => cache.delete(key));
registry.register(largeImage, 'image-42');
```

Garbage collection is **non-deterministic**: timing differs between engines and runs, an object may never be collected before the program exits, and finalizers may never run. So these tools are only suitable for **optimizations**, such as caches of large, re-creatable objects. Never use them for program logic or for cleanup that must happen (closing files, releasing locks): do that explicitly. The language proposal itself advises avoiding them when possible.

</details>

### 5. How do `Map` and `Set` compare keys? `Mid`

<details>
<summary>Show answer</summary>

They use **SameValueZero**: like `===`, except that `NaN` equals `NaN` (and `+0` and `-0` are treated as the same key). Objects are compared **by reference**, not by content.

```js run
const set = new Set([NaN, NaN, 0, -0]);
console.log(set.size); // → 2

const map = new Map();
map.set({ id: 1 }, 'first');
console.log(map.get({ id: 1 })); // → undefined

const key = { id: 1 };
map.set(key, 'second');
console.log(map.get(key)); // → second

const coords = new Set();
coords.add([1, 2]);
console.log(coords.has([1, 2])); // → false
coords.add('1,2');               // a primitive key works by value
console.log(coords.has('1,2'));  // → true
```

If you need value-based keys for composite data (coordinates, pairs), convert them to a primitive key, for example `` `${x},${y}` `` or `JSON.stringify` of a stable structure, or keep a canonical object per value and reuse it.

</details>

### 6. How do you group array items with `Object.groupBy` and `Map.groupBy`? `Mid`

<details>
<summary>Show answer</summary>

ES2024 added two static grouping functions:

- **`Object.groupBy(items, callback)`** returns a **null-prototype object** whose keys are the strings (or symbols) returned by the callback.
- **`Map.groupBy(items, callback)`** returns a **`Map`**, so the group keys can be any value, including objects.

```js run
const orders = [
  { id: 1, status: 'paid', total: 50 },
  { id: 2, status: 'pending', total: 20 },
  { id: 3, status: 'paid', total: 30 },
];

const byStatus = Object.groupBy(orders, (order) => order.status);
console.log(Object.keys(byStatus).join(', '));         // → paid, pending
console.log(byStatus.paid.map((o) => o.id).join(',')); // → 1,3
console.log(Object.getPrototypeOf(byStatus));          // → null

const bySize = Map.groupBy(orders, (order) => (order.total >= 30 ? 'large' : 'small'));
console.log(bySize.get('large').length); // → 2

// Before groupBy, the usual approach was reduce:
const counts = orders.reduce((acc, { status }) => {
  acc[status] = (acc[status] ?? 0) + 1;
  return acc;
}, {});
console.log(JSON.stringify(counts)); // → {"paid":2,"pending":1}
```

The null prototype means the result has no inherited methods such as `hasOwnProperty`, so use `Object.hasOwn(byStatus, key)` or `key in byStatus`. Note that these are static functions; there is no `array.groupBy()` method, because adding one to `Array.prototype` conflicted with code on existing websites.

</details>

---

[&larr; Previous: Iterators and Generators](10-iterators-generators.md) | [Next: Immutability and Copying &rarr;](12-immutability.md)
