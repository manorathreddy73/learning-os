# Session 02 — Async JavaScript & DOM Mastery

**Date**: 2026-01-13  
**Duration**: ~45 minutes  
**Focus**: Callbacks, Promises, Async/Await, and DOM manipulation

---

## Session Goals

- [x] Understand the async problem in JavaScript
- [x] Learn callbacks and "callback hell"
- [x] Master Promises and chaining
- [x] Use async/await for clean async code
- [x] Understand the DOM tree structure
- [x] Select, modify, create, and remove elements

---

## Q&A Log

### Question 1
> I have completed the first 3 units of JavaScript, now continue with next

**Answer:**

Continued with two major topics:

**Async JavaScript (Unit 4)** — How JS handles operations that take time:
- **Callbacks**: Pass a function to run when something finishes
- **Promises**: Objects representing future values (pending → fulfilled/rejected)
- **Async/Await**: Modern syntax that makes async code look synchronous

The evolution: Callbacks → Promises → Async/Await (each cleaner than the last)

**DOM Mastery (Unit 5)** — Controlling the webpage:
- The DOM is how JavaScript sees HTML as a tree of objects
- Select elements: `querySelector`, `querySelectorAll`, `getElementById`
- Modify content: `textContent`, `innerHTML`, `value`
- Manage classes: `classList.add()`, `.remove()`, `.toggle()`
- Create elements: `createElement()` + `appendChild()`
- Remove elements: `element.remove()`

---

## Key Insights from This Session

- JavaScript is single-threaded but handles async through callbacks/promises
- "Callback hell" is solved by Promise chaining and async/await
- `await` only pauses the async function, not the whole page
- The DOM is a tree—every HTML element is a node
- Use `textContent` for safety, `innerHTML` for parsing HTML
- Batch DOM operations with fragments for performance

## Misconceptions Corrected

- What I thought: `await` blocks everything
- What's actually true: It only pauses the current async function

---

## Follow-up Q&A

### Question: Do multiple awaits assume future values?
> If there are multiple awaits and after await we use the response, will it assume the future value?

**Answer:** No! Each `await` actually WAITS for the previous line to complete. After `await`, you have the real resolved value, not a promise. So `const user = await fetchUser()` means `user` is the actual object, and you can immediately do `user.name`.

### Question: What does "parallel" mean in Promise.all with only one thread?
> It's not the same as calling multiple await and using them at last, right?

**Answer:** Correct, they're different!
- **Sequential awaits**: Each request starts only AFTER the previous one completes (slow)
- **Promise.all**: All requests START immediately, then you wait for all to finish (fast)

JavaScript IS single-threaded, but network requests are handled by the browser's threads. When you call `fetch()`, the browser does the HTTP work in parallel. Promise.all lets you initiate multiple requests before waiting, so they run concurrently in the browser.

### Question: What exactly doesn't get blocked by await?
> When there is await it stops for the response, so what kind of situations does it NOT block?

**Answer:** `await` blocks the CURRENT async function, but NOT:
- Code outside the async function (runs immediately)
- Other async functions (they continue running)
- UI interactions (clicks, scrolling still work)
- Event listeners (still fire normally)
- Timers (setTimeout/setInterval keep running)

Example: If you click a button that runs an async function with `await`, you can still click OTHER buttons while waiting. The page doesn't freeze. Only that ONE function pauses internally.

### Question: Must async functions always be called with await?
> I thought async functions should always be called with await, like `await x()` not `x()`

**Answer:** No! You have a choice:
- **With await**: You pause and wait for the result → `const user = await getUser()`
- **Without await**: It starts running, returns a Promise, you don't wait → `getUser()` 

Calling WITHOUT await is how you run multiple async functions concurrently:
```javascript
task1();  // Starts, doesn't wait
task2();  // Starts, doesn't wait
// Both running at the same time!
```

An async function ALWAYS returns a Promise. `await` just unwraps it to get the actual value.

### Question: Is C# async/await different from JavaScript?
> In backend C# it's different?

**Answer:** Yes, significantly different!

| Aspect | JavaScript | C# |
|--------|------------|-----|
| Threading | Single-threaded | Multi-threaded |
| Must await? | Optional, no warnings | Expected, compiler warns |
| Not awaiting | Fine, common pattern | Dangerous, exceptions can be lost |
| Parallel CPU | ❌ Not possible | ✅ True parallelism |
| Return type | Promise | Task |

**Key differences:**
1. **C# warns you** if you don't await — JavaScript doesn't care
2. **C# can use multiple CPU cores** — JavaScript is stuck on one thread
3. **In C#, not awaiting can lose exceptions** — In JS they just go to console
4. **C# needs explicit discard `_ = Method()`** — JS fire-and-forget is normal

## What Clicked Today

> Async/await is just Promises with nicer syntax. The same `.then()` chain becomes top-to-bottom code that looks synchronous but isn't.

---

## Progress Update

| Unit | Topic | Status |
|------|-------|--------|
| 01 | Events | ✅ Complete |
| 02 | AJAX | ✅ Complete |
| 03 | jQuery | ✅ Complete |
| 04 | Async JavaScript | ✅ Complete |
| 05 | DOM Mastery | ✅ Complete |
| 06 | ES6+ Modern JS | 🔴 Next |
| 07 | Advanced Concepts | 🔴 Coming |

---

## Next Session

- [ ] ES6+ features (arrow functions, destructuring, modules)
- [ ] Advanced concepts (closures, prototypes)
- [ ] Practice exercises

---

## Self-Rating

How well do I understand today's material?

- [ ] 🔴 Still confused
- [ ] 🟡 Getting there
- [ ] 🟢 Solid understanding
- [ ] ⭐ Could teach this

---

*Session completed: 2026-01-13*

