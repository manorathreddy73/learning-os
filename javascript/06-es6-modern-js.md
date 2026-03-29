# ES6+ Modern JavaScript

> The features that transformed JavaScript from "okay" to "awesome."

---

## Overview

In 2015, JavaScript got a MASSIVE update called ES6 (ECMAScript 2015).
It added features that made the language cleaner, more powerful, and more fun to write.

This lesson covers the essential modern JS features you'll use daily.

---

## Part 1: let & const (Replace var)

### The Problem with var

```javascript
// var has weird scoping - it's function-scoped, not block-scoped
if (true) {
    var x = 10;
}
console.log(x);  // 10 — Still accessible! Leaked out of the block

// var can be redeclared (leads to bugs)
var name = 'John';
var name = 'Jane';  // No error, silently overwrites
```

### let — Block-Scoped Variables

```javascript
if (true) {
    let y = 20;
}
console.log(y);  // ❌ ReferenceError: y is not defined — Stays in block!

// Can't redeclare in same scope
let name = 'John';
let name = 'Jane';  // ❌ SyntaxError: Already declared

// But can reassign
let count = 1;
count = 2;  // ✅ Fine
```

### const — Constants (Can't Reassign)

```javascript
const PI = 3.14159;
PI = 3;  // ❌ TypeError: Assignment to constant variable

// Must initialize when declaring
const x;  // ❌ SyntaxError: Missing initializer

// BUT: Objects/arrays can be MUTATED (contents changed)
const user = { name: 'John' };
user.name = 'Jane';  // ✅ Fine — changing property, not reassigning
user = { name: 'Bob' };  // ❌ Error — can't reassign the variable

const numbers = [1, 2, 3];
numbers.push(4);  // ✅ Fine — [1, 2, 3, 4]
numbers = [5, 6];  // ❌ Error — can't reassign
```

### When to Use What

| Keyword | Use When |
|---------|----------|
| `const` | Default choice — value won't be reassigned |
| `let` | Value will change (counters, accumulators) |
| `var` | Never (legacy code only) |

```javascript
// Good practice:
const API_URL = 'https://api.example.com';  // Never changes
const user = { name: 'John' };              // Object reference doesn't change

let count = 0;           // Will increment
let isLoading = true;    // Will toggle
```

---

## Part 2: Arrow Functions

### Traditional vs Arrow

```javascript
// Traditional function
function add(a, b) {
    return a + b;
}

// Arrow function (same thing)
const add = (a, b) => {
    return a + b;
};

// Short form (implicit return)
const add = (a, b) => a + b;
```

### Arrow Function Shortcuts

```javascript
// Multiple parameters — need parentheses
const add = (a, b) => a + b;

// Single parameter — parentheses optional
const double = x => x * 2;
const double = (x) => x * 2;  // Also valid

// No parameters — need empty parentheses
const sayHi = () => 'Hello!';

// Multiple lines — need braces and explicit return
const calculate = (a, b) => {
    const sum = a + b;
    const product = a * b;
    return { sum, product };
};

// Returning an object — wrap in parentheses
const makeUser = (name, age) => ({ name, age });
// Without parens, { } would be seen as function body
```

### Arrow Functions in Practice

```javascript
// Perfect for callbacks
const numbers = [1, 2, 3, 4, 5];

// Traditional
numbers.map(function(n) { return n * 2; });

// Arrow (cleaner!)
numbers.map(n => n * 2);  // [2, 4, 6, 8, 10]

// Filtering
numbers.filter(n => n > 2);  // [3, 4, 5]

// Event listeners
button.addEventListener('click', () => {
    console.log('Clicked!');
});
```

### Arrow Functions & `this`

⚠️ **Important difference:** Arrow functions don't have their own `this`

```javascript
// Traditional function — `this` depends on how it's called
const obj = {
    name: 'John',
    greet: function() {
        console.log('Hello, ' + this.name);  // this = obj
    }
};
obj.greet();  // "Hello, John"

// Arrow function — `this` comes from surrounding scope
const obj2 = {
    name: 'Jane',
    greet: () => {
        console.log('Hello, ' + this.name);  // this = window/undefined!
    }
};
obj2.greet();  // "Hello, undefined" — Not what we want!

// When arrows ARE useful for `this`:
const obj3 = {
    name: 'Bob',
    greetLater: function() {
        setTimeout(() => {
            console.log('Hello, ' + this.name);  // this = obj3 ✅
        }, 1000);
    }
};
// The arrow inherits `this` from greetLater
```

### When to Use Which

| Situation | Use |
|-----------|-----|
| Object methods | `function` (needs its own `this`) |
| Callbacks (map, filter, etc.) | Arrow (cleaner) |
| Event handlers needing `this` | `function` |
| setTimeout/setInterval | Arrow (inherits `this`) |
| Short one-liners | Arrow |

---

## Part 3: Template Literals

### String Interpolation

```javascript
const name = 'John';
const age = 25;

// Old way — concatenation
const msg1 = 'Hello, ' + name + '! You are ' + age + ' years old.';

// Template literals — use backticks ` and ${expression}
const msg2 = `Hello, ${name}! You are ${age} years old.`;

// Can include any expression
const msg3 = `In 10 years, you'll be ${age + 10} years old.`;
const msg4 = `Status: ${isLoggedIn ? 'Online' : 'Offline'}`;
```

### Multi-line Strings

```javascript
// Old way — escape newlines or concatenate
const html1 = '<div>\n' +
              '  <h1>Title</h1>\n' +
              '  <p>Content</p>\n' +
              '</div>';

// Template literals — just write naturally
const html2 = `
<div>
    <h1>Title</h1>
    <p>Content</p>
</div>
`;
```

### Practical Example

```javascript
function createCard(user) {
    return `
        <div class="card">
            <h2>${user.name}</h2>
            <p>Email: ${user.email}</p>
            <p>Age: ${user.age}</p>
            <span class="status ${user.active ? 'active' : 'inactive'}">
                ${user.active ? '🟢 Online' : '🔴 Offline'}
            </span>
        </div>
    `;
}

const card = createCard({ name: 'John', email: 'john@test.com', age: 25, active: true });
document.body.innerHTML = card;
```

---

## Part 4: Destructuring

### Array Destructuring

```javascript
const colors = ['red', 'green', 'blue'];

// Old way
const first = colors[0];
const second = colors[1];

// Destructuring
const [first, second, third] = colors;
console.log(first);   // 'red'
console.log(second);  // 'green'

// Skip elements
const [, , third] = colors;  // Skip first two
console.log(third);  // 'blue'

// Default values
const [a, b, c, d = 'yellow'] = colors;
console.log(d);  // 'yellow' (default, since colors[3] is undefined)

// Swap variables
let x = 1, y = 2;
[x, y] = [y, x];  // x = 2, y = 1
```

### Object Destructuring

```javascript
const user = {
    name: 'John',
    age: 25,
    email: 'john@example.com',
    address: {
        city: 'New York',
        country: 'USA'
    }
};

// Old way
const name = user.name;
const age = user.age;

// Destructuring
const { name, age, email } = user;
console.log(name);   // 'John'
console.log(age);    // 25

// Rename variables
const { name: userName, age: userAge } = user;
console.log(userName);  // 'John'

// Default values
const { name, phone = 'N/A' } = user;
console.log(phone);  // 'N/A'

// Nested destructuring
const { address: { city, country } } = user;
console.log(city);  // 'New York'
```

### Function Parameters

```javascript
// Destructure in function parameters
function greet({ name, age }) {
    console.log(`Hello ${name}, you are ${age}`);
}

greet({ name: 'John', age: 25 });  // "Hello John, you are 25"

// With defaults
function createUser({ name = 'Anonymous', role = 'user' } = {}) {
    return { name, role };
}

createUser({ name: 'John' });  // { name: 'John', role: 'user' }
createUser();                   // { name: 'Anonymous', role: 'user' }
```

---

## Part 5: Spread & Rest Operators (...)

### Spread — Expanding Arrays/Objects

```javascript
// Spread arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

const combined = [...arr1, ...arr2];       // [1, 2, 3, 4, 5, 6]
const withMore = [0, ...arr1, 4];          // [0, 1, 2, 3, 4]
const copy = [...arr1];                     // [1, 2, 3] — shallow copy

// Spread objects
const defaults = { theme: 'light', lang: 'en' };
const userPrefs = { theme: 'dark' };

const settings = { ...defaults, ...userPrefs };
// { theme: 'dark', lang: 'en' } — userPrefs overwrites defaults

// Copy and modify
const user = { name: 'John', age: 25 };
const updatedUser = { ...user, age: 26 };
// { name: 'John', age: 26 }
```

### Rest — Collecting Remaining Items

```javascript
// Rest in arrays
const [first, second, ...rest] = [1, 2, 3, 4, 5];
console.log(first);  // 1
console.log(rest);   // [3, 4, 5]

// Rest in objects
const { name, ...otherProps } = { name: 'John', age: 25, city: 'NYC' };
console.log(name);        // 'John'
console.log(otherProps);  // { age: 25, city: 'NYC' }

// Rest in function parameters
function sum(...numbers) {
    return numbers.reduce((total, n) => total + n, 0);
}

sum(1, 2, 3, 4);  // 10
sum(5, 10);       // 15
```

### Practical Uses

```javascript
// Merging arrays
const oldItems = ['a', 'b'];
const newItems = ['c', 'd'];
const allItems = [...oldItems, ...newItems];

// Copying arrays (avoid mutation)
const original = [1, 2, 3];
const copy = [...original];
copy.push(4);  // original is unchanged!

// Function calls with array arguments
const nums = [1, 5, 3, 9, 2];
Math.max(...nums);  // 9 (same as Math.max(1, 5, 3, 9, 2))

// Immutable state updates (React pattern)
const state = { count: 0, name: 'App' };
const newState = { ...state, count: state.count + 1 };
```

---

## Part 6: Default Parameters

```javascript
// Old way
function greet(name) {
    name = name || 'Guest';  // Problematic if name is ''
    console.log('Hello, ' + name);
}

// Default parameters
function greet(name = 'Guest') {
    console.log(`Hello, ${name}`);
}

greet();          // "Hello, Guest"
greet('John');    // "Hello, John"

// Defaults can use other parameters
function createUser(name, role = 'user', id = Date.now()) {
    return { name, role, id };
}

// Defaults can be expressions
function fetchData(url, timeout = getDefaultTimeout()) {
    // ...
}
```

---

## Part 7: Enhanced Object Literals

```javascript
const name = 'John';
const age = 25;

// Old way
const user1 = {
    name: name,
    age: age,
    greet: function() {
        return 'Hello!';
    }
};

// Enhanced object literals
const user2 = {
    name,           // Same as name: name
    age,            // Same as age: age
    greet() {       // Shorthand method
        return 'Hello!';
    }
};

// Computed property names
const key = 'email';
const user3 = {
    name: 'John',
    [key]: 'john@example.com',           // email: 'john@example.com'
    ['is' + 'Active']: true              // isActive: true
};
```

---

## Part 8: Array Methods (map, filter, reduce, find, etc.)

### map — Transform Each Item

```javascript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

const users = [
    { name: 'John', age: 25 },
    { name: 'Jane', age: 30 }
];

const names = users.map(user => user.name);
// ['John', 'Jane']
```

### filter — Keep Items That Pass Test

```javascript
const numbers = [1, 2, 3, 4, 5, 6];

const evens = numbers.filter(n => n % 2 === 0);
// [2, 4, 6]

const adults = users.filter(user => user.age >= 18);
```

### find — Get First Match

```javascript
const users = [
    { id: 1, name: 'John' },
    { id: 2, name: 'Jane' },
    { id: 3, name: 'Bob' }
];

const jane = users.find(user => user.name === 'Jane');
// { id: 2, name: 'Jane' }

const notFound = users.find(user => user.name === 'Nobody');
// undefined
```

### findIndex — Get Index of First Match

```javascript
const index = users.findIndex(user => user.name === 'Jane');
// 1
```

### some & every — Test Conditions

```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.some(n => n > 3);   // true — at least one > 3
numbers.every(n => n > 0);  // true — all are > 0
numbers.every(n => n > 3);  // false — not all > 3
```

### reduce — Accumulate to Single Value

```javascript
const numbers = [1, 2, 3, 4, 5];

// Sum all numbers
const sum = numbers.reduce((total, n) => total + n, 0);
// 15

// Count occurrences
const fruits = ['apple', 'banana', 'apple', 'orange', 'banana', 'apple'];
const counts = fruits.reduce((acc, fruit) => {
    acc[fruit] = (acc[fruit] || 0) + 1;
    return acc;
}, {});
// { apple: 3, banana: 2, orange: 1 }

// Flatten array
const nested = [[1, 2], [3, 4], [5]];
const flat = nested.reduce((acc, arr) => [...acc, ...arr], []);
// [1, 2, 3, 4, 5]
// Or use: nested.flat()
```

### includes — Check If Contains

```javascript
const fruits = ['apple', 'banana', 'orange'];

fruits.includes('banana');  // true
fruits.includes('grape');   // false

// Also works on strings
'hello world'.includes('world');  // true
```

### Chaining Methods

```javascript
const users = [
    { name: 'John', age: 25, active: true },
    { name: 'Jane', age: 30, active: false },
    { name: 'Bob', age: 20, active: true },
    { name: 'Alice', age: 35, active: true }
];

// Get names of active users over 21
const result = users
    .filter(u => u.active)
    .filter(u => u.age > 21)
    .map(u => u.name);
// ['John', 'Alice']
```

---

## Part 9: Optional Chaining (?.)

```javascript
const user = {
    name: 'John',
    address: {
        city: 'NYC'
    }
};

// Old way — lots of checks
const city = user && user.address && user.address.city;

// Optional chaining
const city = user?.address?.city;  // 'NYC'

// If path doesn't exist, returns undefined (no error)
const country = user?.address?.country;  // undefined
const phone = user?.contact?.phone;       // undefined (no error!)

// Works with arrays
const users = [{ name: 'John' }];
users?.[0]?.name;  // 'John'
users?.[5]?.name;  // undefined

// Works with functions
const obj = {
    greet: () => 'Hello'
};
obj.greet?.();     // 'Hello'
obj.farewell?.();  // undefined (doesn't throw)
```

---

## Part 10: Nullish Coalescing (??)

```javascript
// Problem with || (logical OR)
const value = 0 || 'default';      // 'default' — but 0 is valid!
const text = '' || 'default';       // 'default' — but '' might be valid!

// ?? only falls back for null/undefined
const value = 0 ?? 'default';       // 0 ✅
const text = '' ?? 'default';       // '' ✅
const missing = null ?? 'default';  // 'default'
const undef = undefined ?? 'default'; // 'default'

// Use || for "falsy" fallback (0, '', false, null, undefined)
// Use ?? for "nullish" fallback (only null, undefined)
```

---

## Part 11: Modules (import/export)

### Named Exports

```javascript
// utils.js
export const PI = 3.14159;

export function add(a, b) {
    return a + b;
}

export const multiply = (a, b) => a * b;
```

```javascript
// main.js
import { PI, add, multiply } from './utils.js';

console.log(PI);           // 3.14159
console.log(add(2, 3));    // 5

// Rename on import
import { add as sum } from './utils.js';

// Import all
import * as utils from './utils.js';
utils.add(2, 3);
```

### Default Export

```javascript
// User.js
export default class User {
    constructor(name) {
        this.name = name;
    }
}
```

```javascript
// main.js
import User from './User.js';  // No braces for default

const user = new User('John');
```

### Mixed Exports

```javascript
// api.js
export const API_URL = 'https://api.example.com';

export function fetchUser(id) { /* ... */ }

export default {
    url: API_URL,
    fetch: fetchUser
};
```

```javascript
// main.js
import api, { API_URL, fetchUser } from './api.js';
```

---

## Quick Reference Card

| Feature | Syntax | Example |
|---------|--------|---------|
| let/const | `let x = 1; const y = 2;` | Block-scoped variables |
| Arrow function | `(a, b) => a + b` | Short function syntax |
| Template literal | `` `Hello ${name}` `` | String interpolation |
| Destructuring | `const { a, b } = obj` | Extract properties |
| Spread | `[...arr1, ...arr2]` | Expand arrays/objects |
| Rest | `(...args) => {}` | Collect arguments |
| Default params | `function(x = 10)` | Parameter defaults |
| Optional chaining | `obj?.prop?.sub` | Safe property access |
| Nullish coalescing | `value ?? 'default'` | Null/undefined fallback |
| Modules | `import/export` | Code organization |

---

## Key Takeaways

- Use `const` by default, `let` when reassigning, never `var`
- Arrow functions are concise but don't have their own `this`
- Template literals make string building readable
- Destructuring extracts values cleanly from objects/arrays
- Spread/rest operators handle collections elegantly
- Optional chaining (`?.`) prevents "cannot read property of undefined" errors
- Array methods (map, filter, reduce) replace most loops

## Things to Revisit

- Classes (ES6)
- Symbols and Iterators
- Generators
- Proxies and Reflect
- WeakMap and WeakSet

## One-Sentence Summary

ES6+ modernized JavaScript with cleaner syntax (arrows, templates, destructuring) and powerful features (spread, optional chaining, modules) that make code more readable and maintainable.

---

*Last reviewed: 2026-01-13*

