# DOM Mastery — Controlling the Web Page

> How JavaScript sees and manipulates your HTML.

---

## Overview

The **DOM** (Document Object Model) is how JavaScript sees your webpage.
It's a tree structure where every HTML element becomes an object you can manipulate.

When you use `document.getElementById()` or change `.textContent`, you're using the DOM.

---

## Core Explanation

### What Is the DOM?

Your HTML:
```html
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Hello</h1>
    <p>World</p>
  </body>
</html>
```

The DOM tree JavaScript sees:
```
document
└── html
    ├── head
    │   └── title
    │       └── "My Page"
    └── body
        ├── h1
        │   └── "Hello"
        └── p
            └── "World"
```

**Every element is a "node" in this tree.** JavaScript can:
- Find nodes (selecting)
- Read/change their content
- Add/remove nodes
- Change their styles and attributes

---

## Part 1: Selecting Elements

### ID vs Class — What's the Difference?

You're right that both feel like "labels" or "containers", but they have a KEY difference:

| Aspect | `id` | `class` |
|--------|------|---------|
| **Uniqueness** | ONE element only | MANY elements can share |
| **Per element** | Only ONE id | Can have MULTIPLE classes |
| **Think of it as** | Social Security Number | Club memberships |

#### The Analogy

**ID = Your Social Security Number (SSN)**
- Only YOU have it
- It uniquely identifies ONE person
- Used when you need to find ONE specific thing

**Class = Club Memberships**
- Many people can be in the same club
- You can be in multiple clubs at once
- Used to group similar things together

#### Visual Example

```html
<!-- ID: Only ONE element can be #header -->
<header id="header">My Website</header>

<!-- Class: MANY elements can be .btn -->
<button class="btn">Save</button>
<button class="btn">Cancel</button>
<button class="btn">Delete</button>

<!-- One element can have MULTIPLE classes -->
<button class="btn btn-primary large">Submit</button>
```

#### When to Use Each

| Use Case | Use | Why |
|----------|-----|-----|
| Main navigation | `id="navbar"` | There's only ONE navbar |
| Submit button styling | `class="btn"` | Many buttons share this style |
| Unique section to scroll to | `id="contact"` | Link like `#contact` goes here |
| Cards with same style | `class="card"` | Many cards, same appearance |
| Footer | `id="footer"` | Only ONE footer |
| Highlighted items | `class="active"` | Multiple items can be active |

#### In CSS

```css
/* ID selector - very specific, hard to override */
#header {
    background: blue;
}

/* Class selector - reusable, easier to override */
.btn {
    padding: 10px 20px;
    border-radius: 5px;
}

/* ID has HIGHER specificity (priority) than class */
/* If both target same element, ID wins */
```

#### In JavaScript

```javascript
// ID - returns ONE element (or null)
const header = document.getElementById('header');
const nav = document.querySelector('#navbar');

// Class - can return MANY elements
const buttons = document.getElementsByClassName('btn');     // HTMLCollection
const allCards = document.querySelectorAll('.card');        // NodeList

// When you KNOW there's only one, use ID (faster, clearer intent)
// When there are MANY, use class
```

#### Common Mistakes

```html
<!-- ❌ BAD: Same ID used twice (invalid HTML!) -->
<div id="card">Card 1</div>
<div id="card">Card 2</div>

<!-- ✅ GOOD: Class for multiple similar elements -->
<div class="card">Card 1</div>
<div class="card">Card 2</div>

<!-- ✅ GOOD: ID for unique elements -->
<div id="main-content">...</div>
<div id="sidebar">...</div>
```

#### Quick Decision Guide

```
Is there only ONE of this thing on the page?
├── YES → Use id="uniqueName"
│         Examples: header, footer, main-nav, search-form
│
└── NO (or might be multiple) → Use class="groupName"
          Examples: btn, card, list-item, highlighted
```

---

### Single Element Selectors

```javascript
// By ID (returns ONE element or null)
const header = document.getElementById('header');

// By CSS selector (returns FIRST match or null)
const firstButton = document.querySelector('.btn');
const navLink = document.querySelector('nav a');
const submitBtn = document.querySelector('button[type="submit"]');
```

### Multiple Element Selectors

```javascript
// By class name (returns HTMLCollection - live)
const buttons = document.getElementsByClassName('btn');

// By tag name (returns HTMLCollection - live)
const paragraphs = document.getElementsByTagName('p');

// By CSS selector (returns NodeList - static)
const allButtons = document.querySelectorAll('.btn');
const allLinks = document.querySelectorAll('a');
```

### HTMLCollection vs NodeList

```javascript
// HTMLCollection - updates automatically when DOM changes
const divs = document.getElementsByClassName('box');  // Live

// NodeList - snapshot, doesn't update
const divs2 = document.querySelectorAll('.box');  // Static

// NodeList has forEach, HTMLCollection doesn't
document.querySelectorAll('.btn').forEach(btn => {
    console.log(btn.textContent);
});

// Convert HTMLCollection to array for forEach
Array.from(document.getElementsByClassName('btn')).forEach(btn => {
    console.log(btn.textContent);
});
```

### Quick Reference

| Method | Returns | Live? | Use When |
|--------|---------|-------|----------|
| `getElementById()` | Element | — | Getting by ID |
| `querySelector()` | Element | — | CSS selector, first match |
| `querySelectorAll()` | NodeList | No | CSS selector, all matches |
| `getElementsByClassName()` | HTMLCollection | Yes | Need live collection |
| `getElementsByTagName()` | HTMLCollection | Yes | All tags of type |

---

## Part 2: Reading & Changing Content

### Text Content

```javascript
const heading = document.querySelector('h1');

// GET text (just the text, no HTML)
console.log(heading.textContent);  // "Hello World"

// SET text
heading.textContent = 'New Heading';

// innerText is similar but respects CSS (hidden elements)
console.log(heading.innerText);
```

### HTML Content

```javascript
const container = document.querySelector('#container');

// GET HTML
console.log(container.innerHTML);  // "<p>Some <b>text</b></p>"

// SET HTML (replaces everything inside)
container.innerHTML = '<h2>New Content</h2><p>New paragraph</p>';

// ADD to existing HTML
container.innerHTML += '<p>Another paragraph</p>';
```

⚠️ **Security Warning:** Never put user input directly into innerHTML — XSS risk!

```javascript
// DANGEROUS - user could inject scripts
container.innerHTML = userInput;  // DON'T DO THIS

// SAFE - textContent escapes HTML
container.textContent = userInput;  // This is safe
```

### Form Values

```javascript
const input = document.querySelector('#email');
const select = document.querySelector('#country');
const checkbox = document.querySelector('#agree');

// GET values
console.log(input.value);           // "user@example.com"
console.log(select.value);          // "usa"
console.log(checkbox.checked);      // true or false

// SET values
input.value = 'new@email.com';
select.value = 'canada';
checkbox.checked = true;
```

---

## Part 3: Attributes & Classes

### Working with Attributes

```javascript
const link = document.querySelector('a');
const img = document.querySelector('img');

// GET attribute
console.log(link.getAttribute('href'));     // "https://example.com"
console.log(img.getAttribute('src'));       // "photo.jpg"
console.log(img.getAttribute('alt'));       // "A photo"

// SET attribute
link.setAttribute('href', 'https://google.com');
img.setAttribute('src', 'newphoto.jpg');

// REMOVE attribute
link.removeAttribute('target');

// CHECK if has attribute
if (link.hasAttribute('target')) { ... }

// Common attributes have shortcuts
link.href = 'https://google.com';  // Same as setAttribute
img.src = 'photo.jpg';
img.alt = 'Description';
```

### Data Attributes

HTML can have custom `data-*` attributes:

```html
<div id="user" data-user-id="123" data-role="admin">John</div>
```

```javascript
const user = document.querySelector('#user');

// Access via dataset (camelCase!)
console.log(user.dataset.userId);   // "123"
console.log(user.dataset.role);     // "admin"

// Set data attributes
user.dataset.status = 'active';     // Creates data-status="active"
```

### Working with Classes

```javascript
const box = document.querySelector('.box');

// ADD class
box.classList.add('active');
box.classList.add('visible', 'highlighted');  // Multiple

// REMOVE class
box.classList.remove('active');

// TOGGLE class (add if missing, remove if present)
box.classList.toggle('active');

// CHECK for class
if (box.classList.contains('active')) {
    console.log('Box is active');
}

// REPLACE class
box.classList.replace('old-class', 'new-class');

// GET all classes
console.log(box.className);         // "box active visible"
console.log(box.classList);         // DOMTokenList ['box', 'active', 'visible']
```

---

## Part 4: Styling Elements

### Inline Styles

```javascript
const box = document.querySelector('.box');

// SET individual styles (camelCase!)
box.style.backgroundColor = 'blue';
box.style.fontSize = '20px';
box.style.marginTop = '10px';
box.style.display = 'none';

// GET computed style (includes CSS file styles)
const styles = getComputedStyle(box);
console.log(styles.backgroundColor);  // "rgb(0, 0, 255)"
console.log(styles.fontSize);         // "20px"

// SET multiple styles at once
box.style.cssText = 'background: red; font-size: 24px; padding: 10px;';
```

### Better: Use Classes Instead

```javascript
// Instead of setting many inline styles...
box.style.backgroundColor = 'blue';
box.style.color = 'white';
box.style.padding = '20px';

// ...toggle a class that has those styles in CSS
box.classList.add('highlighted');
```

---

## Part 5: Creating & Removing Elements

### Creating Elements

```javascript
// Create a new element
const newDiv = document.createElement('div');
newDiv.textContent = 'I am new!';
newDiv.classList.add('card');
newDiv.setAttribute('id', 'newCard');

// Create a more complex element
const card = document.createElement('div');
card.innerHTML = `
    <h3>Card Title</h3>
    <p>Card content goes here</p>
    <button>Click me</button>
`;
```

### Adding Elements to the Page

```javascript
const container = document.querySelector('#container');
const newItem = document.createElement('p');
newItem.textContent = 'New paragraph';

// Add to END of container
container.appendChild(newItem);

// Add to BEGINNING of container
container.prepend(newItem);

// Insert BEFORE another element
const reference = document.querySelector('#reference');
container.insertBefore(newItem, reference);

// Modern methods (more flexible)
container.append(newItem);              // End (can add multiple, text too)
container.prepend(newItem);             // Beginning
reference.before(newItem);              // Before reference
reference.after(newItem);               // After reference
```

### Removing Elements

```javascript
const element = document.querySelector('#toRemove');

// Modern way (recommended)
element.remove();

// Old way (still works)
element.parentNode.removeChild(element);

// Remove all children
container.innerHTML = '';

// Or remove one by one
while (container.firstChild) {
    container.removeChild(container.firstChild);
}
```

### Cloning Elements

```javascript
const original = document.querySelector('.template');

// Shallow clone (element only)
const clone = original.cloneNode(false);

// Deep clone (element + all children)
const deepClone = original.cloneNode(true);

document.body.appendChild(deepClone);
```

---

## Part 6: Traversing the DOM

### Parent, Children, Siblings

```javascript
const item = document.querySelector('.item');

// PARENT
item.parentElement;           // Direct parent element
item.parentNode;              // Direct parent (can be non-element)

// CHILDREN
item.children;                // HTMLCollection of child elements
item.childNodes;              // NodeList including text nodes
item.firstElementChild;       // First child element
item.lastElementChild;        // Last child element

// SIBLINGS
item.nextElementSibling;      // Next sibling element
item.previousElementSibling;  // Previous sibling element

// Closest ancestor matching selector
item.closest('.container');   // Finds nearest ancestor with class "container"
```

### Practical Example: Building a List

```javascript
const list = document.querySelector('#myList');

// Add items
function addItem(text) {
    const li = document.createElement('li');
    li.textContent = text;
    
    // Add delete button
    const deleteBtn = document.createElement('button');
    deleteBtn.textContent = '×';
    deleteBtn.addEventListener('click', function() {
        li.remove();
    });
    
    li.appendChild(deleteBtn);
    list.appendChild(li);
}

addItem('First item');
addItem('Second item');
addItem('Third item');
```

---

## Part 7: Document Fragments (Performance)

When adding many elements, use a fragment to avoid multiple reflows:

```javascript
// SLOW - each appendChild triggers a reflow
for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    list.appendChild(li);  // 1000 reflows!
}

// FAST - one reflow at the end
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    fragment.appendChild(li);  // In memory, no reflow
}
list.appendChild(fragment);  // One reflow!
```

---

## Complete Example: Dynamic Card Creator

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        .card { border: 1px solid #ccc; padding: 15px; margin: 10px; border-radius: 8px; }
        .card h3 { margin-top: 0; }
        .card .delete { background: red; color: white; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <input type="text" id="titleInput" placeholder="Card title">
    <textarea id="contentInput" placeholder="Card content"></textarea>
    <button id="addCard">Add Card</button>
    <div id="cardContainer"></div>

    <script>
    const titleInput = document.getElementById('titleInput');
    const contentInput = document.getElementById('contentInput');
    const addBtn = document.getElementById('addCard');
    const container = document.getElementById('cardContainer');

    addBtn.addEventListener('click', function() {
        const title = titleInput.value.trim();
        const content = contentInput.value.trim();
        
        if (!title) {
            alert('Please enter a title');
            return;
        }
        
        // Create card
        const card = document.createElement('div');
        card.classList.add('card');
        
        // Build card content
        const h3 = document.createElement('h3');
        h3.textContent = title;
        
        const p = document.createElement('p');
        p.textContent = content || 'No content';
        
        const deleteBtn = document.createElement('button');
        deleteBtn.textContent = 'Delete';
        deleteBtn.classList.add('delete');
        deleteBtn.addEventListener('click', function() {
            card.remove();
        });
        
        // Assemble and add
        card.appendChild(h3);
        card.appendChild(p);
        card.appendChild(deleteBtn);
        container.appendChild(card);
        
        // Clear inputs
        titleInput.value = '';
        contentInput.value = '';
    });
    </script>
</body>
</html>
```

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|-------------------------|
| ID and class are the same thing | ID is unique (one element), class is shared (many elements) |
| innerHTML is always fine | It's an XSS risk with user input |
| querySelectorAll returns an array | It returns a NodeList (array-like) |
| DOM changes are instant | They can cause reflows; batch when possible |
| getElementById needs # | No hash: `getElementById('myId')` not `getElementById('#myId')` |

---

### Question: What's the difference between ID and class?
> They both feel like a container to me

**Answer:** Key difference is UNIQUENESS:

| | ID | Class |
|-|----|----|
| Uniqueness | ONE element only | MANY elements can share |
| Analogy | Social Security Number | Club memberships |
| Use for | Unique things (header, footer) | Groups (buttons, cards) |

- **ID**: Like your SSN — only ONE person has it
- **Class**: Like club memberships — many people in same club, one person in many clubs

```html
<div id="header">Only ONE</div>      <!-- Unique -->
<div class="card">Many cards</div>   <!-- Shared -->
<div class="card">Same style</div>
```


## Practice Questions

1. What's the difference between `textContent` and `innerHTML`?
2. How do you add a class to an element?
3. How do you create a new element and add it to the page?
4. What's the purpose of `document.createDocumentFragment()`?

<details>
<summary>Click to reveal answers</summary>

1. `textContent` sets/gets only text; `innerHTML` parses HTML
2. `element.classList.add('className')`
3. `document.createElement('tag')` then `parent.appendChild(element)`
4. To batch DOM additions for better performance (one reflow instead of many)

</details>

---

## Key Takeaways

- The DOM is how JavaScript sees and manipulates HTML
- Use `querySelector`/`querySelectorAll` for flexible selection
- `textContent` for text, `innerHTML` for HTML (careful with user input!)
- `classList` for managing classes cleanly
- Create elements with `createElement`, add with `appendChild`
- Use fragments for adding many elements efficiently

## Things to Revisit

- Event delegation (handling events on dynamic elements)
- MutationObserver (watching for DOM changes)
- Shadow DOM (web components)
- Virtual DOM (how React optimizes updates)

## One-Sentence Summary

The DOM is your JavaScript interface to the HTML page, letting you select, read, modify, create, and delete elements programmatically.

---

*Last reviewed: 2026-01-13*

