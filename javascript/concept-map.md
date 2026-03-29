# Concept Map — JavaScript

> How the topics in this folder connect to each other.

---

## Overview Diagram

```
                         ┌─────────────────────────┐
                         │   JavaScript Runtime     │
                         │  (Single-threaded + EL)  │
                         └────────────┬─────────────┘
                                      │
              ┌───────────────────────┼────────────────────────┐
              ▼                       ▼                        ▼
    ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
    │  Synchronous JS  │   │  Async JS        │   │  DOM & Events    │
    │  Scope, Closures │   │  Callbacks →     │   │  Event Loop      │
    │  this, Prototypes│   │  Promises →      │   │  Bubbling        │
    │  ES6 features    │   │  async/await     │   │  Delegation      │
    └────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘
             │                      │                       │
             └──────────────────────┴───────────────────────┘
                                    │
                                    ▼
                        ┌──────────────────────┐
                        │   Browser APIs       │
                        │  fetch / AJAX        │
                        │  jQuery (DOM utils)  │
                        └──────────────────────┘
```

---

## Concept Relationships

### Core Concepts

| Concept | Depends On | Leads To | File |
|---------|------------|----------|------|
| Events | DOM structure | AJAX, jQuery | `01-events-basics.md` |
| AJAX / fetch | Events, async basics | Async JS | `02-ajax-explained.md` |
| jQuery | Events, DOM | AJAX via jQuery | `03-jquery-intro.md` |
| Callbacks | Functions, scope | Promises | `04-async-javascript.md` |
| Promises | Callbacks | async/await | `04-async-javascript.md` |
| async/await | Promises | Modern API patterns | `04-async-javascript.md` |
| DOM selection/manipulation | HTML structure | Events, jQuery | `05-dom-mastery.md` |
| let/const, arrow functions | var/function basics | Closures, this | `06-es6-modern-js.md` |
| Closures | Scope chain | Module pattern, factories | `07-advanced-concepts.md` |
| `this` keyword | Function calls, context | Prototype, arrow functions | `07-advanced-concepts.md` |
| Prototypes | Objects, inheritance | Classes (ES6 sugar) | `07-advanced-concepts.md` |

---

## How They Connect

### The async chain

```
Problem: JavaScript is single-threaded but needs to wait for I/O
    │
    ▼
Callbacks — solve it, but nest badly ("callback hell")
    │
    ▼
Promises — represent future values, chain with .then()
    │
    ▼
async/await — syntactic sugar over Promises; reads synchronously
    │
    ▼
fetch() — the modern API built on Promises (AJAX without XMLHttpRequest)
```

### The scope/closure chain

```
var (function-scoped) — confusing in loops and callbacks
    │
    ▼
let/const (block-scoped) — solves var loop trap
    │
    ▼
Scope chain — inner functions can access outer variables
    │
    ▼
Closures — functions that "remember" their defining scope
    │
    ▼
Module pattern — use closures to create private state
```

### The `this` problem chain

```
Regular functions — `this` depends on call site (unpredictable in callbacks)
    │
    ▼
Arrow functions — lexically bind `this` (inherit from enclosing scope)
    │
    ▼
.bind() / .call() / .apply() — explicitly control `this`
    │
    ▼
Classes — `this` is always the instance (constructor functions with syntax sugar)
```

---

## Learning Sequence

```
Start Here
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ 1. EVENTS & DOM (Files 01, 05)                        │
│    - addEventListener, event types                    │
│    - querySelector, classList manipulation             │
│    - Event bubbling and delegation                    │
└───────────────────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ 2. ASYNC & FETCH (Files 02, 04)                       │
│    - fetch() and response handling                    │
│    - Callbacks → Promises → async/await              │
│    - Error handling in async code                     │
└───────────────────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ 3. MODERN SYNTAX (File 06)                            │
│    - let/const, arrow functions, destructuring        │
│    - Template literals, spread operator               │
│    - Classes (syntactic sugar over prototypes)        │
└───────────────────────────────────────────────────────┘
    │
    ▼
┌───────────────────────────────────────────────────────┐
│ 4. DEEP CONCEPTS (File 07)                            │
│    - Scope chain, closures                            │
│    - this keyword in all contexts                     │
│    - Prototype chain and inheritance                  │
└───────────────────────────────────────────────────────┘
```

---

## Key Terms Quick Reference

| Term | Definition | First Seen |
|------|------------|------------|
| Event listener | A function waiting for a specific event on an element | `01-events-basics.md` |
| Event bubbling | Events propagate up through parent elements | `01-events-basics.md` |
| Event delegation | One parent listener handles events from many children | `01-events-basics.md` |
| AJAX | Making HTTP requests without reloading the page | `02-ajax-explained.md` |
| Callback | A function passed to another function to call later | `04-async-javascript.md` |
| Promise | An object representing a future value (pending/fulfilled/rejected) | `04-async-javascript.md` |
| async/await | Syntax for writing Promise-based code that reads synchronously | `04-async-javascript.md` |
| Scope chain | JS looks for variables from inner to outer scope | `07-advanced-concepts.md` |
| Closure | A function that retains access to its defining scope's variables | `07-advanced-concepts.md` |
| Prototype chain | Objects delegate property lookups to their prototype | `07-advanced-concepts.md` |

---

## External Connections

- **Databases topic**: `fetch()` is how frontend JavaScript talks to backend APIs that read/write databases
- **Kafka topic**: Event-driven thinking in JavaScript (listen → react) maps conceptually to producers and consumers in Kafka

---

## Gaps to Fill

- [ ] Error boundaries — how to structure error handling across an async call chain
- [ ] Modules (import/export) — not covered in current files
- [ ] Web APIs beyond fetch: localStorage, WebSockets, Web Workers

---

*Last updated: 2026-03-29*
