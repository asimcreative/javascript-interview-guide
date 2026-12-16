# 5. Prototypes and Classes

The prototype chain, `prototype` vs `__proto__`, what `new` does, what classes add on top of prototypes, private fields, static blocks, `instanceof`, and composition vs inheritance.

[Back to contents](../README.md#contents)

---

### 1. What is the prototype chain? `Junior`

<details>
<summary>Show answer</summary>

Every object has an internal link, `[[Prototype]]`, to another object or to `null`. When you read a property that the object does not have, the engine follows that link and looks in the prototype, then the prototype's prototype, and so on until it finds the property or reaches `null`. That sequence is the **prototype chain**.

```js run
const animal = {
  eats: true,
  describe() {
    return `${this.name} eats: ${this.eats}`;
  },
};

const rabbit = Object.create(animal); // rabbit's prototype is animal
rabbit.name = 'Rabbit';

console.log(rabbit.describe());                       // → Rabbit eats: true
console.log(Object.hasOwn(rabbit, 'eats'));            // → false
console.log(Object.getPrototypeOf(rabbit) === animal); // → true
console.log(Object.getPrototypeOf(Object.prototype));  // → null
```

Key points: reads walk the chain, but **writes** (`rabbit.eats = false`) create an own property on the object itself (unless the prototype defines a setter or a non-writable property). Methods on a prototype are shared by every object that inherits from it, which is how built-ins like `Array.prototype.map` work.

</details>

### 2. What is the difference between `prototype`, `__proto__` and `Object.getPrototypeOf`? `Mid`

<details>
<summary>Show answer</summary>

- **`Fn.prototype`** is a regular property that exists on constructor functions and classes. It is the object that will become the `[[Prototype]]` of instances created with `new Fn()`.
- **`obj.__proto__`** is a legacy accessor (defined on `Object.prototype`) that reads or writes an object's `[[Prototype]]`. It is kept for compatibility; avoid it in new code.
- **`Object.getPrototypeOf(obj)`** and **`Object.setPrototypeOf(obj, proto)`** are the standard way to read and change `[[Prototype]]`. `Object.create(proto)` creates an object with a given prototype.

```js run
class User {}
const user = new User();

console.log(Object.getPrototypeOf(user) === User.prototype); // → true
console.log(user.__proto__ === User.prototype);              // → true
console.log(typeof user.prototype);                          // → undefined
console.log(User.prototype.constructor === User);            // → true

const bare = Object.create(null); // no prototype at all
console.log(bare.__proto__);      // → undefined
```

Changing an existing object's prototype with `setPrototypeOf` is slow in modern engines (it invalidates optimizations), so set the prototype when the object is created.

</details>

### 3. What does the `new` operator do? `Mid`

<details>
<summary>Show answer</summary>

`new Fn(...args)` roughly does four things:

1. Creates a new empty object.
2. Sets its `[[Prototype]]` to `Fn.prototype`.
3. Calls `Fn` with `this` bound to the new object.
4. Returns the new object, **unless** `Fn` explicitly returns another object, in which case that object is returned instead.

A simplified implementation:

```js run
function myNew(Constructor, ...args) {
  const obj = Object.create(Constructor.prototype);
  const result = Constructor.apply(obj, args);
  return result !== null && (typeof result === 'object' || typeof result === 'function') ? result : obj;
}

function Point(x, y) {
  this.x = x;
  this.y = y;
}
Point.prototype.toString = function () {
  return `(${this.x}, ${this.y})`;
};

const p = myNew(Point, 1, 2);
console.log(String(p));          // → (1, 2)
console.log(p instanceof Point); // → true
```

This works for plain constructor functions only. Classes cannot be called without `new` (`Constructor.apply` would throw), which is one of the ways classes are more than syntax sugar.

</details>

### 4. Are JavaScript classes just syntactic sugar over prototypes? `Mid`

<details>
<summary>Show answer</summary>

Mostly, but not entirely. A class still creates a constructor function and puts methods on its `prototype`, and inheritance still uses the prototype chain. But classes behave differently from hand-written constructor functions in several ways:

- Calling a class without `new` throws a `TypeError`.
- Class bodies are always **strict mode**.
- Class declarations are in the **TDZ** until evaluated (no hoisted usage like function declarations).
- Methods are **non-enumerable**, so they do not show up in `for...in`.
- In a derived class, `this` does not exist until `super()` is called, because the **parent** constructor creates the object. This is what allows extending built-ins such as `Array`, `Error` and `Map` correctly.
- Classes support features with no ES5 equivalent: **private fields and methods** (`#x`), **static blocks**, and `super` method calls bound through the method's home object.

```js run
class Animal {
  speak() {
    return 'generic sound';
  }
}
class Dog extends Animal {
  speak() {
    return `${super.speak()} → woof`;
  }
}

console.log(typeof Animal);              // → function
console.log(new Dog().speak());          // → generic sound → woof
console.log(Object.keys(Animal.prototype)); // → []

try {
  Animal();
} catch (error) {
  console.log(error.name); // → TypeError
}
```

</details>

### 5. How do private class fields (`#field`) differ from closures and the underscore convention? `Mid`

<details>
<summary>Show answer</summary>

- **`_name` convention**: just a naming hint. The property is public, enumerable and can be changed by anyone.
- **Closures**: truly private, but each instance needs its own copy of every function that accesses the state.
- **Private fields and methods (`#name`)**: truly private, enforced by the language. They are not properties at all: not visible through `Object.keys`, `JSON.stringify`, proxies or reflection. Accessing them from outside the class body is a **syntax error**. Methods stay on the prototype.

```js run
class BankAccount {
  #balance = 0;

  deposit(amount) {
    if (amount <= 0) throw new RangeError('Amount must be positive');
    this.#balance += amount;
    return this;
  }

  get balance() {
    return this.#balance;
  }

  static isAccount(value) {
    return #balance in value; // ergonomic brand check (ES2022)
  }
}

const account = new BankAccount().deposit(500);
console.log(account.balance);                 // → 500
console.log(Object.keys(account));            // → []
console.log(JSON.stringify(account));         // → {}
console.log(BankAccount.isAccount(account));  // → true
console.log(BankAccount.isAccount({}));       // → false
```

Private names are scoped to the class body, so a subclass cannot access its parent's `#balance`. Private fields are also invisible to `structuredClone` and `JSON.stringify`, so plan serialization explicitly.

</details>

### 6. What do `static` members and static initialization blocks do? `Mid`

<details>
<summary>Show answer</summary>

`static` members belong to the **class itself**, not to instances. They are useful for factory methods, constants, caches and utilities related to the class. Static members are inherited by subclasses (through the constructor's prototype chain), and inside a static method `this` refers to the class it was called on.

A **static initialization block** (`static { ... }`, ES2022) runs once when the class is evaluated. It can contain statements such as `try/catch` and can access private names, which a single-expression static field cannot do conveniently.

```js run
class Config {
  static #defaults = { retries: 3 };
  static values;

  static {
    const fromEnv = { timeout: 5000 };
    this.values = { ...Config.#defaults, ...fromEnv };
  }

  static create() {
    return new this(); // `this` is the class the method was called on
  }
}

class AppConfig extends Config {}

console.log(Config.values.retries, Config.values.timeout); // → 3 5000
console.log(AppConfig.create() instanceof AppConfig);       // → true
console.log('values' in new Config());                      // → false
```

</details>

### 7. How does `instanceof` work, and when can it give the wrong answer? `Mid`

<details>
<summary>Show answer</summary>

`obj instanceof C` checks whether `C.prototype` appears anywhere in `obj`'s prototype chain. (A class can customize this with a static `Symbol.hasInstance` method.)

It can mislead you because:

- **Prototypes can change**: `Object.setPrototypeOf` or reassigning `C.prototype` changes the result.
- **Different realms**: an array from an iframe, a `vm` context or a worker has a different `Array.prototype`, so `instanceof Array` is `false`. Use `Array.isArray`.
- **Objects without a prototype** (`Object.create(null)`) are not `instanceof Object`.
- **Primitives** are never instances: `'text' instanceof String` is `false`.

```js run
class Shape {}
class Circle extends Shape {}
const c = new Circle();

console.log(c instanceof Circle, c instanceof Shape); // → true true
console.log(Object.create(null) instanceof Object);  // → false
console.log('text' instanceof String);               // → false

class Even {
  static [Symbol.hasInstance](n) {
    return Number.isInteger(n) && n % 2 === 0;
  }
}
console.log(4 instanceof Even); // → true
```

For data crossing boundaries (JSON, messages, other realms), prefer checking shape or using dedicated checks (`Array.isArray`, or `#field in obj` brand checks for your own classes).

</details>

### 8. When should you prefer composition over inheritance in JavaScript? `Senior`

<details>
<summary>Show answer</summary>

**Inheritance** (`extends`) expresses an "is-a" relationship and shares behaviour through a hierarchy. It works well for shallow, stable hierarchies, such as custom error classes or extending a framework base class.

**Composition** builds objects from smaller pieces ("has-a" or "can-do"). Prefer it when:

- behaviour needs to be combined in different ways (a flying, swimming duck and a swimming, non-flying fish);
- the hierarchy would get deep, making changes to a base class risky (the fragile base class problem);
- you want to swap a dependency in tests.

```js run
const canFly = (state) => ({ fly: () => `${state.name} flies` });
const canSwim = (state) => ({ swim: () => `${state.name} swims` });

function createDuck(name) {
  const state = { name };
  return { ...canFly(state), ...canSwim(state) };
}
function createFish(name) {
  const state = { name };
  return { ...canSwim(state) };
}

const duck = createDuck('Duck');
console.log(duck.fly(), '/', duck.swim()); // → Duck flies / Duck swims
console.log('fly' in createFish('Nemo'));  // → false
```

In class-based code, composition usually means passing collaborators into the constructor (`new OrderService(paymentGateway, mailer)`) instead of inheriting from them. A good interview answer is not "never inherit" but "inherit for genuine is-a relationships, compose for everything else".

</details>

---

[&larr; Previous: The `this` Keyword](04-this-keyword.md) | [Next: The Event Loop &rarr;](06-event-loop.md)
