# 7. Promises and Async/Await

Promise states, the combinators (`all`, `allSettled`, `race`, `any`), parallel vs sequential work, timeouts and cancellation with `AbortController`, unhandled rejections, promisifying callbacks and the most common `async`/`await` mistakes.

[Back to contents](../README.md#contents)

---

### 1. What is a promise and what states can it be in? `Junior`

<details>
<summary>Show answer</summary>

A promise is an object representing the **eventual result** of an asynchronous operation. It is in one of three states:

- **pending**: not finished yet;
- **fulfilled**: finished with a value;
- **rejected**: failed with a reason (usually an `Error`).

A promise that is fulfilled or rejected is **settled**, and once settled it never changes state again. Calling `resolve` or `reject` a second time is ignored.

`then`, `catch` and `finally` register reactions and always return a **new** promise, which is what makes chaining work. Reactions always run asynchronously as microtasks, even if the promise is already settled.

```js run
const promise = new Promise((resolve, reject) => {
  resolve('first');
  resolve('second'); // ignored
  reject(new Error('ignored too'));
});

promise
  .then((value) => {
    console.log(value); // → first
    return value.toUpperCase();
  })
  .then((value) => console.log(value)) // → FIRST
  .finally(() => console.log('done')); // → done
```

If a `then` callback returns a promise (or any "thenable"), the chain waits for it and continues with its result. If a callback throws, the returned promise is rejected and the error skips ahead to the next `catch`.

</details>

### 2. What is the difference between `Promise.all`, `Promise.allSettled`, `Promise.race` and `Promise.any`? `Mid`

<details>
<summary>Show answer</summary>

| Method | Fulfills when | Rejects when | Use for |
| --- | --- | --- | --- |
| `Promise.all` | **all** fulfill (with an array of values, in input order) | **any** rejects (fail fast, with that reason) | Independent operations that all must succeed |
| `Promise.allSettled` | **all** settle (with `{ status, value \| reason }` objects) | never | Run everything and report each outcome |
| `Promise.race` | the **first to settle** fulfills | the first to settle rejects | Timeouts, "whichever answers first" |
| `Promise.any` | the **first to fulfill** | **all** reject (with an `AggregateError`) | Fallback mirrors, first successful source |

```js run
const wait = (ms, value, fail = false) =>
  new Promise((resolve, reject) => setTimeout(() => (fail ? reject(new Error(value)) : resolve(value)), ms));

async function main() {
  console.log(await Promise.all([wait(20, 'a'), wait(10, 'b')]));

  try {
    await Promise.all([wait(10, 'ok'), wait(5, 'boom', true)]);
  } catch (error) {
    console.log('all rejected:', error.message);
  }

  const results = await Promise.allSettled([wait(5, 'ok'), wait(5, 'boom', true)]);
  console.log(results.map((r) => r.status).join(', '));

  console.log('race:', await Promise.race([wait(20, 'slow'), wait(5, 'fast')]));
  console.log('any:', await Promise.any([wait(5, 'failed', true), wait(15, 'backup')]));

  try {
    await Promise.any([wait(5, 'x', true), wait(5, 'y', true)]);
  } catch (error) {
    console.log(error.name, error.errors.length);
  }
}
main();
// Output:
// [ 'a', 'b' ]
// all rejected: boom
// fulfilled, rejected
// race: fast
// any: backup
// AggregateError 2
```

Note that `Promise.all` failing fast does **not** cancel the other operations; they keep running and their results are ignored. Use an `AbortController` if you need to stop them.

</details>

### 3. How does `async`/`await` relate to promises? `Junior`

<details>
<summary>Show answer</summary>

`async`/`await` is syntax built on promises:

- An **`async` function always returns a promise**. A returned value fulfills it; a thrown error rejects it.
- **`await`** pauses the async function until the awaited promise settles, then resumes with its value, or throws its rejection reason at that line. Other code keeps running in the meantime; only this function is paused.
- `await` on a non-promise value wraps it in a resolved promise.

```js run
async function getNumber() {
  return 42;
}

async function failing() {
  throw new Error('nope');
}

async function main() {
  console.log(getNumber() instanceof Promise); // → true
  console.log(await getNumber());              // → 42

  try {
    await failing();
  } catch (error) {
    console.log('caught:', error.message);     // → caught: nope
  }

  // the same flow written with then/catch
  await failing().catch((error) => console.log('then-style:', error.message)); // → then-style: nope
}
main();
```

`await` is allowed inside `async` functions and at the top level of ES modules (top-level await).

</details>

### 4. How do you run asynchronous operations in parallel instead of sequentially? `Mid`

<details>
<summary>Show answer</summary>

Each `await` waits before the next line runs. If the operations do not depend on each other, awaiting them one by one wastes time. **Start them all first, then await them together** with `Promise.all` (or `allSettled`).

```js run
let running = 0;
let maxRunning = 0;

// Simulates a request that takes 50 ms and tracks how many run at the same time
async function request(name) {
  running++;
  maxRunning = Math.max(maxRunning, running);
  await new Promise((resolve) => setTimeout(resolve, 50));
  running--;
  return name;
}

async function sequential() {
  maxRunning = 0;
  const user = await request('user');     // ~50 ms
  const orders = await request('orders'); // another ~50 ms after that
  return [user, orders];
}

async function parallel() {
  maxRunning = 0;
  // both requests start before either is awaited: ~50 ms in total
  const [user, orders] = await Promise.all([request('user'), request('orders')]);
  return [user, orders];
}

async function main() {
  await sequential();
  console.log('sequential, max requests in flight:', maxRunning);
  await parallel();
  console.log('parallel, max requests in flight:', maxRunning);
}
main();
// Output:
// sequential, max requests in flight: 1
// parallel, max requests in flight: 2
```

Sequential is correct when one step needs the previous result, or when you must limit load (for example, calling a rate-limited API). For large lists, use a **concurrency limit** (process N at a time) instead of firing thousands of requests at once.

</details>

### 5. How do you add a timeout to an async operation or cancel a `fetch`? `Mid`

<details>
<summary>Show answer</summary>

Promises themselves cannot be cancelled, but the work behind them can be, if the API accepts an **`AbortSignal`**. `fetch`, many Node APIs (`fs.readFile`, `timers/promises`, `events.once`), `addEventListener` and most modern libraries do.

```js
// Cancel a fetch after 5 seconds (AbortSignal.timeout is widely supported)
const response = await fetch('/api/report', { signal: AbortSignal.timeout(5000) });

// Cancel manually, for example when the user leaves the page
const controller = new AbortController();
fetch('/api/search?q=js', { signal: controller.signal }).catch((error) => {
  if (error.name === 'AbortError') return; // expected
  throw error;
});
controller.abort();

// Combine signals: whichever aborts first wins
const signal = AbortSignal.any([controller.signal, AbortSignal.timeout(5000)]);
```

When an API does not support signals, you can still stop **waiting** for it with `Promise.race`, but the underlying work keeps running:

```js run
function withTimeout(promise, ms) {
  let timer;
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error(`Timed out after ${ms} ms`)), ms);
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}

const slow = new Promise((resolve) => setTimeout(() => resolve('result'), 200));
const fast = new Promise((resolve) => setTimeout(() => resolve('result'), 10));

withTimeout(fast, 100).then(console.log);                        // → result
withTimeout(slow, 50).catch((error) => console.log(error.message)); // → Timed out after 50 ms
```

Clearing the timer in `finally` matters: otherwise each call leaves a pending timer that keeps a Node process alive.

</details>

### 6. What happens to unhandled promise rejections? `Mid`

<details>
<summary>Show answer</summary>

A rejected promise with no rejection handler attached by the end of the current microtask processing is an **unhandled rejection**.

- **Browsers** fire an `unhandledrejection` event on `window` and log an error in the console. The page keeps running.
- **Node.js** (since version 15) treats an unhandled rejection like an uncaught exception by default: it prints the error and **exits the process** with a non-zero code. You can observe them with `process.on('unhandledRejection', ...)`.

```js run
process.on('unhandledRejection', (reason) => {
  console.log('unhandled:', reason.message);
});

Promise.reject(new Error('nobody caught me'));

const handled = Promise.reject(new Error('caught'));
handled.catch(() => console.log('handled properly'));
// Output:
// handled properly
// unhandled: nobody caught me
```

Good practice: always `await` or `return` promises (so errors propagate to a caller that handles them), add a `.catch` at the end of fire-and-forget chains, and use global handlers only for logging and crash reporting, not as a recovery strategy. Linters can catch floating promises (for example, `@typescript-eslint/no-floating-promises`).

</details>

### 7. How do you convert a callback-based API into a promise-based one? `Mid`

<details>
<summary>Show answer</summary>

Wrap the call in `new Promise` and call `resolve` or `reject` from the callback. For Node-style callbacks (`(error, result) => {}`), `util.promisify` does it for you, and many Node modules already have promise versions (`node:fs/promises`, `node:timers/promises`).

```js run
const { promisify } = require('node:util');

// A Node-style callback API
function readConfig(name, callback) {
  setTimeout(() => {
    if (!name) callback(new Error('name required'));
    else callback(null, { name, debug: true });
  }, 10);
}

// Manual wrapping
function readConfigAsync(name) {
  return new Promise((resolve, reject) => {
    readConfig(name, (error, result) => (error ? reject(error) : resolve(result)));
  });
}

// util.promisify does the same for (error, result) callbacks
const readConfigPromisified = promisify(readConfig);

// Promise.withResolvers (ES2024) is handy when resolve/reject are needed outside the executor
function nextEvent(emitter, type) {
  const { promise, resolve } = Promise.withResolvers();
  emitter.addEventListener(type, resolve, { once: true });
  return promise;
}

async function main() {
  console.log((await readConfigAsync('app')).name);       // → app
  console.log((await readConfigPromisified('api')).debug); // → true

  const target = new EventTarget();
  setTimeout(() => target.dispatchEvent(new Event('ready')), 10);
  console.log((await nextEvent(target, 'ready')).type);    // → ready
}
main();
```

Make sure the callback can only settle the promise once, and that synchronous errors thrown by the wrapped function end up as rejections (inside the executor they do automatically).

</details>

### 8. What are the most common `async`/`await` mistakes? `Mid`

<details>
<summary>Show answer</summary>

1. **Using `forEach` with an async callback.** `forEach` ignores the returned promises, so it does not wait and errors become unhandled rejections. Use `for...of` (sequential) or `Promise.all(items.map(...))` (parallel).
2. **Forgetting `await`**, so you work with a promise instead of a value and errors escape your `try/catch`.
3. **Awaiting independent operations one by one** (see question 4).
4. **`return promise` instead of `return await promise` inside `try/catch`**: without `await`, a rejection is not caught by that `catch` block.
5. **Mixing styles** (`await` plus `.then`) in a way that makes the flow hard to follow.

```js run
const save = (n) => new Promise((resolve) => setTimeout(() => resolve(n), 10 * (4 - n)));

async function withForEach() {
  const saved = [];
  [1, 2, 3].forEach(async (n) => saved.push(await save(n)));
  return saved; // returns before anything is saved
}

async function withForOf() {
  const saved = [];
  for (const n of [1, 2, 3]) saved.push(await save(n));
  return saved;
}

async function withPromiseAll() {
  return Promise.all([1, 2, 3].map(save));
}

async function main() {
  console.log(await withForEach());
  console.log(await withForOf());
  console.log(await withPromiseAll());
}
main();
// Output:
// []
// [ 1, 2, 3 ]
// [ 1, 2, 3 ]
```

And mistake 4 in action:

```js run
const fail = async () => {
  throw new Error('failed');
};

async function withoutAwait() {
  try {
    return fail(); // the rejection happens after leaving the try block
  } catch {
    return 'recovered';
  }
}

async function withAwait() {
  try {
    return await fail();
  } catch {
    return 'recovered';
  }
}

withoutAwait().catch((error) => console.log('withoutAwait rejected:', error.message));
withAwait().then((value) => console.log('withAwait:', value));
// Output:
// withAwait: recovered
// withoutAwait rejected: failed
```

</details>

---

[&larr; Previous: The Event Loop](06-event-loop.md) | [Next: Error Handling &rarr;](08-error-handling.md)
