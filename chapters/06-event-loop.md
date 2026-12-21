# 6. The Event Loop

How JavaScript runs asynchronous code on a single thread: the call stack, tasks (macrotasks), microtasks, rendering, and Node's `process.nextTick` and `setImmediate`. Every ordering example below is executed by `npm test`, so the printed output is real.

[Back to contents](../README.md#contents)

---

### 1. How does the JavaScript event loop work? `Junior`

<details>
<summary>Show answer</summary>

JavaScript runs your code on a **single thread** with one **call stack**. Slow operations (timers, network, file I/O, user input) are handled by the host environment (the browser or Node), which queues a callback when the operation completes. The **event loop** is the mechanism that decides what runs next:

1. Take the oldest **task** (also called a macrotask) from a task queue and run it to completion. Running the main script is the first task.
2. When the call stack is empty, run **all microtasks** in the microtask queue, including any microtasks queued while doing so.
3. In browsers, **render** if needed (`requestAnimationFrame` callbacks, style, layout, paint), usually aiming for the display's refresh rate.
4. Repeat.

Consequences you should be able to state:

- Code is never interrupted mid-function by a callback ("run to completion").
- `setTimeout(fn, 0)` means "run `fn` in a later task", not "run now". The delay is a minimum, not a guarantee.
- A long synchronous task blocks everything else, including clicks and rendering.

```js run
console.log('1: script start');
setTimeout(() => console.log('4: timeout task'), 0);
Promise.resolve().then(() => console.log('3: microtask'));
console.log('2: script end');
// Output:
// 1: script start
// 2: script end
// 3: microtask
// 4: timeout task
```

</details>

### 2. What is the difference between microtasks and macrotasks? `Mid`

<details>
<summary>Show answer</summary>

| | Macrotasks (tasks) | Microtasks |
| --- | --- | --- |
| Sources | Main script, `setTimeout`, `setInterval`, I/O, UI events, `MessageChannel`, `setImmediate` (Node) | Promise reactions (`then`/`catch`/`finally`, code after `await`), `queueMicrotask`, `MutationObserver` |
| When they run | One per event loop iteration | **All** of them, whenever the call stack becomes empty (after each task, and between callbacks) |
| Effect on rendering | The browser can render between tasks | No rendering until the microtask queue is empty |

The important rule: **after every task, the microtask queue is drained completely before the next task starts**. So microtasks queued by a timer callback run before the next timer callback.

```js run
setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('microtask from timeout 1'));
}, 0);
setTimeout(() => console.log('timeout 2'), 0);

Promise.resolve()
  .then(() => {
    console.log('microtask 1');
    queueMicrotask(() => console.log('microtask 3 (queued by microtask 1)'));
  })
  .then(() => console.log('microtask 2'));

console.log('sync');
// Output:
// sync
// microtask 1
// microtask 3 (queued by microtask 1)
// microtask 2
// timeout 1
// microtask from timeout 1
// timeout 2
```

`microtask 3` runs before `microtask 2` because it was queued while `microtask 1` was running, while `microtask 2` is only queued when the promise returned by the first `then` settles, which happens right after `microtask 1` returns.

</details>

### 3. Predict the output: `async`/`await`, promises and `setTimeout` together. `Mid`

<details>
<summary>Show answer</summary>

This is the classic event loop interview question. The key facts:

- An `async` function runs **synchronously** until its first `await`.
- The code after `await` continues in a **microtask**.
- The executor function passed to `new Promise` runs **synchronously**.

```js run
async function first() {
  console.log('first start');
  await second();
  console.log('first end');
}

async function second() {
  console.log('second');
}

console.log('script start');
setTimeout(() => console.log('setTimeout'), 0);
first();
new Promise((resolve) => {
  console.log('promise executor');
  resolve();
}).then(() => console.log('then'));
console.log('script end');
// Output:
// script start
// first start
// second
// promise executor
// script end
// first end
// then
// setTimeout
```

Walkthrough: all synchronous code runs first (`script start`, `first start`, `second`, `promise executor`, `script end`). `await second()` queued the continuation of `first` as a microtask **before** the `then` callback was queued, so `first end` prints before `then`. The timer is a macrotask and runs last.

Note: older engines needed extra microtask ticks for `await`, so very old articles show `then` before `first end`. Engines implementing the current specification print the order above.

</details>

### 4. What does `queueMicrotask` do, and when would you use it? `Mid`

<details>
<summary>Show answer</summary>

`queueMicrotask(callback)` schedules `callback` as a microtask: it runs after the current synchronous code finishes, but before any timer, I/O or rendering. It is equivalent to `Promise.resolve().then(callback)` without creating a promise, and errors thrown in the callback are reported as uncaught exceptions instead of becoming rejected promises.

Typical uses:

- **Batching**: collect several synchronous updates and process them once at the end of the current task.
- Making a callback **consistently asynchronous** (never sometimes sync, sometimes async), which avoids subtle ordering bugs.

```js run
const pending = [];
let scheduled = false;

function logLater(message) {
  pending.push(message);
  if (!scheduled) {
    scheduled = true;
    queueMicrotask(() => {
      console.log(`flushing ${pending.length} messages: ${pending.join(', ')}`);
      pending.length = 0;
      scheduled = false;
    });
  }
}

logLater('a');
logLater('b');
logLater('c');
console.log('sync work done');
// Output:
// sync work done
// flushing 3 messages: a, b, c
```

Frameworks use the same idea to batch state updates and DOM work.

</details>

### 5. How do `process.nextTick` and `setImmediate` fit into the Node.js event loop? `Senior`

<details>
<summary>Show answer</summary>

Node's event loop (implemented by libuv) runs in **phases**: timers, pending callbacks, poll (I/O), check (`setImmediate`), and close callbacks. On top of that, Node has two queues that run between callbacks:

1. the **`process.nextTick` queue**, and
2. the **promise microtask queue**.

In a CommonJS script, after the main code finishes, the `nextTick` queue is drained first, then promise microtasks:

```js run
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');
// Output:
// sync
// nextTick
// promise
// timeout
```

In an **ES module**, the order of `nextTick` and promises is reversed for top-level code, because evaluating the module is itself part of a promise job, so the promise microtask runs before Node gets a chance to process the `nextTick` queue:

```js run module
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');
// Output:
// sync
// promise
// nextTick
```

**`setImmediate` vs `setTimeout(fn, 0)`**: from the main module their order is **not deterministic** (it depends on how fast the loop starts). Inside an I/O callback, `setImmediate` always runs first, because the check phase comes right after the poll phase:

```js run
const fs = require('node:fs');

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
// Output:
// immediate
// timeout
```

Guidance: prefer `queueMicrotask` or promises for "run soon" logic, use `setImmediate` to yield to I/O, and avoid recursive `process.nextTick`, which can starve I/O completely.

</details>

### 6. Why does a long-running task freeze the page, and how do you break it up? `Mid`

<details>
<summary>Show answer</summary>

While a task runs, the main thread cannot handle input, run other callbacks or render. A task longer than about 50 ms is considered a **long task** and hurts responsiveness, which shows up in the **Interaction to Next Paint (INP)** Core Web Vital.

Ways to fix it:

1. **Do less work**: better algorithms, caching, virtualizing long lists.
2. **Split the work into chunks** and yield to the event loop between them, so input and rendering can happen.
3. **Move CPU-heavy work off the main thread** with a Web Worker (or a worker thread in Node).

A chunking pattern that yields with a new task between chunks:

```js run
const yieldToEventLoop = () => new Promise((resolve) => setTimeout(resolve, 0));

async function processInChunks(items, handle, chunkSize = 1000) {
  for (let i = 0; i < items.length; i += chunkSize) {
    items.slice(i, i + chunkSize).forEach(handle);
    await yieldToEventLoop(); // other tasks (clicks, rendering) can run here
  }
}

let sum = 0;
const items = Array.from({ length: 5000 }, (_, i) => i + 1);
setTimeout(() => console.log('other task ran between chunks'), 0);

processInChunks(items, (n) => (sum += n)).then(() => console.log('sum:', sum));
// Output:
// other task ran between chunks
// sum: 12502500
```

In browsers, `scheduler.yield()` is a purpose-built way to yield that keeps your continuation at the front of the queue; it is available in Chromium-based browsers (129+) and Firefox (142+) but not in Safari, so feature-detect it and fall back to `setTimeout`. Yielding with a resolved promise does **not** help, because microtasks run before rendering.

</details>

### 7. Can microtasks block the event loop? `Senior`

<details>
<summary>Show answer</summary>

Yes. Because the microtask queue is drained completely before the next task or render, a microtask that keeps queueing more microtasks **starves** everything else: timers never fire, I/O callbacks never run and the browser never repaints. Unlike a tight `while` loop, the code looks asynchronous, which makes the bug easy to miss.

```js run
let ticks = 0;
setTimeout(() => console.log(`timeout ran after ${ticks} microtasks`), 0);

function spin() {
  if (++ticks < 100_000) queueMicrotask(spin); // imagine this had no limit
}
spin();
// Output:
// timeout ran after 100000 microtasks
```

With no limit, the timeout would never run. The same happens with recursive `process.nextTick` in Node and with promise chains that keep resolving synchronously.

If work genuinely needs to repeat, schedule it as a **task** (`setTimeout`, `setImmediate`, `MessageChannel`, `scheduler.postTask` where available) so that other tasks and rendering get a turn.

</details>

---

[&larr; Previous: Prototypes and Classes](05-prototypes-and-classes.md) | [Next: Promises and Async/Await &rarr;](07-promises-async-await.md)
