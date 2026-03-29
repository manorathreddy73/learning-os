# Mistakes & Misconceptions — JavaScript

> Pre-loaded with the most common conceptual traps in JavaScript. Add your own as you encounter them.

---

## Common Pitfalls

### Pitfall 1: `var` in loops — the shared variable trap

**The trap:** Using `var` in a `for` loop with async callbacks (setTimeout, event listeners, Promises) and expecting each iteration to capture its own value.

**The fix:** Use `let` instead. `let` is block-scoped — each iteration gets its own binding.

```javascript
// Wrong
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// Output: 3, 3, 3

// Right
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// Output: 0, 1, 2
```

**Why:** `var` is function-scoped — all iterations share the same `i`. By the time the callbacks run, the loop is done and `i` is 3. `let` creates a new binding per iteration.

---

### Pitfall 2: `this` inside regular function callbacks

**The trap:** Using a regular function as a method callback and being surprised that `this` is wrong.

**The fix:** Use an arrow function, which inherits `this` from the enclosing scope.

```javascript
// Wrong
const obj = {
  count: 0,
  start() {
    setInterval(function() {
      this.count++;  // 'this' is window/undefined, not obj
    }, 1000);
  }
};

// Right
const obj = {
  count: 0,
  start() {
    setInterval(() => {
      this.count++;  // arrow function inherits 'this' from start()
    }, 1000);
  }
};
```

---

### Pitfall 3: `fetch()` doesn't throw on HTTP errors

**The trap:** Assuming `fetch()` throws (or goes to `.catch`) when the server returns 404 or 500.

**The fix:** Always check `response.ok` or `response.status` manually.

```javascript
// Wrong — won't catch 404 or 500
try {
  const res = await fetch('/api/user/999');
  const data = await res.json();  // this runs even on 404!
} catch (e) {
  // only catches network failures, not HTTP errors
}

// Right
const res = await fetch('/api/user/999');
if (!res.ok) {
  throw new Error(`HTTP error: ${res.status}`);
}
const data = await res.json();
```

`fetch()` only rejects on a network failure (DNS failure, no connection). HTTP error codes like 404 and 500 resolve successfully. `response.ok` is true for 200–299.

---

### Pitfall 4: `==` vs `===`

**The trap:** Using `==` (loose equality) and getting unexpected type coercions.

**The fix:** Always use `===` (strict equality) unless you have a specific reason not to.

```javascript
0 == '0'     // true  ← type coercion
0 === '0'    // false ← different types

null == undefined   // true  ← special case
null === undefined  // false

'' == false   // true  ← coercion
'' === false  // false

// Avoid the entire class of bugs: always use ===
```

---

### Pitfall 5: Mutating an array/object while iterating it

**The trap:** Using `forEach` or `for...of` and modifying the original array inside the loop in a way that affects subsequent iterations.

**The fix:** Work on a copy, or use `filter`/`map`/`reduce` which create new arrays.

```javascript
// Potentially surprising
const arr = [1, 2, 3, 4, 5];
arr.forEach((item, i) => {
  if (item % 2 === 0) arr.splice(i, 1);  // modifying while iterating — skips elements
});

// Safe
const result = arr.filter(item => item % 2 !== 0);
```

---

### Pitfall 6: `async` functions always return a Promise

**The trap:** Calling an `async` function and trying to use its return value directly as if it's synchronous.

**The fix:** Always `await` an async function's return value, or handle it with `.then()`.

```javascript
async function getUser() {
  return { name: 'Alice' };
}

// Wrong
const user = getUser();
console.log(user.name);  // undefined — user is a Promise, not the object

// Right
const user = await getUser();
console.log(user.name);  // 'Alice'
```

---

### Pitfall 7: `NodeList` is not an Array

**The trap:** Using `document.querySelectorAll()` and trying to call array methods on the result.

**The fix:** Convert to an array with `Array.from()` or spread syntax.

```javascript
const items = document.querySelectorAll('.item');

items.map(i => i.classList.add('active'));   // TypeError: items.map is not a function

// Fix
Array.from(items).map(i => i.classList.add('active'));
// or
[...items].forEach(i => i.classList.add('active'));
```

---

### Pitfall 8: `async`/`await` without try/catch swallows errors

**The trap:** Writing `await` expressions without a try/catch and having rejected Promises disappear silently (or cause "UnhandledPromiseRejection" warnings).

**The fix:** Wrap `await` calls in try/catch, or attach a `.catch()` to the Promise chain.

```javascript
// Wrong — if fetchData() rejects, the error is silently lost
async function load() {
  const data = await fetchData();
  display(data);
}

// Right
async function load() {
  try {
    const data = await fetchData();
    display(data);
  } catch (err) {
    console.error('Failed to load:', err);
  }
}
```

---

## Misconceptions Log

### Misconception #1
**What I thought:** `async`/`await` makes code run in parallel

**What's actually true:** `async`/`await` makes async code look synchronous, but each `await` pauses execution until that one Promise resolves. To run things in parallel, use `Promise.all()`.

```javascript
// Sequential — one after the other
const user    = await fetchUser(id);
const orders  = await fetchOrders(id);  // waits for fetchUser to finish first

// Parallel — both start at the same time
const [user, orders] = await Promise.all([fetchUser(id), fetchOrders(id)]);
```

**Related file:** `04-async-javascript.md`

---

### Misconception #2
**What I thought:** Arrow functions and regular functions are interchangeable

**What's actually true:** They differ in `this` binding, `arguments` object, and they can't be used as constructors. Arrow functions are NOT just a shorter syntax for regular functions.

```javascript
// Arrow functions don't have 'arguments'
const fn = (...args) => args;  // use rest params instead

// Arrow functions can't be constructors
const Foo = () => {};
new Foo();  // TypeError: Foo is not a constructor
```

**Related file:** `06-es6-modern-js.md`, `07-advanced-concepts.md`

---

## Debugging Checklist

When JavaScript isn't doing what you expect:

- [ ] Open DevTools console — is there an error message?
- [ ] Check variable types with `typeof` or `console.log`
- [ ] Is `this` what you think it is? Add `console.log(this)` to verify
- [ ] Is the event listener actually attached? Add a breakpoint or `console.log` inside the handler
- [ ] Is the Promise settling? Add `.then(console.log).catch(console.error)` temporarily
- [ ] Are you awaiting all async calls? Missing `await` is a very common bug
- [ ] Is the DOM ready? Code running before DOM is loaded won't find elements

---

## Mistakes by Category

### Syntax / Surface-Level
- Forgetting parentheses when calling a function: `fn` vs `fn()`
- Using `=` instead of `===` in conditions
- Missing `await` before an async function call

### Conceptual / Deep
- `var` closure capture in loops
- `this` context in callbacks
- `fetch()` not throwing on HTTP errors
- Async functions being sequential by default

### Application / Real-World
- Using `innerHTML` with user input (XSS vulnerability)
- Not handling Promise rejections
- Modifying the DOM from a loop without batching (causes layout thrashing)

---

*Last updated: 2026-03-29*
