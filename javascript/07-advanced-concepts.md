# Advanced JavaScript Concepts

> The deeper knowledge that separates beginners from pros.

---

## Overview

These concepts are what interviewers ask about and what helps you truly understand JavaScript.
They're not just theory — they explain WHY code behaves the way it does.

---

## Part 1: Scope — Where Variables Live

### What Is Scope?

Scope determines where variables are accessible in your code.

```javascript
// Global scope — accessible everywhere
const globalVar = 'I am global';

function myFunction() {
    // Function scope — only inside this function
    const functionVar = 'I am in function';
    
    if (true) {
        // Block scope — only inside this block
        const blockVar = 'I am in block';
        console.log(blockVar);      // ✅ Works
    }
    
    console.log(functionVar);       // ✅ Works
    console.log(blockVar);          // ❌ ReferenceError
}

console.log(globalVar);             // ✅ Works
console.log(functionVar);           // ❌ ReferenceError
```

### Scope Chain

JavaScript looks for variables from inner to outer scope:

```javascript
const a = 'global';

function outer() {
    const b = 'outer';
    
    function inner() {
        const c = 'inner';
        
        console.log(c);  // Found in inner scope
        console.log(b);  // Found in outer scope (looked up)
        console.log(a);  // Found in global scope (looked up)
    }
    
    inner();
}

outer();
```

### Lexical Scope

Scope is determined by WHERE you write the code, not where you call it:

```javascript
const name = 'Global';

function printName() {
    console.log(name);  // Uses scope where function was DEFINED
}

function wrapper() {
    const name = 'Wrapper';
    printName();  // Still prints 'Global', not 'Wrapper'!
}

wrapper();  // "Global"
```

---

## Part 2: Closures — Functions That Remember

### What Is a Closure?

A closure is a function that "remembers" variables from its outer scope,
even after the outer function has finished executing.

```javascript
function createCounter() {
    let count = 0;  // This variable is "enclosed"
    
    return function() {
        count++;  // The inner function still has access!
        return count;
    };
}

const counter = createCounter();
console.log(counter());  // 1
console.log(counter());  // 2
console.log(counter());  // 3

// count is not accessible directly
console.log(count);  // ❌ ReferenceError
```

**The inner function "closes over" the `count` variable.**

### Why Closures Are Useful

#### 1. Data Privacy

```javascript
function createBankAccount(initialBalance) {
    let balance = initialBalance;  // Private!
    
    return {
        deposit(amount) {
            balance += amount;
            return balance;
        },
        withdraw(amount) {
            if (amount > balance) {
                return 'Insufficient funds';
            }
            balance -= amount;
            return balance;
        },
        getBalance() {
            return balance;
        }
    };
}

const account = createBankAccount(100);
account.deposit(50);     // 150
account.withdraw(30);    // 120
account.getBalance();    // 120
account.balance;         // undefined — can't access directly!
```

#### 2. Function Factories

```javascript
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

double(5);  // 10
triple(5);  // 15
```

#### 3. Maintaining State

```javascript
function createIdGenerator() {
    let id = 0;
    return function() {
        return ++id;
    };
}

const generateId = createIdGenerator();
generateId();  // 1
generateId();  // 2
generateId();  // 3
```

### Common Closure Gotcha

```javascript
// ❌ Classic mistake with var
for (var i = 0; i < 3; i++) {
    setTimeout(function() {
        console.log(i);  // Prints 3, 3, 3 (not 0, 1, 2!)
    }, 1000);
}
// By the time setTimeout runs, the loop is done and i = 3

// ✅ Fix with let (block-scoped)
for (let i = 0; i < 3; i++) {
    setTimeout(function() {
        console.log(i);  // Prints 0, 1, 2 ✅
    }, 1000);
}

// ✅ Fix with closure (old way)
for (var i = 0; i < 3; i++) {
    (function(j) {  // IIFE creates new scope
        setTimeout(function() {
            console.log(j);  // Prints 0, 1, 2
        }, 1000);
    })(i);
}
```

---

## Part 3: Hoisting — Variables & Functions Move Up

### What Is Hoisting?

JavaScript moves declarations to the top of their scope before execution.

```javascript
// What you write:
console.log(x);  // undefined (not error!)
var x = 5;

// What JavaScript sees:
var x;           // Declaration hoisted
console.log(x);  // undefined
x = 5;           // Assignment stays
```

### Function Hoisting

```javascript
// Function declarations are fully hoisted
sayHello();  // ✅ Works! "Hello"

function sayHello() {
    console.log('Hello');
}

// Function expressions are NOT hoisted
sayBye();  // ❌ TypeError: sayBye is not a function

var sayBye = function() {
    console.log('Bye');
};
```

### let & const — Temporal Dead Zone

```javascript
// let/const are hoisted but not initialized
console.log(x);  // ❌ ReferenceError (TDZ)
let x = 5;

// The variable exists but can't be accessed before declaration
// This zone is called the "Temporal Dead Zone" (TDZ)
```

### Hoisting Summary

| Declaration | Hoisted? | Initialized? |
|-------------|----------|--------------|
| `var` | ✅ Yes | To `undefined` |
| `let` / `const` | ✅ Yes | ❌ No (TDZ) |
| Function declaration | ✅ Yes | ✅ Fully |
| Function expression | Depends on var/let/const | ❌ No |
| Class | ✅ Yes | ❌ No (TDZ) |

---

## Part 4: The `this` Keyword

### What Is `this`?

`this` refers to the object that is executing the current function.
Its value depends on HOW the function is called, not where it's defined.

### Rules for `this`

#### 1. Method Call — `this` = the object

```javascript
const user = {
    name: 'John',
    greet() {
        console.log(`Hello, ${this.name}`);
    }
};

user.greet();  // "Hello, John" — this = user
```

#### 2. Regular Function Call — `this` = global (or undefined in strict mode)

```javascript
function showThis() {
    console.log(this);
}

showThis();  // window (browser) or global (Node)
             // undefined in strict mode
```

#### 3. Arrow Function — `this` = inherited from outer scope

```javascript
const user = {
    name: 'John',
    greet: () => {
        console.log(this.name);  // this = outer scope (window)
    },
    greetLater() {
        setTimeout(() => {
            console.log(this.name);  // this = user ✅
        }, 1000);
    }
};

user.greet();       // undefined (arrow doesn't have own this)
user.greetLater();  // "John" (arrow inherits this from greetLater)
```

#### 4. Constructor Call — `this` = new object

```javascript
function User(name) {
    this.name = name;  // this = new object being created
}

const john = new User('John');
console.log(john.name);  // "John"
```

#### 5. Explicit Binding — call, apply, bind

```javascript
function greet() {
    console.log(`Hello, ${this.name}`);
}

const user = { name: 'John' };

// call — invoke immediately with this set
greet.call(user);  // "Hello, John"

// apply — like call, but args as array
greet.apply(user);  // "Hello, John"

function intro(greeting, punctuation) {
    console.log(`${greeting}, ${this.name}${punctuation}`);
}
intro.call(user, 'Hi', '!');       // "Hi, John!"
intro.apply(user, ['Hi', '!']);    // "Hi, John!"

// bind — returns new function with this permanently set
const boundGreet = greet.bind(user);
boundGreet();  // "Hello, John"
```

### `this` Summary

| How Called | `this` Is |
|------------|-----------|
| `obj.method()` | `obj` |
| `func()` | `window` / `undefined` |
| `new Func()` | New object |
| `func.call(obj)` | `obj` |
| Arrow function | Inherited from outer scope |

---

## Part 5: Prototypes & Inheritance

### What Is a Prototype?

Every JavaScript object has a hidden link to another object called its **prototype**.
When you access a property, JavaScript looks up the prototype chain.

```javascript
const arr = [1, 2, 3];

// arr doesn't have 'map' directly — it comes from Array.prototype
arr.map(x => x * 2);

// The chain: arr → Array.prototype → Object.prototype → null
```

### Prototype Chain

```javascript
const animal = {
    eat() {
        console.log('Eating...');
    }
};

const dog = {
    bark() {
        console.log('Woof!');
    }
};

// Set dog's prototype to animal
Object.setPrototypeOf(dog, animal);

dog.bark();  // "Woof!" — own property
dog.eat();   // "Eating..." — inherited from prototype

// Check the chain
dog.hasOwnProperty('bark');  // true
dog.hasOwnProperty('eat');   // false — inherited
```

### Constructor Functions & Prototypes

```javascript
function User(name) {
    this.name = name;
}

// Add method to prototype (shared by all instances)
User.prototype.greet = function() {
    console.log(`Hello, ${this.name}`);
};

const john = new User('John');
const jane = new User('Jane');

john.greet();  // "Hello, John"
jane.greet();  // "Hello, Jane"

// Both share the same greet function
john.greet === jane.greet;  // true
```

### ES6 Classes (Syntactic Sugar)

```javascript
class User {
    constructor(name) {
        this.name = name;
    }
    
    greet() {
        console.log(`Hello, ${this.name}`);
    }
    
    static createGuest() {
        return new User('Guest');
    }
}

const user = new User('John');
user.greet();  // "Hello, John"

const guest = User.createGuest();
guest.greet();  // "Hello, Guest"
```

### Class Inheritance

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }
    
    speak() {
        console.log(`${this.name} makes a sound`);
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name);  // Call parent constructor
        this.breed = breed;
    }
    
    speak() {
        console.log(`${this.name} barks`);
    }
    
    fetch() {
        console.log(`${this.name} fetches the ball`);
    }
}

const dog = new Dog('Rex', 'German Shepherd');
dog.speak();  // "Rex barks"
dog.fetch();  // "Rex fetches the ball"
```

---

## Part 6: The Event Loop

### JavaScript Is Single-Threaded

JavaScript can only do one thing at a time. So how does it handle async operations?

**The Event Loop!**

### How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                        Call Stack                           │
│  (Currently executing code)                                 │
└─────────────────────────────────────────────────────────────┘
                              ↓ When empty, check queues
┌─────────────────────────────────────────────────────────────┐
│                     Microtask Queue                         │
│  (Promises, queueMicrotask)                                 │
│  Processed FIRST, all of them                               │
└─────────────────────────────────────────────────────────────┘
                              ↓ Then
┌─────────────────────────────────────────────────────────────┐
│                   Macrotask Queue (Task Queue)              │
│  (setTimeout, setInterval, I/O, UI events)                  │
│  Processed ONE at a time                                    │
└─────────────────────────────────────────────────────────────┘
```

### Example: Event Loop in Action

```javascript
console.log('1. Start');

setTimeout(() => {
    console.log('2. Timeout');
}, 0);

Promise.resolve().then(() => {
    console.log('3. Promise');
});

console.log('4. End');

// Output:
// 1. Start       ← Synchronous
// 4. End         ← Synchronous
// 3. Promise     ← Microtask (runs before macrotask!)
// 2. Timeout     ← Macrotask
```

### Why Order Matters

```javascript
console.log('Script start');

setTimeout(() => console.log('setTimeout'), 0);

Promise.resolve()
    .then(() => console.log('Promise 1'))
    .then(() => console.log('Promise 2'));

console.log('Script end');

// Output:
// Script start
// Script end
// Promise 1    ← Microtasks run first
// Promise 2    ← All microtasks before any macrotask
// setTimeout   ← Macrotask runs last
```

### Practical Implication

```javascript
// This can freeze the UI!
function heavyWork() {
    for (let i = 0; i < 1000000000; i++) {}  // Blocks event loop
}

// Better: Break into chunks
function heavyWorkAsync() {
    let i = 0;
    function chunk() {
        const end = Math.min(i + 1000000, 1000000000);
        for (; i < end; i++) {}
        
        if (i < 1000000000) {
            setTimeout(chunk, 0);  // Let other tasks run
        }
    }
    chunk();
}
```

---

## Part 7: Common Design Patterns

### Module Pattern (Pre-ES6)

```javascript
const Calculator = (function() {
    // Private
    let result = 0;
    
    // Public API
    return {
        add(n) { result += n; return this; },
        subtract(n) { result -= n; return this; },
        getResult() { return result; },
        reset() { result = 0; return this; }
    };
})();

Calculator.add(5).add(3).subtract(2).getResult();  // 6
```

### Singleton Pattern

```javascript
const Database = (function() {
    let instance;
    
    function createInstance() {
        return {
            connection: 'MongoDB://localhost',
            query(sql) { console.log('Querying:', sql); }
        };
    }
    
    return {
        getInstance() {
            if (!instance) {
                instance = createInstance();
            }
            return instance;
        }
    };
})();

const db1 = Database.getInstance();
const db2 = Database.getInstance();
db1 === db2;  // true — same instance
```

### Observer Pattern (Pub/Sub)

```javascript
class EventEmitter {
    constructor() {
        this.events = {};
    }
    
    on(event, callback) {
        if (!this.events[event]) {
            this.events[event] = [];
        }
        this.events[event].push(callback);
    }
    
    emit(event, data) {
        if (this.events[event]) {
            this.events[event].forEach(cb => cb(data));
        }
    }
    
    off(event, callback) {
        if (this.events[event]) {
            this.events[event] = this.events[event].filter(cb => cb !== callback);
        }
    }
}

const emitter = new EventEmitter();

emitter.on('userLogin', user => {
    console.log(`${user} logged in`);
});

emitter.emit('userLogin', 'John');  // "John logged in"
```

### Factory Pattern

```javascript
class UserFactory {
    static create(type, name) {
        switch (type) {
            case 'admin':
                return { name, role: 'admin', permissions: ['read', 'write', 'delete'] };
            case 'editor':
                return { name, role: 'editor', permissions: ['read', 'write'] };
            default:
                return { name, role: 'viewer', permissions: ['read'] };
        }
    }
}

const admin = UserFactory.create('admin', 'John');
const viewer = UserFactory.create('viewer', 'Jane');
```

---

## Part 8: Memory Management & Performance

### Garbage Collection

JavaScript automatically frees memory when objects are no longer reachable.

```javascript
let user = { name: 'John' };
user = null;  // Object can now be garbage collected

// Memory leak — circular reference (old IE issue, mostly fixed)
function leak() {
    const obj1 = {};
    const obj2 = {};
    obj1.ref = obj2;
    obj2.ref = obj1;
    // Modern engines handle this
}
```

### Common Memory Leaks

```javascript
// 1. Forgotten timers
const interval = setInterval(() => {
    // Does something
}, 1000);
// Fix: clearInterval(interval) when done

// 2. Event listeners not removed
element.addEventListener('click', handler);
// Fix: element.removeEventListener('click', handler)

// 3. Closures holding references
function outer() {
    const largeData = new Array(1000000);
    return function inner() {
        console.log(largeData.length);  // Holds reference!
    };
}
```

### Performance Tips

```javascript
// 1. Cache DOM queries
// ❌ Bad
for (let i = 0; i < 100; i++) {
    document.getElementById('container').innerHTML += `<p>${i}</p>`;
}

// ✅ Good
const container = document.getElementById('container');
let html = '';
for (let i = 0; i < 100; i++) {
    html += `<p>${i}</p>`;
}
container.innerHTML = html;

// 2. Use DocumentFragment for multiple DOM insertions
const fragment = document.createDocumentFragment();
for (let i = 0; i < 100; i++) {
    const p = document.createElement('p');
    p.textContent = i;
    fragment.appendChild(p);
}
document.body.appendChild(fragment);

// 3. Debounce expensive operations
function debounce(fn, delay) {
    let timeout;
    return function(...args) {
        clearTimeout(timeout);
        timeout = setTimeout(() => fn.apply(this, args), delay);
    };
}

const expensiveSearch = debounce((query) => {
    // API call
}, 300);

input.addEventListener('input', (e) => expensiveSearch(e.target.value));
```

---

## Quick Reference

| Concept | Key Point |
|---------|-----------|
| Scope | Where variables are accessible |
| Closure | Function that remembers outer variables |
| Hoisting | Declarations move to top of scope |
| `this` | Depends on how function is called |
| Prototype | Object's parent for inheritance |
| Event Loop | How JS handles async (microtasks → macrotasks) |

---

## Key Takeaways

- **Scope** determines variable visibility; use `let`/`const` for block scope
- **Closures** let functions remember their creation context — powerful for privacy
- **Hoisting** moves declarations up; prefer `let`/`const` to avoid confusion
- **`this`** is dynamic — know the rules for different call patterns
- **Prototypes** enable inheritance; classes are syntactic sugar over prototypes
- **Event Loop** explains async behavior — microtasks before macrotasks

## Things to Revisit

- WeakMap / WeakSet for memory-sensitive caching
- Proxy and Reflect for metaprogramming
- Generators and Iterators
- Web Workers for true parallelism
- Service Workers for offline support

## One-Sentence Summary

Advanced JavaScript mastery means understanding scope, closures, `this`, prototypes, and the event loop — the foundations that explain how and why JavaScript behaves the way it does.

---

*Last reviewed: 2026-01-13*

