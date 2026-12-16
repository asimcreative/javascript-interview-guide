# 8. Error Handling

`try`/`catch`/`finally` semantics, built-in error types, custom errors, `error.cause`, errors in asynchronous code and global handlers.

[Back to contents](../README.md#contents)

---

### 1. How do `try`, `catch` and `finally` work, and what happens if `finally` returns? `Mid`

<details>
<summary>Show answer</summary>

- `try` runs a block; if anything in it throws, control jumps to `catch`.
- `catch (error)` receives the thrown value. The binding is optional since ES2019: `catch { ... }`.
- `finally` **always** runs, whether the `try` completed normally, threw, or executed `return`, `break` or `continue`. It is meant for cleanup (closing files, releasing locks, hiding spinners).

A `return` (or `throw`) inside `finally` **overrides** whatever the `try` or `catch` produced, including swallowing an exception. That is almost always a bug.

```js run
function order() {
  const steps = [];
  try {
    steps.push('try');
    return steps; // the value to return is decided here...
  } finally {
    steps.push('finally'); // ...but finally still runs before the function exits
  }
}
console.log(order().join(' → ')); // → try → finally

function overrides() {
  try {
    throw new Error('lost');
  } finally {
    return 'finally wins'; // the error is silently discarded
  }
}
console.log(overrides()); // → finally wins
```

Note that `try/catch` only catches errors thrown **synchronously** inside the block, or rejections of promises you `await` inside it. It cannot catch an error thrown later in a timer callback.

</details>

### 2. What built-in error types does JavaScript have? `Junior`

<details>
<summary>Show answer</summary>

All built-in errors inherit from `Error`, which has `name`, `message`, an optional `cause` and, in all major engines, a non-standard but universal `stack`.

| Type | Thrown when |
| --- | --- |
| `TypeError` | A value is not of the expected type: calling a non-function, reading a property of `undefined`, assigning to a constant |
| `ReferenceError` | Reading an undeclared variable, or a `let`/`const` in its TDZ |
| `RangeError` | A number is outside an allowed range: `new Array(-1)`, `(1).toFixed(101)`, too much recursion |
| `SyntaxError` | Invalid code in `eval`/`new Function`, or invalid input to `JSON.parse` |
| `URIError` | Malformed input to `decodeURIComponent` and friends |
| `AggregateError` | Several errors at once, for example from `Promise.any` |
| `EvalError` | Not thrown by modern engines, kept for compatibility |

```js run
const attempts = [
  () => null.length,
  () => undeclaredVariable,
  () => new Array(-1),
  () => JSON.parse('{bad json}'),
  () => decodeURIComponent('%'),
];

for (const attempt of attempts) {
  try {
    attempt();
  } catch (error) {
    console.log(error.name);
  }
}
// Output:
// TypeError
// ReferenceError
// RangeError
// SyntaxError
// URIError
```

Use `instanceof` (or `error.name`) to tell them apart, and throw the most specific built-in type that fits when validating arguments (`TypeError` for wrong types, `RangeError` for out-of-range values).

</details>

### 3. How do you create a custom error class? `Mid`

<details>
<summary>Show answer</summary>

Extend `Error`, call `super(message, options)`, and set `name` so logs and `toString()` show the right type. Add any extra fields your error handling needs (a status code, the invalid field, a retry hint).

```js run
class ValidationError extends Error {
  constructor(field, message, options) {
    super(message, options);
    this.name = 'ValidationError';
    this.field = field;
  }
}

class NotFoundError extends Error {
  name = 'NotFoundError'; // a class field works too
  status = 404;
}

function handle(error) {
  if (error instanceof ValidationError) return `400 ${error.field}: ${error.message}`;
  if (error instanceof NotFoundError) return `${error.status} ${error.message}`;
  return '500 Internal error';
}

console.log(handle(new ValidationError('email', 'Email is invalid'))); // → 400 email: Email is invalid
console.log(handle(new NotFoundError('Order 42 not found')));         // → 404 Order 42 not found
console.log(handle(new Error('unexpected')));                          // → 500 Internal error
console.log(String(new ValidationError('age', 'Too young')));          // → ValidationError: Too young
console.log(new NotFoundError('x') instanceof Error);                  // → true
```

Because classes extend built-ins properly, `instanceof` and the `stack` work without the workarounds (`Object.setPrototypeOf(this, ...)`) needed with old transpilers.

</details>

### 4. What is `error.cause`, and why should you use it? `Mid`

<details>
<summary>Show answer</summary>

`cause` (ES2022) lets you **wrap** a low-level error in a higher-level one without losing the original. Pass it as the second argument: `new Error(message, { cause })`. Logging tools and Node's error printing display the chain.

```js run
function parseConfig(text) {
  try {
    return JSON.parse(text);
  } catch (error) {
    throw new Error('Config file is not valid JSON', { cause: error });
  }
}

try {
  parseConfig('{ invalid }');
} catch (error) {
  console.log(error.message);             // → Config file is not valid JSON
  console.log(error.cause.name);          // → SyntaxError
  console.log(error.cause instanceof Error); // → true
}
```

This gives callers a meaningful message for their level of abstraction ("could not load config") while keeping the technical details ("unexpected token at position 2") for debugging. Before `cause` existed, people either rethrew the raw low-level error or lost it.

</details>

### 5. How do you handle errors in asynchronous code? `Mid`

<details>
<summary>Show answer</summary>

- **Promises**: errors become **rejections**. Handle them with `.catch()` or with `try/catch` around `await`.
- **Callbacks** (timers, event listeners, Node-style callbacks): an error thrown inside the callback happens later, on a fresh call stack, so an outer `try/catch` cannot see it. Handle it inside the callback, or convert the API to promises.
- **Global safety nets** for logging and crash reporting: `window.addEventListener('error' | 'unhandledrejection', ...)` in browsers, `process.on('uncaughtException' | 'unhandledRejection', ...)` in Node. After an uncaught exception in Node, the process state is unknown: log and exit, and let a process manager restart it.

```js run
async function fetchUser(id) {
  if (id <= 0) throw new RangeError('id must be positive');
  return { id };
}

async function main() {
  try {
    await fetchUser(-1);
  } catch (error) {
    console.log('awaited:', error.name); // → awaited: RangeError
  }

  try {
    setTimeout(() => {
      try {
        throw new Error('inside timer');
      } catch (error) {
        console.log('caught inside the callback:', error.message); // → caught inside the callback: inside timer
      }
    }, 0);
  } catch {
    console.log('never printed: the outer try finished long ago');
  }
}
main();
```

In UI code, also decide **what the user sees**: show a recoverable message, keep the form data, offer a retry. Catching an error just to `console.log` it and continue in a broken state is worse than letting it surface.

</details>

### 6. Why should you throw `Error` objects instead of strings or plain objects? `Junior`

<details>
<summary>Show answer</summary>

JavaScript lets you `throw` any value, but only `Error` objects carry a **stack trace**, a standard `name`/`message` shape, `cause`, and work with `instanceof` checks, error-reporting services and debugger "pause on exceptions" features.

```js run
try {
  throw 'something went wrong';
} catch (error) {
  console.log(typeof error, error.stack); // → string undefined
}

try {
  throw new Error('something went wrong');
} catch (error) {
  console.log(error.stack.split('\n')[0]); // → Error: something went wrong
}
```

Because any value can be thrown (including by third-party code), robust handlers should not assume `error.message` exists. A defensive pattern is `const message = error instanceof Error ? error.message : String(error);`. TypeScript reflects this by typing `catch` variables as `unknown` under strict settings.

</details>

---

[&larr; Previous: Promises and Async/Await](07-promises-async-await.md) | [Next: Modules &rarr;](09-modules.md)
