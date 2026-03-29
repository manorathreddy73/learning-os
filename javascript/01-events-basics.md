# JavaScript Events — The Basics

> How JavaScript knows when something happens on your webpage.

---

## Overview

Imagine you're a waiter at a restaurant. You don't just randomly bring food to tables—
you **wait for customers to signal** they need something. A raised hand, a wave, calling you over.

JavaScript events work exactly the same way. Your code **waits and listens** for things
to happen, and then **responds** when they do.

---

## Core Explanation

### The Basic Idea

An **event** is just "something that happened." 

In real life:
- Someone knocked on your door → event!
- Your phone buzzed → event!
- You clicked a link → event!

In JavaScript:
- User clicked a button → `click` event
- User typed in a text box → `input` event
- Page finished loading → `load` event
- Mouse moved over something → `mouseover` event

### The Three Parts of Event Handling

Every event interaction has three parts:

```
1. THE TARGET     →  What thing are we watching?  (a button, a link, etc.)
2. THE EVENT      →  What are we waiting for?     (click, hover, typing, etc.)
3. THE RESPONSE   →  What do we do when it happens? (show message, change color, etc.)
```

### How to "Listen" for Events

Think of it like setting up a security camera. You:
1. Point the camera at something (the target)
2. Tell it what to watch for (the event)
3. Set up what happens when it sees something (the response)

In JavaScript, we use `addEventListener`:

```javascript
// The pattern:
target.addEventListener('eventName', whatToDo);

// Real example:
button.addEventListener('click', function() {
    alert('You clicked the button!');
});
```

Let me break this down:
- `button` → the thing we're watching (the target)
- `'click'` → what we're waiting for (the event)
- `function() { ... }` → what to do when it happens (the response)

---

## Examples

### Example 1: Click a Button, Show a Message

**The HTML:**
```html
<button id="myButton">Click Me!</button>
```

**The JavaScript:**
```javascript
// Step 1: Find the button on the page
const button = document.getElementById('myButton');

// Step 2: Tell it to listen for clicks
button.addEventListener('click', function() {
    // Step 3: This runs when clicked
    alert('Hello! You clicked the button!');
});
```

**What happens:** Click the button → popup appears saying "Hello!"

---

### Example 2: Type in a Box, See It Live

**The HTML:**
```html
<input type="text" id="nameInput" placeholder="Type your name">
<p id="output">Your name will appear here</p>
```

**The JavaScript:**
```javascript
const input = document.getElementById('nameInput');
const output = document.getElementById('output');

// Listen for typing (the 'input' event fires on every keystroke)
input.addEventListener('input', function() {
    // Whatever they typed goes into the paragraph
    output.textContent = 'Hello, ' + input.value + '!';
});
```

**What happens:** As you type "John", the paragraph updates live:
- Type "J" → "Hello, J!"
- Type "Jo" → "Hello, Jo!"
- Type "John" → "Hello, John!"

---

### Example 3: Hover to Change Color

**The HTML:**
```html
<div id="box" style="width: 100px; height: 100px; background: blue;"></div>
```

**The JavaScript:**
```javascript
const box = document.getElementById('box');

// When mouse enters the box
box.addEventListener('mouseenter', function() {
    box.style.background = 'red';
});

// When mouse leaves the box
box.addEventListener('mouseleave', function() {
    box.style.background = 'blue';
});
```

**What happens:** Blue box turns red when you hover, blue again when you leave.

---

## Common Events You'll Use

| Event | When It Fires | Common Use |
|-------|---------------|------------|
| `click` | User clicks something | Buttons, links, toggles |
| `dblclick` | User double-clicks | Special actions |
| `input` | User types/changes input | Live search, validation |
| `change` | Input loses focus after change | Form fields, dropdowns |
| `submit` | Form is submitted | Form handling |
| `keydown` | Key is pressed down | Keyboard shortcuts |
| `keyup` | Key is released | After typing |
| `mouseenter` | Mouse enters element | Hover effects |
| `mouseleave` | Mouse leaves element | Hover effects |
| `mousemove` | Mouse moves over element | Tracking, games |
| `scroll` | Page/element is scrolled | Infinite scroll, animations |
| `load` | Page/image finishes loading | Initialize app |
| `focus` | Element gets focus | Form field highlighting |
| `blur` | Element loses focus | Validation |

---

## The Event Object — Getting Details

When an event happens, JavaScript gives you an **event object** with details.
It's like a witness report: "Here's exactly what happened."

```javascript
button.addEventListener('click', function(event) {
    // 'event' contains info about what happened
    
    console.log(event.type);        // "click"
    console.log(event.target);      // the button element
    console.log(event.clientX);     // X position of mouse when clicked
    console.log(event.clientY);     // Y position of mouse when clicked
});
```

**Keyboard example:**
```javascript
document.addEventListener('keydown', function(event) {
    console.log('You pressed: ' + event.key);
    
    if (event.key === 'Enter') {
        console.log('You hit Enter!');
    }
    
    if (event.key === 'Escape') {
        console.log('You hit Escape!');
    }
});
```

---

## Preventing Default Behavior

Some elements have built-in behaviors:
- Links navigate to URLs
- Forms submit and reload the page
- Right-click shows a menu

You can **stop** these defaults:

```javascript
// Stop a link from navigating
link.addEventListener('click', function(event) {
    event.preventDefault();  // Don't go to the URL!
    console.log('Link clicked but not followed');
});

// Stop a form from submitting normally
form.addEventListener('submit', function(event) {
    event.preventDefault();  // Don't reload the page!
    console.log('Form submitted via JavaScript instead');
    // Now you can handle it with AJAX (coming in next lesson!)
});
```

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|-------------------------|
| Events run once | Events fire every time the action happens |
| You need jQuery for events | Vanilla JS `addEventListener` works great |
| Events are complicated | They're just "when X happens, do Y" |
| You can only have one event per element | You can add many listeners to one element |

---

## Practice Questions

1. What are the three parts of event handling?
2. What method do you use to listen for events?
3. How do you stop a form from reloading the page when submitted?
4. What event fires every time you type a character?

<details>
<summary>Click to reveal answers</summary>

1. Target (what to watch), Event (what to wait for), Response (what to do)
2. `addEventListener('eventName', function)`
3. `event.preventDefault()` inside the submit event handler
4. The `input` event

</details>

---

## Try It Yourself

Create an HTML file and paste this:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Event Practice</title>
</head>
<body>
    <button id="btn">Click me!</button>
    <input type="text" id="textInput" placeholder="Type here">
    <p id="display">Waiting for events...</p>

    <script>
        const btn = document.getElementById('btn');
        const input = document.getElementById('textInput');
        const display = document.getElementById('display');

        // Try adding your own event listeners here!
        
        btn.addEventListener('click', function() {
            display.textContent = 'Button was clicked!';
        });

        input.addEventListener('input', function() {
            display.textContent = 'You typed: ' + input.value;
        });
    </script>
</body>
</html>
```

Open it in your browser and experiment!

---

## Key Takeaways

- Events are just "something happened" signals
- Use `addEventListener` to respond to events
- The event object gives you details about what happened
- `event.preventDefault()` stops default browser behavior
- You can listen for clicks, typing, hovering, scrolling, and much more

## Things to Revisit

- Event bubbling and capturing (advanced event flow)
- Event delegation (efficient way to handle many elements)
- Removing event listeners

## One-Sentence Summary

Events let your JavaScript code wait for and respond to things users do on your webpage, like clicking, typing, or hovering.

---

*Last reviewed: 2026-01-12*

