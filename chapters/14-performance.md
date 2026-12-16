# 14. Performance

Debounce and throttle (with implementations you can write in an interview), memoization and LRU caches, measuring with the Performance API and Core Web Vitals, code splitting, and Web Workers.

[Back to contents](../README.md#contents)

---

### 1. What is the difference between debounce and throttle? `Junior`

<details>
<summary>Show answer</summary>

Both limit how often a function runs in response to a stream of events, but in different ways:

- **Debounce**: wait until the events **stop** for a given time, then run once. Typical uses: search-as-you-type, auto-saving a form, recalculating a layout after the window stops resizing.
- **Throttle**: run **at most once per interval** while events keep coming. Typical uses: scroll position tracking, drag handlers, infinite scroll checks, rate-limiting analytics events.

For a user typing for 3 seconds with a 300 ms limit: debounce runs **once**, 300 ms after the last key press; throttle runs about **every 300 ms** during typing.

For work tied to rendering (reading scroll position to update an animation), `requestAnimationFrame` is often a better throttle, because it runs at most once per frame. For visibility checks, `IntersectionObserver` removes the need for scroll handlers entirely.

</details>

### 2. How do you implement a debounce function? `Mid`

<details>
<summary>Show answer</summary>

Keep a timer in a closure. Every call cancels the previous timer and starts a new one; the function only runs when a full `wait` period passes without another call. Pass along the latest arguments and `this`.

```js run
function debounce(fn, wait) {
  let timer = null;
  let lastArgs;
  let lastThis;

  function debounced(...args) {
    lastArgs = args;
    lastThis = this;
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      fn.apply(lastThis, lastArgs);
    }, wait);
  }

  debounced.cancel = () => {
    clearTimeout(timer);
    timer = null;
  };

  debounced.flush = () => {
    if (timer !== null) {
      debounced.cancel();
      fn.apply(lastThis, lastArgs);
    }
  };

  return debounced;
}

const search = debounce((query) => console.log('searching for', query), 50);

// A burst of keystrokes: only the last one triggers a search
search('j');
search('ja');
search('jav');

// After the burst settles, a second burst that is flushed immediately
setTimeout(() => {
  search('react');
  search.flush();
  search.flush(); // nothing pending, so nothing happens
}, 100);
// Output:
// searching for jav
// searching for react
```

Follow-up questions interviewers like: add a `leading` option (run on the first call, then ignore calls until the wait passes), a `maxWait` (guarantee a run during a never-ending stream), and returning a promise of the result. In production code, a well-tested implementation (for example from lodash) handles these edge cases.

</details>

### 3. How do you implement a throttle function? `Mid`

<details>
<summary>Show answer</summary>

Run immediately if enough time has passed since the last run (**leading** call). Otherwise remember the latest arguments and schedule one **trailing** call for when the interval ends, so the final state is not lost.

```js run
function throttle(fn, wait) {
  let lastRun = 0;
  let timer = null;
  let pendingArgs = null;

  return function throttled(...args) {
    const remaining = wait - (Date.now() - lastRun);

    if (remaining <= 0) {
      clearTimeout(timer);
      timer = null;
      lastRun = Date.now();
      fn.apply(this, args);
      return;
    }

    pendingArgs = args; // keep only the latest call
    if (timer === null) {
      timer = setTimeout(() => {
        timer = null;
        lastRun = Date.now();
        fn.apply(this, pendingArgs);
      }, remaining);
    }
  };
}

const handled = [];
const onScroll = throttle((y) => handled.push(y), 100);

// A burst of scroll events in the same tick
onScroll(100); // runs immediately (leading)
onScroll(200); // throttled
onScroll(300); // throttled, but remembered as the latest
console.log('right away:', handled.join(', '));

// About 100 ms later the trailing call runs with the latest value
setTimeout(() => console.log('after the interval:', handled.join(', ')), 200);
// Output:
// right away: 100
// after the interval: 100, 300
```

The trailing call matters: without it, the handler would miss the final scroll position when the user stops. Some UIs want only one of the two edges, which is why library versions take `{ leading, trailing }` options.

</details>

### 4. How do you memoize an expensive function, and when should you not? `Mid`

<details>
<summary>Show answer</summary>

Memoization caches results by input so repeated calls with the same arguments skip the work. It only makes sense for **pure** functions (same input, same output, no side effects) whose computation costs more than the cache lookup.

An unbounded cache is a memory leak, so in long-running apps limit its size. A `Map` remembers insertion order, which makes a small **LRU** (least recently used) cache easy:

```js run
function memoizeLRU(fn, limit = 100) {
  const cache = new Map();
  return (key) => {
    if (cache.has(key)) {
      const value = cache.get(key);
      cache.delete(key); // move to the end: most recently used
      cache.set(key, value);
      return value;
    }
    const value = fn(key);
    cache.set(key, value);
    if (cache.size > limit) cache.delete(cache.keys().next().value); // evict the oldest
    return value;
  };
}

let computations = 0;
const slugify = memoizeLRU((title) => {
  computations++;
  return title.toLowerCase().trim().replace(/[^a-z0-9]+/g, '-');
}, 2);

slugify('Hello World');
slugify('Event Loop');
slugify('Hello World'); // cache hit, now most recently used
slugify('Closures');    // evicts "Event Loop"
slugify('Event Loop');  // computed again, evicts "Hello World"
console.log(slugify('Event Loop'), computations); // → event-loop 4
```

When **not** to memoize: cheap functions (a lookup can cost more than recomputing), functions with side effects or that depend on time or external state, inputs that rarely repeat (the cache only grows), and object arguments that are recreated on every call (a reference-keyed cache never hits). Measure before and after.

</details>

### 5. How do you measure performance in JavaScript and in the browser? `Mid`

<details>
<summary>Show answer</summary>

**In code**: use `performance.now()` (a high-resolution, monotonic clock, unlike `Date.now()`), or `performance.mark()` and `performance.measure()`, which also show up in the DevTools Performance panel.

```js run
performance.mark('parse-start');
const data = JSON.parse(JSON.stringify(Array.from({ length: 10_000 }, (_, i) => ({ i }))));
performance.mark('parse-end');

const { duration } = performance.measure('parse', 'parse-start', 'parse-end');
console.log(data.length, typeof duration, duration >= 0); // → 10000 number true
```

**In the browser**:

- the **DevTools Performance panel** records tasks, layout, paint and long tasks, and shows exactly which functions take time;
- **Lighthouse** gives lab measurements and suggestions;
- the **Core Web Vitals** describe real user experience: **LCP** (Largest Contentful Paint, loading), **INP** (Interaction to Next Paint, responsiveness, which replaced FID in 2024) and **CLS** (Cumulative Layout Shift, visual stability). Collect them from real users with the `web-vitals` library or `PerformanceObserver`, because lab results on a fast laptop differ from a mid-range phone.

In Node, use `--cpu-prof`, the inspector (`node --inspect`) or `perf_hooks`. Whatever the tool, measure first, change one thing, and measure again.

</details>

### 6. How do you keep JavaScript bundles small and load code only when needed? `Mid`

<details>
<summary>Show answer</summary>

- **Code splitting** with dynamic `import()`: split by route and by heavy, rarely used features (editors, charts, admin tools), so the first page only downloads what it needs.
- **Tree shaking**: use ES modules and side-effect-free packages so unused exports are dropped (see [Modules](09-modules.md)).
- **Audit dependencies** with a bundle analyser. Replace heavy libraries with lighter ones or native APIs (`Intl` for dates and numbers, `fetch`, `structuredClone`, `URLSearchParams`).
- **Load scripts without blocking**: `defer`/`type="module"`, and `async` for independent third-party scripts. Load non-critical third-party code (chat widgets, some analytics) after the page is interactive or on interaction.
- **Compress and cache**: serve Brotli or gzip, use content-hashed filenames with long-lived `Cache-Control` headers, and preload only what is truly critical.
- **Avoid shipping work you can do on the server or at build time**, such as rendering static content or formatting data.

```js
// Route-level splitting: each page becomes its own chunk
const routes = {
  '/': () => import('./pages/home.js'),
  '/reports': () => import('./pages/reports.js'), // includes the chart library
};

async function navigate(path) {
  const page = await routes[path]();
  page.render(document.querySelector('#app'));
}
```

</details>

### 7. When should you use a Web Worker? `Mid`

<details>
<summary>Show answer</summary>

A Web Worker runs JavaScript on a **separate thread**, so CPU-heavy work does not block the main thread (input handling, animations, rendering). Use one for work that takes more than a few dozen milliseconds and does not need the DOM: parsing large files, image processing, compression, search indexing, complex calculations.

```js
// main.js
const worker = new Worker(new URL('./stats-worker.js', import.meta.url), { type: 'module' });
worker.postMessage({ numbers: hugeArray });
worker.onmessage = (event) => renderStats(event.data);

// stats-worker.js
self.onmessage = (event) => {
  const { numbers } = event.data;
  const sum = numbers.reduce((a, b) => a + b, 0);
  self.postMessage({ sum, mean: sum / numbers.length });
};
```

Trade-offs to mention:

- workers have **no DOM access**;
- data is **copied** with the structured clone algorithm, which costs time for large payloads; **transfer** `ArrayBuffer`s instead (`postMessage(data, [buffer])`) to move them without copying;
- startup and messaging have overhead, so tiny tasks are not worth it;
- `SharedArrayBuffer` and `Atomics` allow shared memory but require cross-origin isolation headers.

Node has the equivalent `node:worker_threads` module for CPU-bound work in servers.

</details>

---

[&larr; Previous: DOM and Events](13-dom-and-events.md) | [Next: Security &rarr;](15-security.md)
