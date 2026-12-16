# 2. Scope, Hoisting and the TDZ

`var`, `let` and `const`, hoisting, the temporal dead zone and lexical scope. Interviewers use these to check that you can predict what code does before you run it.

[Back to contents](../README.md#contents)

---

### 1. What is the difference between `var`, `let` and `const`? `Junior`

<details>
<summary>Show answer</summary>

| | `var` | `let` | `const` |
| --- | --- | --- | --- |
| Scope | Function | Block | Block |
| Hoisted | Yes, initialized to `undefined` | Yes, but uninitialized (TDZ) | Yes, but uninitialized (TDZ) |
| Redeclare in same scope | Allowed | `SyntaxError` | `SyntaxError` |
| Reassign | Allowed | Allowed | `TypeError` |
| Creates a property on `globalThis` at the top level of a script | Yes | No | No |

```js run
function demo() {
  if (true) {
    var a = 1;
    let b = 2;
  }
  console.log(a);         // → 1
  console.log(typeof b);  // → undefined
}
demo();

const user = { name: 'Ali' };
user.name = 'Sara'; // allowed: const prevents reassignment, not mutation
console.log(user.name); // → Sara
```

`const` makes the **binding** constant, not the value: an object or array declared with `const` can still be mutated. Use `const` by default, `let` when you need to reassign, and avoid `var` in new code.

</details>

### 2. What is hoisting? `Junior`

<details>
<summary>Show answer</summary>

Before any code in a scope runs, the engine processes all declarations in that scope. The effect is that declarations behave as if they were "moved to the top":

- **Function declarations** are hoisted with their body, so you can call them before the line where they appear.
- **`var`** declarations are hoisted and initialized to `undefined`; the assignment stays where it is.
- **`let`, `const` and `class`** declarations are hoisted too, but stay **uninitialized** until their declaration runs. Accessing them earlier throws a `ReferenceError` (the temporal dead zone).
- **Function expressions and arrow functions** follow the rules of the variable they are assigned to.

```js run
console.log(greet('Ali')); // → Hello, Ali
function greet(name) {
  return `Hello, ${name}`;
}

console.log(count); // → undefined
var count = 5;

try {
  sayHi();
} catch (error) {
  console.log(error.name); // → TypeError
}
var sayHi = function () {};
```

The last call fails with a `TypeError` (not a `ReferenceError`) because `sayHi` exists and is `undefined` at that point, and `undefined` is not a function.

</details>

### 3. What is the temporal dead zone (TDZ)? `Mid`

<details>
<summary>Show answer</summary>

The TDZ is the period between entering a scope and the line where a `let`, `const` or `class` binding is declared. The binding exists (it shadows outer variables with the same name) but is not initialized, so **any access throws a `ReferenceError`**.

```js run
const name = 'outer';

function show() {
  try {
    console.log(name); // the inner `name` below is already in scope, but in its TDZ
  } catch (error) {
    console.log(error.name); // → ReferenceError
  }
  const name = 'inner';
  console.log(name); // → inner
}
show();

try {
  typeof notYetDeclared; // even typeof is not safe inside the TDZ
  let notYetDeclared = 1;
} catch (error) {
  console.log(error.message); // → Cannot access 'notYetDeclared' before initialization
}
```

The TDZ is about **time**, not position in the source. A function defined above a `let` can use it, as long as the function is **called** after the declaration has run:

```js run
function read() {
  return value;
}
let value = 42;
console.log(read()); // → 42
```

The TDZ exists to catch bugs where a variable is used before it has a meaningful value, which `var` silently hides as `undefined`.

</details>

### 4. What is lexical scope and the scope chain? `Junior`

<details>
<summary>Show answer</summary>

JavaScript uses **lexical (static) scope**: the variables a function can access are determined by **where the function is written** in the source, not where it is called from.

Each function and block creates a scope. When a variable is referenced, the engine looks in the current scope, then the enclosing one, and so on up to the global scope. That lookup path is the **scope chain**. If the name is not found anywhere, a `ReferenceError` is thrown (in strict mode, or when reading).

```js run
const level = 'global';

function outer() {
  const level = 'outer';
  function inner() {
    return level; // found in outer's scope
  }
  return inner;
}

function caller() {
  const level = 'caller';
  return outer()(); // where inner is called does not matter
}

console.log(caller()); // → outer
```

Lexical scope is what makes closures possible (see [Closures](03-closures.md)). An inner variable with the same name as an outer one **shadows** it inside the inner scope.

</details>

### 5. Why does a `for` loop with `var` and `setTimeout` print the same number every time? `Mid`

<details>
<summary>Show answer</summary>

With `var` there is **one** variable `i` for the whole function. The callbacks run after the loop has finished, so they all read the final value. With `let`, the specification creates a **new binding for every iteration**, so each callback closes over its own copy.

```js run
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log('var', i));
}
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log('let', j));
}
// Output:
// var 3
// var 3
// var 3
// let 0
// let 1
// let 2
```

Before `let` existed, the fix was an IIFE that captured the current value as a parameter: `(function (i) { setTimeout(() => console.log(i)); })(i);`. Today, use `let`.

</details>

### 6. What is the difference between a function declaration and a function expression? `Junior`

<details>
<summary>Show answer</summary>

- A **function declaration** (`function add(a, b) {}`) is a statement. It is hoisted with its body and creates a binding in the enclosing scope.
- A **function expression** (`const add = function (a, b) {}`) or an **arrow function** (`const add = (a, b) => a + b`) is a value assigned to a variable, so it is only usable after the assignment has run.

```js run
console.log(typeof declared);   // → function
console.log(typeof expression); // → undefined

function declared() {}
var expression = function () {};

// A named function expression can refer to itself, but the name
// is only visible inside the function:
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);
};
console.log(factorial(5));  // → 120
console.log(typeof fact);   // → undefined
```

Arrow functions also differ in behaviour: they have no own `this`, `arguments`, `super` or `new.target`, and they cannot be used as constructors.

</details>

### 7. What happens when you assign to a variable that was never declared? `Junior`

<details>
<summary>Show answer</summary>

In **sloppy mode**, assigning to an undeclared name silently creates a property on the global object, an "accidental global". In **strict mode** it throws a `ReferenceError`. ES modules and class bodies are always strict.

```js run
function sloppy() {
  leaked = 'oops';
}
sloppy();
console.log(globalThis.leaked); // → oops

function strict() {
  'use strict';
  try {
    alsoLeaked = 'oops';
  } catch (error) {
    console.log(error.name); // → ReferenceError
  }
}
strict();
```

Accidental globals cause hard-to-find bugs and collisions between scripts. Use modules (strict by default), linting (`no-undef`) and always declare variables with `let` or `const`.

`globalThis` is the standard way to reach the global object in every environment (`window` in browsers, `global` in Node, `self` in workers).

</details>

---

[&larr; Previous: Types and Coercion](01-types-and-coercion.md) | [Next: Closures &rarr;](03-closures.md)
