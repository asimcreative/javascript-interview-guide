# 10. Iterators and Generators

The iteration protocols, generator functions, two-way communication with `next`/`return`/`throw`, async iteration with `for await...of`, lazy sequences and the ES2025 iterator helpers.

[Back to contents](../README.md#contents)

---

### 1. What are the iterable and iterator protocols? `Mid`

<details>
<summary>Show answer</summary>

- An **iterator** is an object with a `next()` method that returns `{ value, done }` results.
- An **iterable** is an object with a `[Symbol.iterator]()` method that returns an iterator.

Language features that consume iterables include `for...of`, spread (`[...x]`), destructuring, `Array.from`, `new Map(x)`, `new Set(x)`, `Promise.all(x)` and `yield*`. Strings, arrays, maps, sets, typed arrays, `arguments` and DOM collections such as `NodeList` are built-in iterables. **Plain objects are not** (use `Object.entries(obj)`).

```js run
class Range {
  constructor(start, end) {
    this.start = start;
    this.end = end;
  }

  [Symbol.iterator]() {
    let current = this.start;
    const end = this.end;
    return {
      next() {
        return current <= end ? { value: current++, done: false } : { value: undefined, done: true };
      },
    };
  }
}

const range = new Range(1, 4);
console.log([...range]);          // → [ 1, 2, 3, 4 ]
const [first, second] = range;
console.log(first, second);       // → 1 2
console.log(Array.from(new Range(5, 7), (n) => n * 2).join(' ')); // → 10 12 14
```

Calling the protocol by hand shows what `for...of` does behind the scenes:

```js run
const iterator = [10, 20][Symbol.iterator]();
console.log(JSON.stringify(iterator.next())); // → {"value":10,"done":false}
console.log(JSON.stringify(iterator.next())); // → {"value":20,"done":false}
console.log(JSON.stringify(iterator.next())); // → {"done":true}
```

`JSON.stringify` omits `value: undefined`, which is why the last result shows only `done`.

An iterator may also implement `return()`, which `for...of` calls when the loop exits early (`break`, `return`, an exception), so the iterator can release resources.

</details>

### 2. What is a generator function? `Mid`

<details>
<summary>Show answer</summary>

A generator function (`function*`) returns a **generator object**, which is both an iterator and an iterable. The body does not run when the function is called; it runs step by step each time `next()` is called, pausing at every **`yield`**.

Generators are the easiest way to write iterators, because the function's local state is preserved between steps automatically.

```js run
function* idGenerator(prefix) {
  let id = 1;
  while (true) {
    yield `${prefix}-${id++}`;
  }
}

const ids = idGenerator('order');
console.log(ids.next().value); // → order-1
console.log(ids.next().value); // → order-2

function* take(iterable, count) {
  if (count <= 0) return;
  for (const item of iterable) {
    yield item;
    if (--count === 0) return;
  }
}
console.log([...take(idGenerator('user'), 3)].join(', ')); // → user-1, user-2, user-3

function* concat(...iterables) {
  for (const it of iterables) yield* it; // delegate to another iterable
}
console.log([...concat([1, 2], 'ab', new Set([3]))].join(' ')); // → 1 2 a b 3
```

</details>

### 3. How do you pass values into a generator, and what do `return()` and `throw()` do? `Senior`

<details>
<summary>Show answer</summary>

Generators are two-way: `next(value)` resumes the generator and makes the paused `yield` expression **evaluate to `value`**. (The argument to the first `next()` is ignored because no `yield` is waiting yet.)

- `generator.return(value)` resumes the generator as if a `return` statement were at the paused `yield`: `finally` blocks run, then it finishes with `{ value, done: true }`.
- `generator.throw(error)` resumes it by throwing `error` at the paused `yield`, which the generator can catch.

```js run
function* conversation() {
  try {
    const name = yield 'What is your name?';
    const city = yield `Hello ${name}! Where do you live?`;
    return `${name} lives in ${city}`;
  } catch (error) {
    yield `Recovered from: ${error.message}`;
  } finally {
    console.log('cleanup');
  }
}

const chat = conversation();
console.log(chat.next().value);
console.log(chat.next('Asim').value);
console.log(chat.next('Lahore').value);

const other = conversation();
other.next();
console.log(other.throw(new Error('bad input')).value);
console.log(JSON.stringify(other.return('stopped')));
// Output:
// What is your name?
// Hello Asim! Where do you live?
// cleanup
// Asim lives in Lahore
// Recovered from: bad input
// cleanup
// {"value":"stopped","done":true}
```

This two-way protocol is how libraries like redux-saga, and the original pre-`async` coroutine libraries, worked: the generator yields a promise, a runner resolves it and sends the result back with `next(result)`.

</details>

### 4. What are async iterators and `for await...of`? `Mid`

<details>
<summary>Show answer</summary>

An **async iterable** has a `[Symbol.asyncIterator]()` method whose iterator's `next()` returns a **promise** of `{ value, done }`. **`for await...of`** consumes it, awaiting each step. An **async generator** (`async function*`) is the easiest way to create one: it can both `await` and `yield`.

They fit data that arrives over time: paginated APIs, streams, file lines, events.

```js run
const delay = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Simulates a paginated API
async function fetchPage(page) {
  await delay(5);
  const data = { 1: ['a', 'b'], 2: ['c'], 3: [] };
  return { items: data[page], hasMore: page < 3 };
}

async function* allItems() {
  let page = 1;
  while (true) {
    const { items, hasMore } = await fetchPage(page++);
    yield* items;
    if (!hasMore) return;
  }
}

async function main() {
  for await (const item of allItems()) {
    console.log('item', item);
  }
  console.log('all pages done');
}
main();
// Output:
// item a
// item b
// item c
// all pages done
```

Node streams and the web `ReadableStream` (in Node and modern browsers) are async iterable, so `for await (const chunk of stream)` works. `for await` also accepts sync iterables of promises, but `Promise.all` is better for that because it does not wait for each one in order.

</details>

### 5. How can generators create lazy or infinite sequences? `Mid`

<details>
<summary>Show answer</summary>

A generator computes each value only when it is requested. That allows **infinite** sequences and **lazy pipelines**, where each item flows through every step before the next item is computed, so no intermediate arrays are built and work stops as soon as you have enough.

```js run
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

function* map(iterable, fn) {
  for (const x of iterable) yield fn(x);
}

function* filter(iterable, predicate) {
  for (const x of iterable) if (predicate(x)) yield x;
}

function* take(iterable, count) {
  if (count <= 0) return;
  for (const x of iterable) {
    yield x;
    if (--count === 0) return; // stop without pulling one more item
  }
}

let computed = 0;
const squares = map(naturals(), (n) => {
  computed++;
  return n * n;
});
const firstEvenSquares = take(filter(squares, (n) => n % 2 === 0), 3);

console.log([...firstEvenSquares].join(', ')); // → 4, 16, 36
console.log('squares computed:', computed);     // → squares computed: 6
```

Only 6 squares were computed from an infinite input. Note that `take` returns right after yielding its last item; if it checked the count only when the next item arrived, it would pull (and compute) extra values for nothing. Doing the same with arrays would require choosing a size up front.

</details>

### 6. What are iterator helpers? `Mid`

<details>
<summary>Show answer</summary>

Iterator helpers (ES2025) add lazy, chainable methods directly to iterators: `map`, `filter`, `take`, `drop`, `flatMap`, `reduce`, `toArray`, `forEach`, `some`, `every` and `find`, plus `Iterator.from()` to wrap any iterable or iterator-like object. They are available in current browsers and Node 22+.

Unlike array methods, they are **lazy** and work on infinite sequences, without the helper generators from the previous question.

```js run
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

const result = naturals()
  .filter((n) => n % 3 === 0)
  .map((n) => n * 10)
  .take(4)
  .toArray();
console.log(result); // → [ 30, 60, 90, 120 ]

const map = new Map([
  ['apples', 3],
  ['pears', 0],
  ['plums', 5],
]);
const inStock = map
  .entries()
  .filter(([, qty]) => qty > 0)
  .map(([fruit]) => fruit)
  .toArray();
console.log(inStock.join(', ')); // → apples, plums

console.log(Iterator.from('hello').drop(1).take(3).toArray().join('')); // → ell
```

Async iterator helpers are a separate, later proposal, so these methods do not exist on async iterators yet.

</details>

---

[&larr; Previous: Modules](09-modules.md) | [Next: Map, Set, WeakMap and WeakRef &rarr;](11-map-set-weakmap.md)
