# 1. Types and Coercion

Primitive types, `typeof`, equality, implicit conversion and number precision: the questions that test whether you really know how JavaScript values behave.

[Back to contents](../README.md#contents)

---

### 1. What are the primitive types in JavaScript? `Junior`

<details>
<summary>Show answer</summary>

There are **seven primitive types**: `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol` and `null`. Everything else (plain objects, arrays, functions, dates, maps...) is an **object**.

Primitives are immutable and compared by value. Objects are compared by reference.

```js run
console.log(typeof 'hi');        // → string
console.log(typeof 42);          // → number
console.log(typeof 42n);         // → bigint
console.log(typeof true);        // → boolean
console.log(typeof undefined);   // → undefined
console.log(typeof Symbol('id')); // → symbol
console.log(typeof null);        // → object
console.log(typeof {});          // → object
console.log(typeof (() => {}));  // → function
```

`null` and `undefined` both mean "no value", by convention with a different intent: `undefined` is what the language gives you for a missing value (an unassigned variable, a missing property or argument), while `null` is an explicit "empty" that a program sets on purpose.

When you call a method on a primitive (`'hi'.toUpperCase()`), the engine temporarily wraps it in its object wrapper (`String`), which is why primitives appear to have methods.

</details>

### 2. Why does `typeof null` return `"object"`? `Junior`

<details>
<summary>Show answer</summary>

It is a bug from the first implementation of JavaScript that can never be fixed without breaking the web. Values were stored with a type tag, the tag for objects was `0`, and `null` was represented as the null pointer (all zeros), so `typeof` reported it as an object.

To check for `null`, compare directly. To check for "a real object", exclude `null` explicitly:

```js run
const value = null;
console.log(value === null);                              // → true
console.log(typeof value === 'object' && value !== null); // → false
console.log(Array.isArray([]));                           // → true
```

Note also that `typeof` returns `"function"` for functions even though functions are objects, and `Array.isArray` is the reliable way to detect arrays (`typeof []` is `"object"`).

</details>

### 3. What is the difference between `==` and `===`? `Junior`

<details>
<summary>Show answer</summary>

`===` (strict equality) compares **without type conversion**: different types are never equal. `==` (loose equality) first **coerces** the operands to a common type following the IsLooselyEqual algorithm, which produces surprising results.

```js run
console.log(0 == '');            // → true
console.log(0 == '0');           // → true
console.log('' == '0');          // → false
console.log(null == undefined);  // → true
console.log(null == 0);          // → false
console.log([1] == 1);           // → true
console.log(NaN == NaN);         // → false
console.log(0 === '');           // → false
```

The rules in short: `null` and `undefined` are only loosely equal to each other; booleans are converted to numbers; strings compared with numbers become numbers; objects are converted to primitives (via `valueOf`/`toString`).

Use `===` by default. The one common, deliberate use of `==` is `value == null`, which matches both `null` and `undefined`.

`Object.is` is a third comparison: like `===`, except that `Object.is(NaN, NaN)` is `true` and `Object.is(0, -0)` is `false`.

</details>

### 4. How does implicit type coercion work with `+`, `-` and other operators? `Mid`

<details>
<summary>Show answer</summary>

Operators convert their operands with internal operations such as `ToPrimitive`, `ToNumber` and `ToString`:

- **`+`** first converts both operands to primitives. If **either** is a string, it concatenates; otherwise it adds numerically.
- **`-`, `*`, `/`, `%`** always convert to numbers.
- **Unary `+`** converts to a number.
- Objects become primitives via `Symbol.toPrimitive`, then `valueOf`, then `toString`. An array's `toString` joins its elements, and a plain object becomes `"[object Object]"`.

```js run
console.log(1 + '2');       // → 12
console.log('3' - 1);       // → 2
console.log('3' * '4');     // → 12
console.log(+'');           // → 0
console.log(+' 42 ');       // → 42
console.log(+'4px');        // → NaN
console.log(JSON.stringify([] + [])); // → ""
console.log([] + {});       // → [object Object]
console.log([1, 2] + [3]);  // → 1,23
console.log(true + 1);      // → 2
console.log(null + 1);      // → 1
console.log(undefined + 1); // → NaN
```

You can control the conversion of your own objects with `Symbol.toPrimitive`:

```js run
const price = {
  amount: 9.5,
  [Symbol.toPrimitive](hint) {
    return hint === 'number' ? this.amount : `$${this.amount.toFixed(2)}`;
  },
};
console.log(+price);     // → 9.5
console.log(`${price}`); // → $9.50
```

In real code, prefer explicit conversion (`Number(x)`, `String(x)`, `Number.parseInt(x, 10)`) so the intent is obvious.

</details>

### 5. What are truthy and falsy values? `Junior`

<details>
<summary>Show answer</summary>

When a value is used in a boolean context (`if`, `&&`, `||`, `!`, the ternary operator), it is converted with `ToBoolean`. Only a short list of values is **falsy**:

`false`, `0`, `-0`, `0n`, `''` (empty string), `null`, `undefined` and `NaN`.

Everything else is **truthy**, including some values that surprise people:

```js run
console.log(Boolean('0'));       // → true
console.log(Boolean('false'));   // → true
console.log(Boolean([]));        // → true
console.log(Boolean({}));        // → true
console.log(Boolean(' '));       // → true
console.log(Boolean(0n));        // → false
console.log(Boolean(NaN));       // → false
```

A common bug is `if (items.length)` working while `if (items)` does not (an empty array is truthy), or `if (count)` skipping a legitimate `0`. When `0` or `''` are valid values, check for what you mean: `count !== undefined`, `value != null` or use `??`.

(In browsers, the legacy `document.all` object is also falsy, as a web-compatibility exception.)

</details>

### 6. What is `NaN` and how do you check for it? `Junior`

<details>
<summary>Show answer</summary>

`NaN` ("Not a Number") is a value of type `number` that represents the result of an invalid numeric operation, such as `Number('abc')` or `0 / 0`. It is the only value in JavaScript that is **not equal to itself**.

```js run
console.log(typeof NaN);            // → number
console.log(NaN === NaN);           // → false
console.log(Number.isNaN(NaN));     // → true
console.log(Number.isNaN('abc'));   // → false
console.log(isNaN('abc'));          // → true
console.log(Object.is(NaN, NaN));   // → true
console.log([NaN].includes(NaN));   // → true
console.log([NaN].indexOf(NaN));    // → -1
```

Use **`Number.isNaN`**. The older global `isNaN` converts its argument to a number first, so `isNaN('abc')` is `true` even though `'abc'` is a string, not `NaN`.

`includes` finds `NaN` because it uses the SameValueZero comparison, while `indexOf` uses `===`.

</details>

### 7. Why is `0.1 + 0.2 !== 0.3`, and how do you handle money and large integers? `Mid`

<details>
<summary>Show answer</summary>

JavaScript numbers are 64-bit IEEE 754 floating-point values. Many decimal fractions, including `0.1` and `0.2`, have no exact binary representation, so tiny rounding errors appear.

```js run
console.log(0.1 + 0.2);                     // → 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);             // → false
console.log(Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON); // → true
console.log((0.1 + 0.2).toFixed(2));        // → 0.30
console.log(Number.MAX_SAFE_INTEGER);       // → 9007199254740991
console.log(2 ** 53 === 2 ** 53 + 1);       // → true
console.log(2n ** 53n + 1n);                // → 9007199254740993n
```

Practical rules:

- **Money:** store and calculate in the smallest unit as integers (cents, paisa), and format only for display, for example with `Intl.NumberFormat`. For complex decimal arithmetic use a decimal library.
- **Comparisons of computed floats:** compare with a tolerance instead of `===`. `Number.EPSILON` only works as a tolerance for values around 1; scale it for larger numbers.
- **Integers beyond 2^53 - 1** (database IDs, nanosecond timestamps): use `BigInt`, or keep them as strings. `JSON.parse` silently loses precision on such numbers unless a reviver reads the original text (see [ES2026 at a glance](16-modern-features.md#es2026-at-a-glance)).
- `BigInt` and `number` cannot be mixed in arithmetic (`1n + 1` throws a `TypeError`); convert explicitly.

</details>

### 8. What is the difference between `??`, `||` and `?.`? `Junior`

<details>
<summary>Show answer</summary>

- **`a || b`** returns `b` when `a` is **falsy** (`0`, `''`, `false`, `null`, `undefined`, `NaN`...).
- **`a ?? b`** (nullish coalescing) returns `b` only when `a` is **`null` or `undefined`**. Use it for defaults where `0`, `''` or `false` are valid values.
- **`a?.b`** (optional chaining) short-circuits to `undefined` instead of throwing when `a` is `null` or `undefined`. It also works for calls (`fn?.()`) and computed access (`obj?.[key]`).

```js run
const settings = { volume: 0, theme: '', user: null };

console.log(settings.volume || 50);       // → 50
console.log(settings.volume ?? 50);       // → 0
console.log(JSON.stringify(settings.theme ?? 'dark')); // → ""
console.log(settings.user?.name);         // → undefined
console.log(settings.user?.name ?? 'Guest'); // → Guest
console.log(settings.onSave?.());         // → undefined

settings.retries ??= 3; // assign only if null or undefined
settings.volume ||= 10; // assign if falsy
console.log(settings.retries, settings.volume); // → 3 10
```

`??` cannot be mixed with `||` or `&&` without parentheses (`a || b ?? c` is a syntax error), which forces you to state the precedence you mean.

Do not overuse `?.`: if a value should always exist, a crash with a clear error is better than an `undefined` that silently travels through your program.

</details>

---

[Back to contents](../README.md#contents) | [Next: Scope, Hoisting and the TDZ &rarr;](02-scope-hoisting-tdz.md)
