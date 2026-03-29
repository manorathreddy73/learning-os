# jQuery — Write Less, Do More

> The library that made JavaScript bearable (and why it still matters).

---

## Overview

In the mid-2000s, JavaScript was a nightmare. Every browser did things differently.
Writing cross-browser code was painful. Then **jQuery** arrived and changed everything.

Its motto: **"Write less, do more."**

jQuery made selecting elements, handling events, animations, and AJAX incredibly simple
with a consistent API that worked everywhere.

---

## Core Explanation

### What jQuery Is

jQuery is a **JavaScript library**—a file of pre-written JavaScript code that you include in your page. It gives you shortcuts and handles browser differences automatically.

### The $ Symbol

jQuery uses `$` as its main function. When you see `$`, that's jQuery.

```javascript
// These are the same:
jQuery('#myButton')
$('#myButton')
```

### Why jQuery Was Revolutionary

**Selecting elements before jQuery:**
```javascript
// Vanilla JS (verbose)
document.getElementById('myId')
document.getElementsByClassName('myClass')
document.querySelector('.myClass')
```

**With jQuery:**
```javascript
// Short, CSS-like selectors
$('#myId')      // by ID
$('.myClass')   // by class
$('button')     // by tag
$('ul li a')    // any CSS selector works!
```

### Setting Up jQuery

Add this to your HTML `<head>`:
```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
```

Or download it and include locally:
```html
<script src="jquery-3.7.1.min.js"></script>
```

---

## jQuery Basics

### Selecting Elements

```javascript
$('#header')           // Element with id="header"
$('.btn')              // All elements with class="btn"
$('p')                 // All <p> elements
$('ul li')             // All <li> inside <ul>
$('input[type="text"]') // All text inputs
$('.box:first')        // First element with class "box"
$('.box:last')         // Last element with class "box"
```

### Getting & Setting Content

```javascript
// GET text content
$('#title').text()              // Returns: "Hello World"

// SET text content
$('#title').text('New Title')   // Changes it to "New Title"

// GET HTML content
$('#container').html()          // Returns: "<p>Some <b>HTML</b></p>"

// SET HTML content
$('#container').html('<p>New HTML</p>')

// GET input value
$('#email').val()               // Returns what's typed in the input

// SET input value
$('#email').val('test@email.com')
```

### Changing CSS

```javascript
// Get a CSS property
$('#box').css('color')                    // Returns: "red"

// Set a CSS property
$('#box').css('color', 'blue')

// Set multiple properties
$('#box').css({
    'color': 'blue',
    'font-size': '20px',
    'background': 'yellow'
});
```

### Adding/Removing Classes

```javascript
$('#box').addClass('active')      // Add a class
$('#box').removeClass('active')   // Remove a class
$('#box').toggleClass('active')   // Add if missing, remove if present
$('#box').hasClass('active')      // Returns true/false
```

---

## jQuery Events

Remember events from the first lesson? jQuery makes them even simpler:

### Click Events

```javascript
// Vanilla JS
document.getElementById('btn').addEventListener('click', function() {
    alert('Clicked!');
});

// jQuery (shorter)
$('#btn').click(function() {
    alert('Clicked!');
});

// Or using .on() (more flexible)
$('#btn').on('click', function() {
    alert('Clicked!');
});
```

### Common Events

```javascript
// Click
$('#btn').click(function() { ... });

// Double click
$('#btn').dblclick(function() { ... });

// Mouse enter/leave (hover)
$('#box').mouseenter(function() { ... });
$('#box').mouseleave(function() { ... });

// Shorthand for hover (enter + leave)
$('#box').hover(
    function() { /* mouse enter */ },
    function() { /* mouse leave */ }
);

// Keyboard
$(document).keypress(function(e) {
    console.log('Key pressed:', e.key);
});

// Form submit
$('#myForm').submit(function(e) {
    e.preventDefault();  // Stop normal submit
    // Handle with AJAX instead
});

// Input change
$('#email').change(function() { ... });

// Typing (every keystroke)
$('#search').on('input', function() { ... });
```

### The `this` Keyword

Inside an event handler, `this` refers to the element that triggered the event:

```javascript
$('button').click(function() {
    $(this).text('I was clicked!');  // Changes THIS button's text
    $(this).addClass('clicked');      // Adds class to THIS button
});
```

### Document Ready

Wait for the page to load before running code:

```javascript
$(document).ready(function() {
    // Your code here - runs after HTML is loaded
    $('#btn').click(function() {
        alert('Ready!');
    });
});

// Shorthand version:
$(function() {
    // Same thing, shorter syntax
});
```

---

## jQuery AJAX

jQuery makes AJAX even simpler than fetch:

### Basic GET Request

```javascript
// Load JSON data
$.getJSON('https://jsonplaceholder.typicode.com/users/1', function(user) {
    console.log(user.name);
    console.log(user.email);
});
```

That's it! One line to fetch and parse JSON.

### Full AJAX Method

```javascript
$.ajax({
    url: 'https://jsonplaceholder.typicode.com/users/1',
    method: 'GET',
    success: function(user) {
        console.log('Got user:', user.name);
    },
    error: function(xhr, status, error) {
        console.log('Error:', error);
    }
});
```

### POST Request

```javascript
$.ajax({
    url: 'https://jsonplaceholder.typicode.com/posts',
    method: 'POST',
    data: {
        title: 'My Post',
        body: 'This is the content',
        userId: 1
    },
    success: function(response) {
        console.log('Post created!', response);
    }
});

// Shorthand:
$.post('https://api.example.com/posts', {
    title: 'My Post',
    body: 'Content here'
}, function(response) {
    console.log('Success!', response);
});
```

### Load HTML into Element

```javascript
// Load HTML from a file and insert it
$('#content').load('page-section.html');

// Load specific part of a file
$('#content').load('page.html #sidebar');
```

---

## jQuery Effects & Animations

### Show/Hide

```javascript
$('#box').hide()           // Hide immediately
$('#box').show()           // Show immediately
$('#box').toggle()         // Toggle visibility

// With duration (milliseconds)
$('#box').hide(500)        // Fade out over 500ms
$('#box').show('slow')     // 'slow' = 600ms, 'fast' = 200ms
```

### Fade

```javascript
$('#box').fadeIn()         // Fade in
$('#box').fadeOut()        // Fade out
$('#box').fadeToggle()     // Toggle with fade
$('#box').fadeTo(500, 0.5) // Fade to 50% opacity over 500ms
```

### Slide

```javascript
$('#menu').slideDown()     // Slide down to show
$('#menu').slideUp()       // Slide up to hide
$('#menu').slideToggle()   // Toggle with slide
```

### Custom Animation

```javascript
$('#box').animate({
    width: '300px',
    height: '200px',
    opacity: 0.5
}, 1000);  // Duration: 1000ms
```

---

## Complete Example: Todo List

```html
<!DOCTYPE html>
<html>
<head>
    <title>jQuery Todo</title>
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
    <style>
        .done { text-decoration: line-through; color: gray; }
    </style>
</head>
<body>
    <h1>My Todos</h1>
    <input type="text" id="newTodo" placeholder="Add a todo">
    <button id="addBtn">Add</button>
    <ul id="todoList"></ul>

    <script>
    $(function() {
        // Add todo when button clicked
        $('#addBtn').click(function() {
            const text = $('#newTodo').val().trim();
            if (text) {
                $('#todoList').append(
                    '<li>' + text + ' <button class="delete">×</button></li>'
                );
                $('#newTodo').val('');  // Clear input
            }
        });

        // Add todo when Enter pressed
        $('#newTodo').keypress(function(e) {
            if (e.key === 'Enter') {
                $('#addBtn').click();
            }
        });

        // Toggle done state when todo clicked
        $('#todoList').on('click', 'li', function() {
            $(this).toggleClass('done');
        });

        // Delete todo when × clicked
        $('#todoList').on('click', '.delete', function(e) {
            e.stopPropagation();  // Don't trigger the li click
            $(this).parent().fadeOut(300, function() {
                $(this).remove();
            });
        });
    });
    </script>
</body>
</html>
```

---

## jQuery vs Vanilla JS Today

### Should You Learn jQuery?

**Yes, because:**
- Tons of existing code uses it
- Many WordPress themes/plugins use it
- It's still easier for quick prototypes
- Understanding it helps read legacy code

**But also learn vanilla JS because:**
- Modern browsers don't need jQuery's compatibility fixes
- `fetch()` and `querySelector` are built in now
- Frameworks (React, Vue) don't use jQuery
- Smaller page size without the library

### Quick Comparison

| Task | jQuery | Vanilla JS |
|------|--------|------------|
| Select by ID | `$('#id')` | `document.getElementById('id')` |
| Select by class | `$('.class')` | `document.querySelectorAll('.class')` |
| Add click event | `$('#btn').click(fn)` | `btn.addEventListener('click', fn)` |
| Get/set text | `$('#el').text()` | `el.textContent` |
| AJAX GET | `$.getJSON(url, fn)` | `fetch(url).then(...)` |
| Add class | `$('#el').addClass('x')` | `el.classList.add('x')` |

---

## Key Takeaways

- jQuery uses `$()` to select elements with CSS selectors
- Events are simpler: `$('#btn').click(function() {...})`
- AJAX is one line: `$.getJSON(url, callback)`
- Effects are built in: `.fadeIn()`, `.slideUp()`, `.animate()`
- Learn both jQuery AND vanilla JS—you'll encounter both

## Things to Revisit

- Event delegation with `.on()`
- jQuery plugins
- Chaining methods
- jQuery UI for advanced widgets

## One-Sentence Summary

jQuery is a library that simplifies JavaScript with shorter syntax for selecting elements, handling events, making AJAX calls, and creating animations.

---

*Last reviewed: 2026-01-12*

