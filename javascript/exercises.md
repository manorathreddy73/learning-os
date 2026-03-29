# Exercises — JavaScript

> Active recall questions to strengthen understanding. Attempt each answer before expanding.

---

## How to Use This File

1. Read the question
2. Write your answer mentally (or on paper) before expanding
3. Check against the answer
4. Mark your confidence level

---

## Events

### Q1: What is the difference between `event.target` and `event.currentTarget`?
**Difficulty**: 🟡 Medium

<details>
<summary>✅ Answer</summary>

`event.target` is the element that **actually triggered** the event — the deepest element clicked.

`event.currentTarget` is the element that has the **event listener attached** to it.

```javascript
document.getElementById('container').addEventListener('click', function(e) {
  console.log(e.target);         // The specific button/span/div that was clicked
  console.log(e.currentTarget);  // Always the #container element
});
```

They're the same only when you click directly on the element with the listener. They differ during **event bubbling** — when a child element triggers the event.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q2: What does `event.preventDefault()` do, and when should you use it?
**Difficulty**: 🟢 Easy

<details>
<summary>✅ Answer</summary>

`event.preventDefault()` stops the browser's **default behavior** for that event. It does NOT stop the event from bubbling.

Common uses:
```javascript
// Stop a form from submitting and reloading the page
form.addEventListener('submit', function(e) {
  e.preventDefault();
  // Handle form data with JavaScript instead
});

// Stop a link from navigating
link.addEventListener('click', function(e) {
  e.preventDefault();
  // Do something else
});

// Stop right-click menu
document.addEventListener('contextmenu', function(e) {
  e.preventDefault();
});
```

Use it when you want to handle the action yourself in JavaScript instead of letting the browser do it.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q3: What is event delegation, and why is it useful?
**Difficulty**: 🟡 Medium

<details>
<summary>✅ Answer</summary>

Event delegation is attaching **one event listener to a parent** to handle events from many child elements, rather than attaching individual listeners to each child.

```javascript
// Without delegation — one listener per button (bad for 100 buttons)
document.querySelectorAll('.btn').forEach(btn => {
  btn.addEventListener('click', handleClick);
});

// With delegation — one listener on the container
document.getElementById('button-container').addEventListener('click', function(e) {
  if (e.target.classList.contains('btn')) {
    handleClick(e);
  }
});
```

**Why useful:**
1. Works for dynamically added elements (the parent listener catches future children too)
2. Uses far less memory than attaching individual listeners
3. Simpler cleanup — remove one listener instead of many

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## Async JavaScript

### Q4: What are the three states of a Promise, and can a Promise move backwards between states?
**Difficulty**: 🟢 Easy

<details>
<summary>✅ Answer</summary>

The three states are:
- **Pending**: Initial state — the async operation hasn't completed yet
- **Fulfilled**: The operation completed successfully — `.then()` runs
- **Rejected**: The operation failed — `.catch()` runs

**No, a Promise cannot move backwards.** Once it transitions from pending to fulfilled or rejected, it's permanently in that state. This is called being "settled."

```javascript
const p = new Promise((resolve, reject) => {
  // starts as 'pending'
  resolve('done');  // now 'fulfilled' — permanently
  reject('fail');   // this line is ignored — already settled
});
```

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q5: What is the difference between `Promise.all` and `Promise.allSettled`?
**Difficulty**: 🟡 Medium

<details>
<summary>✅ Answer</summary>

Both run multiple promises in parallel. The difference is in failure behavior:

**`Promise.all`** — fails fast. If ANY promise rejects, the whole thing rejects immediately:
```javascript
const results = await Promise.all([fetchUser(), fetchOrders(), fetchProfile()]);
// If fetchOrders() fails, results is never returned — goes to catch
```

**`Promise.allSettled`** — waits for ALL promises regardless of success/failure:
```javascript
const results = await Promise.allSettled([fetchUser(), fetchOrders(), fetchProfile()]);
// results is always an array, one entry per promise:
// [{ status: 'fulfilled', value: ... }, { status: 'rejected', reason: ... }, ...]
```

Use `Promise.all` when all results are required and any failure should abort.
Use `Promise.allSettled` when you want to know the outcome of each operation independently.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q6: Why does this code not work the way you might expect? Fix it.
**Difficulty**: 🔴 Hard

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 1000);
}
// Expected: 0, 1, 2
// Actual:   ???
```

<details>
<summary>✅ Answer</summary>

**Actual output:** `3, 3, 3`

**Why:** `var` is function-scoped, not block-scoped. All three `setTimeout` callbacks share the **same `i` variable**. By the time the callbacks run (after 1 second), the loop has already finished and `i` is 3.

**Fix 1: Use `let` (block-scoped)**
```javascript
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// Output: 0, 1, 2 — each iteration gets its own i
```

**Fix 2: IIFE (old pattern, pre-ES6)**
```javascript
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(() => console.log(j), 1000);
  })(i);
}
```

This is one of the most famous JavaScript interview questions and the primary reason `let` was introduced.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## DOM

### Q7: What is the difference between `innerHTML` and `textContent`? Which is safer?
**Difficulty**: 🟢 Easy

<details>
<summary>✅ Answer</summary>

**`innerHTML`** gets/sets the HTML content including tags:
```javascript
element.innerHTML = '<strong>Hello</strong>';  // renders as bold text
element.innerHTML = userInput;                 // DANGEROUS — XSS risk
```

**`textContent`** gets/sets raw text, escaping any HTML:
```javascript
element.textContent = '<strong>Hello</strong>';  // renders literally as "<strong>Hello</strong>"
element.textContent = userInput;                 // safe — HTML characters are escaped
```

**`textContent` is safer** when displaying user-provided data. Using `innerHTML` with user input is a cross-site scripting (XSS) vulnerability.

Use `innerHTML` only when you own and control the HTML being inserted.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q8: What is the difference between `querySelector` and `querySelectorAll`?
**Difficulty**: 🟢 Easy

<details>
<summary>✅ Answer</summary>

`querySelector(selector)` — returns the **first matching element**, or `null` if none found.

`querySelectorAll(selector)` — returns a **NodeList of all matching elements** (can be empty, never null).

```javascript
const first = document.querySelector('.card');           // one element or null
const all   = document.querySelectorAll('.card');        // NodeList (0 or more elements)

// NodeList is NOT an array — it doesn't have .map(), .filter(), etc.
// Convert it:
const cards = Array.from(document.querySelectorAll('.card'));
cards.map(card => card.classList.add('active'));   // now works
```

Both accept any valid CSS selector string: `'#id'`, `'.class'`, `'div > p'`, `'[data-id]'`, etc.

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## Closures and Scope

### Q9: What is a closure? Give a practical example.
**Difficulty**: 🟡 Medium

<details>
<summary>✅ Answer</summary>

A closure is a function that **remembers the variables from the scope where it was defined**, even after that outer scope has finished executing.

```javascript
function makeCounter() {
  let count = 0;  // this variable lives in makeCounter's scope

  return function() {  // this inner function is a closure
    count++;           // it "closes over" the count variable
    return count;
  };
}

const counter = makeCounter();
console.log(counter());  // 1
console.log(counter());  // 2
console.log(counter());  // 3
// makeCounter() has finished — but count is still alive because the closure holds a reference
```

**Practical uses:**
- Private state (like `count` above — can't be accessed from outside)
- Factory functions (create multiple independent instances)
- Callbacks and event handlers that need to remember context
- Memoization / caching

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

### Q10: What does `this` refer to in an arrow function vs a regular function?
**Difficulty**: 🔴 Hard

<details>
<summary>✅ Answer</summary>

**Regular function:** `this` is determined by **how the function is called** at runtime.

**Arrow function:** `this` is **lexically bound** — it inherits `this` from the surrounding scope at the time the arrow function was defined. It never has its own `this`.

```javascript
const obj = {
  name: 'Alice',

  regularMethod: function() {
    console.log(this.name);  // 'Alice' — this is obj (called as obj.regularMethod())

    setTimeout(function() {
      console.log(this.name);  // undefined — this is window/undefined (regular function, different call context)
    }, 100);
  },

  arrowMethod: function() {
    console.log(this.name);  // 'Alice'

    setTimeout(() => {
      console.log(this.name);  // 'Alice' — arrow function uses this from arrowMethod's scope
    }, 100);
  }
};
```

**Common rule:** Use arrow functions for callbacks inside methods when you need to access `this` from the outer method. Don't use arrow functions as method definitions themselves (they'd inherit `this` from the outer scope, usually `window`).

</details>

**Confidence**: [ ] Got it | [ ] Partially | [ ] Missed

---

## Coding Challenges

### Challenge 1: Debounce

**Task:** Implement a `debounce(fn, delay)` function. It returns a new function that only calls `fn` after `delay` milliseconds have passed since the last call. Used for search-as-you-type to avoid firing on every keystroke.

```javascript
function debounce(fn, delay) {
  // your code here
}

const search = debounce((query) => console.log('Searching:', query), 300);
search('a');     // cancelled
search('ab');    // cancelled
search('abc');   // fires after 300ms — logs "Searching: abc"
```

<details>
<summary>💡 Hint</summary>

You need to store a timer ID between calls. Each new call clears the previous timer and starts a new one.

</details>

<details>
<summary>✅ Solution</summary>

```javascript
function debounce(fn, delay) {
  let timerId;

  return function(...args) {
    clearTimeout(timerId);           // cancel the previous scheduled call
    timerId = setTimeout(() => {
      fn.apply(this, args);          // call fn with correct this and all args
    }, delay);
  };
}
```

**Why it works:** Each call clears the previous `setTimeout`. Only the final call (after the user stops typing) actually reaches the delay and fires `fn`.

**Real use:**
```javascript
const searchInput = document.getElementById('search');
const handleSearch = debounce((e) => fetchResults(e.target.value), 300);
searchInput.addEventListener('input', handleSearch);
```

</details>

---

### Challenge 2: Fetch with Error Handling

**Task:** Write an `async` function `getUser(id)` that fetches from `/api/users/{id}`. If the request fails or returns a non-2xx status, throw a descriptive error. If the user is not found (404), throw `'User not found'`.

```javascript
async function getUser(id) {
  // your code here
}
```

<details>
<summary>💡 Hint</summary>

`fetch()` only throws on network errors, not HTTP error status codes. You need to check `response.ok` manually.

</details>

<details>
<summary>✅ Solution</summary>

```javascript
async function getUser(id) {
  const response = await fetch(`/api/users/${id}`);

  if (response.status === 404) {
    throw new Error('User not found');
  }

  if (!response.ok) {
    throw new Error(`Request failed: ${response.status} ${response.statusText}`);
  }

  return response.json();
}

// Usage:
try {
  const user = await getUser(42);
  console.log(user);
} catch (err) {
  console.error(err.message);
}
```

**Key insight:** `fetch()` resolves (doesn't throw) for 4xx and 5xx responses. `response.ok` is `true` only for 200–299. Always check it explicitly.

</details>

---

## Score Tracker

| Section | Questions | Got It | Partially | Missed |
|---------|-----------|--------|-----------|--------|
| Events | 3 | | | |
| Async JavaScript | 3 | | | |
| DOM | 2 | | | |
| Closures & Scope | 2 | | | |
| Coding Challenges | 2 | | | |
| **Total** | **12** | | | |

---

*Last practiced: —*
