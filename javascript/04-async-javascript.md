# Async JavaScript — Callbacks, Promises & Async/Await

> Understanding how JavaScript handles things that take time.

---

## Overview

JavaScript is **single-threaded** — it can only do one thing at a time.
But websites need to do things that take time: fetching data, loading images, waiting for user input.

How does JS handle this without freezing? **Asynchronous programming.**

This lesson covers the three ways to handle async code, from oldest to newest:
1. **Callbacks** (the original way)
2. **Promises** (the better way)
3. **Async/Await** (the cleanest way)

---

## The Problem: JavaScript Is Impatient

```javascript
console.log('1. Start');

// Simulate something that takes 2 seconds (like fetching data)
setTimeout(function() {
    console.log('2. This took 2 seconds');
}, 2000);

console.log('3. End');
```

**What prints?**
```
1. Start
3. End
2. This took 2 seconds  ← Appears 2 seconds later!
```

JavaScript didn't wait! It kept going. That's **asynchronous behavior**.

---

## Part 1: Callbacks (The Original Way)

### What's a Callback?

A **callback** is a function you pass to another function, saying:
*"Hey, when you're done, call this function."*

It's like leaving your phone number at a restaurant:
*"Call me when my table is ready."*

### Basic Callback Example

```javascript
function greet(name, callback) {
    console.log('Hello, ' + name);
    callback();  // Call the function that was passed in
}

function sayGoodbye() {
    console.log('Goodbye!');
}

greet('Alice', sayGoodbye);
// Output:
// Hello, Alice
// Goodbye!
```

### Real-World Callback: setTimeout

```javascript
console.log('Starting...');

setTimeout(function() {
    console.log('This runs after 2 seconds');
}, 2000);

console.log('This runs immediately');

// Output:
// Starting...
// This runs immediately
// This runs after 2 seconds
```

### Callback with Data

```javascript
function fetchUserData(userId, callback) {
    // Simulate API call that takes 1 second
    setTimeout(function() {
        const user = { id: userId, name: 'John', email: 'john@example.com' };
        callback(user);  // Pass the data to the callback
    }, 1000);
}

// Use it:
fetchUserData(123, function(user) {
    console.log('Got user:', user.name);
});
```

### The Problem: Callback Hell 😱

What if you need to do multiple async things in sequence?

```javascript
// Get user, then get their posts, then get comments on first post
getUser(1, function(user) {
    getPosts(user.id, function(posts) {
        getComments(posts[0].id, function(comments) {
            getAuthor(comments[0].authorId, function(author) {
                console.log('Finally got author:', author.name);
                // This is getting ridiculous...
            });
        });
    });
});
```

This nested nightmare is called **"Callback Hell"** or the **"Pyramid of Doom"**.

It's hard to read, hard to debug, and error handling is a mess.

**Solution? Promises.**

---

## Part 2: Promises (The Better Way)

### What's a Promise?

A **Promise** is an object that represents a future value.

Think of it like ordering food online:
- You place the order → you get a **promise** of food
- The order is **pending** while they prepare it
- Eventually it's either **fulfilled** (food arrives) or **rejected** (order cancelled)

### Promise States

```
PENDING     →    FULFILLED (success)
    ↘
         →    REJECTED (failure)
```

A promise is always in one of these states, and once settled, it can't change.

### Creating a Promise

```javascript
const myPromise = new Promise(function(resolve, reject) {
    // Do some async work...
    const success = true;
    
    if (success) {
        resolve('It worked!');   // Success! Pass the result
    } else {
        reject('It failed!');    // Failure! Pass the error
    }
});
```

### Using a Promise with .then() and .catch()

```javascript
myPromise
    .then(function(result) {
        console.log('Success:', result);
    })
    .catch(function(error) {
        console.log('Error:', error);
    });
```

### Real Example: Simulating an API Call

```javascript
function fetchUser(userId) {
    return new Promise(function(resolve, reject) {
        setTimeout(function() {
            if (userId > 0) {
                resolve({ id: userId, name: 'John' });
            } else {
                reject('Invalid user ID');
            }
        }, 1000);
    });
}

// Use it:
fetchUser(123)
    .then(function(user) {
        console.log('Got user:', user.name);
    })
    .catch(function(error) {
        console.log('Error:', error);
    });
```

### Chaining Promises (Bye Callback Hell!)

Instead of nesting, you **chain** with `.then()`:

```javascript
getUser(1)
    .then(function(user) {
        return getPosts(user.id);      // Return next promise
    })
    .then(function(posts) {
        return getComments(posts[0].id);
    })
    .then(function(comments) {
        console.log('Comments:', comments);
    })
    .catch(function(error) {
        console.log('Something went wrong:', error);
    });
```

**Flat, readable, one `.catch()` handles all errors!**

### fetch() Returns a Promise

Remember `fetch()` from the AJAX lesson? It returns a promise:

```javascript
fetch('https://jsonplaceholder.typicode.com/users/1')
    .then(response => response.json())   // Returns a promise
    .then(user => console.log(user))     // Handle the data
    .catch(error => console.log(error)); // Handle errors
```

### Promise.all() — Wait for Multiple Promises

Run multiple async operations in parallel:

```javascript
const promise1 = fetch('/api/user/1').then(r => r.json());
const promise2 = fetch('/api/user/2').then(r => r.json());
const promise3 = fetch('/api/user/3').then(r => r.json());

Promise.all([promise1, promise2, promise3])
    .then(function(results) {
        console.log('User 1:', results[0]);
        console.log('User 2:', results[1]);
        console.log('User 3:', results[2]);
    })
    .catch(function(error) {
        console.log('One of them failed:', error);
    });
```

### Promise.race() — First One Wins

```javascript
Promise.race([promise1, promise2, promise3])
    .then(function(winner) {
        console.log('First to finish:', winner);
    });
```

---

## Part 3: Async/Await (The Cleanest Way)

### What Is Async/Await?

`async/await` is **syntactic sugar** on top of Promises.
It makes async code look like regular synchronous code.

### The Magic Words

- `async` — Put before a function to make it return a Promise
- `await` — Pause and wait for a Promise to resolve

### Basic Example

```javascript
// With Promises:
function getUser() {
    return fetch('/api/user')
        .then(response => response.json())
        .then(user => console.log(user));
}

// With Async/Await (same thing, cleaner):
async function getUser() {
    const response = await fetch('/api/user');
    const user = await response.json();
    console.log(user);
}
```

**It reads like normal code!** Top to bottom, no callbacks, no `.then()` chains.

### Step by Step

```javascript
async function loadUserData() {
    console.log('1. Starting...');
    
    const response = await fetch('https://jsonplaceholder.typicode.com/users/1');
    console.log('2. Got response');
    
    const user = await response.json();
    console.log('3. Parsed JSON');
    
    console.log('4. User name:', user.name);
}

loadUserData();
console.log('5. This runs while waiting!');

// Output:
// 1. Starting...
// 5. This runs while waiting!
// 2. Got response
// 3. Parsed JSON
// 4. User name: Leanne Graham
```

### Error Handling with Try/Catch

```javascript
async function loadUser() {
    try {
        const response = await fetch('https://api.example.com/user');
        
        if (!response.ok) {
            throw new Error('HTTP error: ' + response.status);
        }
        
        const user = await response.json();
        console.log('User:', user);
        
    } catch (error) {
        console.log('Something went wrong:', error.message);
    }
}
```

### Multiple Await (Sequential)

```javascript
async function getMultipleUsers() {
    const user1 = await fetch('/api/user/1').then(r => r.json());
    const user2 = await fetch('/api/user/2').then(r => r.json());  // Waits for user1 first!
    const user3 = await fetch('/api/user/3').then(r => r.json());  // Waits for user2 first!
    
    console.log(user1, user2, user3);
}
// This is SLOW - each waits for the previous one
```

### Parallel with Async/Await

```javascript
async function getMultipleUsersFast() {
    // Start all requests at once
    const promise1 = fetch('/api/user/1').then(r => r.json());
    const promise2 = fetch('/api/user/2').then(r => r.json());
    const promise3 = fetch('/api/user/3').then(r => r.json());
    
    // Wait for all to complete
    const [user1, user2, user3] = await Promise.all([promise1, promise2, promise3]);
    
    console.log(user1, user2, user3);
}
// This is FAST - all run in parallel
```

---

## Comparison: All Three Ways

**Task:** Fetch a user, then fetch their posts

### Callbacks
```javascript
fetchUser(1, function(user) {
    fetchPosts(user.id, function(posts) {
        console.log(posts);
    });
});
```

### Promises
```javascript
fetchUser(1)
    .then(user => fetchPosts(user.id))
    .then(posts => console.log(posts))
    .catch(err => console.log(err));
```

### Async/Await
```javascript
async function getUserPosts() {
    try {
        const user = await fetchUser(1);
        const posts = await fetchPosts(user.id);
        console.log(posts);
    } catch (err) {
        console.log(err);
    }
}
```

**Winner: Async/Await** — Reads like normal code!

---

## Complete Example: Loading Posts with Loading State

```html
<button id="loadBtn">Load Posts</button>
<div id="status">Click to load</div>
<ul id="postList"></ul>

<script>
const btn = document.getElementById('loadBtn');
const status = document.getElementById('status');
const postList = document.getElementById('postList');

btn.addEventListener('click', async function() {
    try {
        // Show loading
        status.textContent = 'Loading...';
        btn.disabled = true;
        
        // Fetch posts
        const response = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
        const posts = await response.json();
        
        // Display posts
        postList.innerHTML = posts
            .map(post => `<li><strong>${post.title}</strong></li>`)
            .join('');
        
        status.textContent = `Loaded ${posts.length} posts!`;
        
    } catch (error) {
        status.textContent = 'Error: ' + error.message;
    } finally {
        btn.disabled = false;
    }
});
</script>
```

---

## Your Questions Answered 💡

### Q1: If there are multiple awaits, does it assume future values?

**Short answer: NO.** Each `await` **actually waits** for the previous one to complete.

```javascript
async function example() {
    const response1 = await fetch('/api/user/1');  // Starts request, WAITS until done
    const user1 = await response1.json();          // WAITS for parsing
    
    const response2 = await fetch('/api/user/2');  // Only starts AFTER user1 is ready!
    const user2 = await response2.json();          // WAITS for parsing
    
    console.log(user1, user2);  // Both are ACTUAL values, not promises
}
```

**What happens step by step:**
```
Time 0ms:    Start fetch('/api/user/1')
Time 500ms:  Response 1 arrives, start parsing JSON
Time 510ms:  user1 is ready (actual object, not a promise)
Time 510ms:  NOW start fetch('/api/user/2')  ← Didn't start until user1 was done!
Time 1010ms: Response 2 arrives, start parsing JSON
Time 1020ms: user2 is ready
Time 1020ms: console.log runs
```

**Total time: ~1020ms** (sequential - one after another)

After `await`, you have the **real value**, not a promise or future. That's why this works:
```javascript
const user = await fetchUser(1);
console.log(user.name);  // Works! user is the actual object, not a promise
```

---

### Q2: What does "parallel" mean in Promise.all if there's only one thread?

**Great catch!** You're right — JavaScript code runs on ONE thread. But here's the key insight:

**Network requests are NOT handled by the JavaScript thread.**

When you call `fetch()`, JavaScript tells the **browser** (or Node.js) to make the request. The browser has its own threads for network I/O. JavaScript just says "let me know when it's done" and continues.

#### The Difference Visualized

**Sequential (multiple awaits):**
```javascript
const user1 = await fetch('/api/user/1').then(r => r.json());
const user2 = await fetch('/api/user/2').then(r => r.json());
const user3 = await fetch('/api/user/3').then(r => r.json());
```

```
JS Thread:     [fetch1]----[wait]----[fetch2]----[wait]----[fetch3]----[wait]----[done]
Browser Net:   =========                =========                =========
                 500ms                    500ms                    500ms
                                                                 
Total: 1500ms (500 + 500 + 500)
```

**Parallel (Promise.all):**
```javascript
const promise1 = fetch('/api/user/1').then(r => r.json());  // Started!
const promise2 = fetch('/api/user/2').then(r => r.json());  // Started!
const promise3 = fetch('/api/user/3').then(r => r.json());  // Started!

const [user1, user2, user3] = await Promise.all([promise1, promise2, promise3]);
```

```
JS Thread:     [start all 3]----[wait for slowest]----[done]
Browser Net:   =========
               =========
               =========
                 500ms (all happening at same time in browser!)
                 
Total: ~500ms (only as slow as the slowest one)
```

#### Why This Works

1. **JavaScript thread**: Runs your code, handles callbacks
2. **Browser/Node threads**: Handle I/O (network, files, timers)

When you call `fetch()`:
- JS tells browser: "Make this network request"
- JS **immediately continues** to the next line
- Browser's network thread does the actual HTTP request
- When response arrives, browser puts a callback in JS's queue
- JS picks it up and runs your `.then()` or resolves your `await`

**So "parallel" means:**
- All requests are **initiated** at the same time
- The **browser** handles them concurrently (it has multiple threads)
- JS just waits for all responses to come back

#### Proof with Timing

```javascript
async function sequential() {
    console.time('sequential');
    
    await fetch('https://jsonplaceholder.typicode.com/users/1');
    await fetch('https://jsonplaceholder.typicode.com/users/2');
    await fetch('https://jsonplaceholder.typicode.com/users/3');
    
    console.timeEnd('sequential');  // ~900ms (300ms × 3)
}

async function parallel() {
    console.time('parallel');
    
    await Promise.all([
        fetch('https://jsonplaceholder.typicode.com/users/1'),
        fetch('https://jsonplaceholder.typicode.com/users/2'),
        fetch('https://jsonplaceholder.typicode.com/users/3')
    ]);
    
    console.timeEnd('parallel');  // ~300ms (just the slowest one)
}
```

#### So Is It "True" Parallel?

- **JavaScript code**: Runs on one thread (not parallel)
- **I/O operations**: Handled by browser threads (actually parallel)
- **Promise.all**: Lets you start multiple I/O operations before waiting

It's **concurrent I/O**, not parallel computation. But for practical purposes (fetching multiple APIs), the effect is the same — things happen "at the same time" and you save real time.

---

### Q3: What exactly does "await doesn't block" mean?

You're right to be confused! Let me be precise:

**`await` DOES pause/block** → the current async function  
**`await` does NOT block** → everything else (UI, events, other code)

#### What Gets Blocked vs What Doesn't

```javascript
async function loadData() {
    console.log('A: Starting fetch');
    const response = await fetch('/api/data');  // ⏸️ THIS FUNCTION pauses here
    console.log('B: Got response');             // Waits for await to finish
}

loadData();
console.log('C: This runs IMMEDIATELY!');       // Doesn't wait for loadData!
```

**Output:**
```
A: Starting fetch
C: This runs IMMEDIATELY!   ← Didn't wait!
B: Got response             ← Appears later when fetch completes
```

The `await` paused `loadData()`, but the code OUTSIDE continued running.

---

#### Real Example: UI Stays Responsive

```html
<button id="fetchBtn">Fetch Data (takes 3 seconds)</button>
<button id="clickBtn">Click Me Anytime</button>
<div id="output"></div>

<script>
const fetchBtn = document.getElementById('fetchBtn');
const clickBtn = document.getElementById('clickBtn');
const output = document.getElementById('output');

// This function has await - it "blocks" internally
fetchBtn.addEventListener('click', async function() {
    output.textContent = 'Loading...';
    
    // Simulate slow API (3 seconds)
    await new Promise(resolve => setTimeout(resolve, 3000));
    
    output.textContent = 'Data loaded!';
});

// This still works while the other is "waiting"!
clickBtn.addEventListener('click', function() {
    alert('I still work! UI is not frozen.');
});
</script>
```

**What happens:**
1. Click "Fetch Data" → shows "Loading..."
2. The async function hits `await` and pauses
3. **BUT** you can STILL click the other button! UI is responsive!
4. After 3 seconds, "Data loaded!" appears

If `await` blocked EVERYTHING, you couldn't click anything for 3 seconds. But you can!

---

#### Compare to ACTUAL Blocking (Synchronous)

```javascript
// ❌ THIS BLOCKS EVERYTHING - BAD!
function blockEverything() {
    const start = Date.now();
    while (Date.now() - start < 3000) {
        // Busy loop for 3 seconds
    }
    console.log('Done blocking');
}

blockEverything();
console.log('This waits 3 seconds too!');
// UI is FROZEN - can't click anything!
```

```javascript
// ✅ THIS ONLY BLOCKS THE ASYNC FUNCTION - GOOD!
async function asyncWait() {
    await new Promise(resolve => setTimeout(resolve, 3000));
    console.log('Done waiting');
}

asyncWait();
console.log('This runs IMMEDIATELY!');
// UI stays responsive - can click, scroll, etc.
```

---

#### Multiple Async Functions Run "Together"

```javascript
async function task1() {
    console.log('Task 1: Start');
    await new Promise(r => setTimeout(r, 2000));
    console.log('Task 1: End');
}

async function task2() {
    console.log('Task 2: Start');
    await new Promise(r => setTimeout(r, 1000));
    console.log('Task 2: End');
}

// Start both at the same time
task1();
task2();
console.log('Both tasks started!');
```

**Output:**
```
Task 1: Start
Task 2: Start
Both tasks started!
Task 2: End       ← After 1 second
Task 1: End       ← After 2 seconds
```

Each function's `await` only pauses ITSELF. They run concurrently!

---

#### Summary Table

| Scenario | Blocked? |
|----------|----------|
| Code INSIDE the same async function (after await) | ✅ Yes, waits |
| Code OUTSIDE the async function | ❌ No, runs immediately |
| Other async functions | ❌ No, they continue |
| UI interactions (clicks, scroll) | ❌ No, stays responsive |
| Event listeners | ❌ No, still fire |
| Timers (setTimeout, setInterval) | ❌ No, still run |

**Think of it this way:** `await` is like telling ONE person to wait in line. Everyone else can still move around freely.

---

### Q4: Must async functions ALWAYS be called with await?

**NO!** You can call an async function without `await`. It's a choice.

#### What Happens Either Way

```javascript
async function fetchUser() {
    const response = await fetch('/api/user');
    return response.json();
}
```

**With await** — You wait for the result:
```javascript
async function main() {
    const user = await fetchUser();  // Pauses until user is ready
    console.log(user.name);          // user is the actual data
}
```

**Without await** — It starts running but you don't wait:
```javascript
function main() {
    const promise = fetchUser();     // Starts immediately, returns Promise
    console.log(promise);            // Promise { <pending> } — not the data!
    
    // The function IS running, you just didn't wait for it
}
```

#### When to Use Each

| Situation | Use `await`? | Example |
|-----------|--------------|---------|
| You need the result NOW | ✅ Yes | `const user = await getUser()` |
| Fire and forget (don't care when it finishes) | ❌ No | `logAnalytics()` — just let it run |
| Start multiple tasks at once | ❌ No (at first) | See below |
| Sequential operations | ✅ Yes | Each step needs previous result |

#### This Is How Concurrent Execution Works!

Remember the example with multiple async functions running "together"? That only works because we DON'T await immediately:

```javascript
async function task1() {
    await new Promise(r => setTimeout(r, 2000));
    console.log('Task 1 done');
}

async function task2() {
    await new Promise(r => setTimeout(r, 1000));
    console.log('Task 2 done');
}

// ❌ Sequential - slow (3 seconds total)
await task1();    // Wait 2 seconds
await task2();    // Then wait 1 more second

// ✅ Concurrent - fast (2 seconds total)
task1();          // Start task1, don't wait
task2();          // Start task2, don't wait
// Both run at the same time!

// ✅ Concurrent + wait for both
const p1 = task1();  // Start, get promise
const p2 = task2();  // Start, get promise
await Promise.all([p1, p2]);  // Now wait for both
```

#### What Does an Async Function Return?

An async function ALWAYS returns a Promise, whether you await it or not:

```javascript
async function getValue() {
    return 42;
}

// Without await:
const result1 = getValue();
console.log(result1);  // Promise { 42 } — it's a Promise!

// With await:
const result2 = await getValue();
console.log(result2);  // 42 — it's the actual value!

// With .then():
getValue().then(value => {
    console.log(value);  // 42
});
```

#### Common Pattern: Call Without Await, Handle Later

```javascript
async function loadAllData() {
    // Start all fetches at once (no await yet)
    const userPromise = fetchUser();
    const postsPromise = fetchPosts();
    const commentsPromise = fetchComments();
    
    // Now wait for all of them
    const user = await userPromise;
    const posts = await postsPromise;
    const comments = await commentsPromise;
    
    return { user, posts, comments };
}
```

This is faster than:
```javascript
// ❌ Slow - sequential
const user = await fetchUser();        // Wait...
const posts = await fetchPosts();      // Then wait...
const comments = await fetchComments(); // Then wait...
```

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|-------------------------|
| `await` blocks everything | It only pauses the async function, not the whole page |
| Async functions MUST be called with await | No! You can call them without await to start them without waiting |
| Callbacks are bad | They're fine for simple cases; Promises/await are better for complex flows |
| `async` makes code faster | It makes code *manageable*, not faster |
| You must use try/catch | You can use `.catch()` on the returned promise instead |
| Promise.all runs JS code in parallel | It starts I/O operations together; browser handles them concurrently |
| Multiple awaits are the same as Promise.all | No! Sequential awaits wait one-by-one; Promise.all initiates all at once |

---

## When to Use What

| Situation | Use |
|-----------|-----|
| Simple one-time callback | Callback is fine |
| Event listeners | Callbacks (addEventListener) |
| API calls, file operations | Promises or Async/Await |
| Multiple sequential async ops | Async/Await |
| Multiple parallel async ops | Promise.all with await |
| Library/API design | Return Promises |

---

## Practice Questions

1. What are the three states of a Promise?
2. What does `await` do?
3. How do you handle errors with async/await?
4. How do you run multiple promises in parallel?

<details>
<summary>Click to reveal answers</summary>

1. Pending, Fulfilled (resolved), Rejected
2. Pauses the async function until the Promise resolves, then returns the result
3. Wrap in try/catch block
4. `Promise.all([promise1, promise2, promise3])` with await

</details>

---

## Key Takeaways

- JavaScript is single-threaded but handles async via callbacks, promises, and async/await
- **Callbacks**: Pass a function to run later (can lead to "callback hell")
- **Promises**: Objects representing future values (chainable with `.then()`)
- **Async/Await**: Syntactic sugar making async code look synchronous
- Use `try/catch` for error handling with async/await
- Use `Promise.all()` to run multiple operations in parallel

---

## JavaScript vs C# Async/Await — Key Differences

If you're coming from C# (or plan to learn it), here's how async/await differs:

### The Fundamental Difference: Threading Model

| Aspect | JavaScript | C# |
|--------|------------|-----|
| **Threading** | Single-threaded | Multi-threaded |
| **Async return type** | `Promise<T>` | `Task<T>` or `ValueTask<T>` |
| **Keyword placement** | `async function name()` | `async Task MethodName()` |
| **Parallel CPU work** | ❌ Not possible | ✅ True parallelism with multiple cores |

### Must You Await? — Different Rules!

**JavaScript — Awaiting is OPTIONAL:**
```javascript
async function fetchUser() {
    return await fetch('/api/user').then(r => r.json());
}

// ✅ Both are valid in JavaScript:
fetchUser();              // Fire and forget - no warning, runs fine
const user = await fetchUser();  // Wait for result
```

**C# — Awaiting is EXPECTED:**
```csharp
async Task<User> FetchUserAsync() {
    return await httpClient.GetFromJsonAsync<User>("/api/user");
}

// ⚠️ In C#:
FetchUserAsync();              // Compiler Warning CS4014!
var user = await FetchUserAsync();  // ✅ Correct way
_ = FetchUserAsync();          // ✅ Explicit discard (tells compiler you know)
```

### Why C# Warns You

In C#, not awaiting can cause serious problems:

```csharp
// ❌ DANGEROUS in C#
async Task ProcessOrder() {
    SaveToDatabase();  // If this throws, exception is LOST
    SendEmail();       // Resources might not dispose properly
}

// ✅ SAFE in C#
async Task ProcessOrder() {
    await SaveToDatabase();  // Exceptions propagate
    await SendEmail();       // Proper cleanup on failure
}
```

| What Happens | JavaScript | C# |
|--------------|------------|-----|
| Unhandled exception | Logged to console | Can crash app / silently lost |
| Resource cleanup | Usually fine | May leak if not awaited |
| Compiler feedback | None | Warning CS4014 |

### Concurrency: Similar Concept, Different Reality

**JavaScript — Concurrent I/O Only:**
```javascript
// These run "concurrently" but on ONE thread
// Browser handles network I/O in parallel
const p1 = fetch('/api/1');
const p2 = fetch('/api/2');
const [r1, r2] = await Promise.all([p1, p2]);

// ❌ Cannot do true parallel CPU work
// This would freeze the browser:
for (let i = 0; i < 1000000000; i++) { /* blocks everything */ }
```

**C# — True Parallelism Possible:**
```csharp
// Concurrent I/O (similar to JavaScript)
var task1 = httpClient.GetStringAsync("/api/1");
var task2 = httpClient.GetStringAsync("/api/2");
await Task.WhenAll(task1, task2);  // Like Promise.all()

// ✅ True parallel CPU work (JavaScript CAN'T do this)
await Task.Run(() => HeavyCpuWork());  // Runs on thread pool

Parallel.ForEach(items, item => {
    ProcessItem(item);  // Uses multiple CPU cores!
});
```

### Fire-and-Forget Pattern

**JavaScript — Just call it:**
```javascript
// ✅ Totally fine and common
logAnalytics();  // Don't care when it finishes
sendNotification();

async function handleClick() {
    updateUI();
    saveToServer();  // Fire and forget
}
```

**C# — Needs explicit handling:**
```csharp
// ⚠️ Generates warning
LogAnalytics();
SendNotification();

// ✅ Explicit ways to fire-and-forget:
_ = LogAnalytics();  // Discard operator
Task.Run(() => SendNotification());  // Background task

// ✅ Or create a helper:
public static async void FireAndForget(this Task task) {
    try { await task; }
    catch (Exception ex) { Logger.LogError(ex); }
}

// Usage:
SendNotification().FireAndForget();
```

### Syntax Comparison

| Feature | JavaScript | C# |
|---------|------------|-----|
| Declare async function | `async function name() {}` | `async Task MethodName() {}` |
| Async arrow/lambda | `const fn = async () => {}` | `Func<Task> fn = async () => {}` |
| Wait for promise/task | `await promise` | `await task` |
| Wait for multiple | `await Promise.all([...])` | `await Task.WhenAll(...)` |
| Race (first wins) | `await Promise.race([...])` | `await Task.WhenAny(...)` |
| Create resolved | `Promise.resolve(value)` | `Task.FromResult(value)` |
| Create rejected | `Promise.reject(error)` | `Task.FromException(ex)` |
| Delay/sleep | `await new Promise(r => setTimeout(r, 1000))` | `await Task.Delay(1000)` |

### The Event Loop vs Thread Pool

**JavaScript:**
```
┌─────────────────────────────────────────────┐
│              Single JS Thread               │
│  [Your Code] → [Event Loop] → [Callbacks]   │
└─────────────────────────────────────────────┘
                     ↓ I/O requests
┌─────────────────────────────────────────────┐
│         Browser/Node.js (C++ threads)       │
│  Handles: Network, File I/O, Timers         │
└─────────────────────────────────────────────┘
```

**C#:**
```
┌─────────────────────────────────────────────┐
│              Thread Pool                     │
│  [Thread 1] [Thread 2] [Thread 3] [...]     │
│  Your async code can run on ANY thread      │
└─────────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────┐
│         I/O Completion Ports (OS)           │
│  Handles: Network, File I/O efficiently     │
└─────────────────────────────────────────────┘
```

### Summary: When Transitioning Between Languages

| If you're used to... | Watch out for... |
|---------------------|------------------|
| **JS → C#** | Always await (or explicitly discard). Exceptions are serious. |
| **C# → JS** | It's OK to not await. Single thread means no true parallelism. |

### Key Takeaway

- **JavaScript**: Single-threaded, `await` is optional, concurrent I/O via browser
- **C#**: Multi-threaded, `await` is expected, true parallelism possible

Both use `async/await` syntax but the underlying models are fundamentally different!

---

## Things to Revisit

- The event loop (how JS actually handles async under the hood)
- Promise.allSettled(), Promise.any()
- Top-level await in modules
- AbortController for cancelling fetch requests

## One-Sentence Summary

Async JavaScript lets you handle time-consuming operations without freezing the page, evolving from callbacks to promises to the clean async/await syntax.

---

*Last reviewed: 2026-01-13*

