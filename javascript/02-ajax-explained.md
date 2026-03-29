# AJAX — Talking to Servers Without Reloading

> How JavaScript fetches data from the internet behind the scenes.

---

## Overview

Remember the old days of the internet? Click a link → entire page reloads → wait → see new content.

**AJAX changed everything.** It lets your webpage talk to servers *in the background* 
without reloading. That's how you can:
- Scroll Instagram and new posts appear
- Search Google and see suggestions as you type
- Like a tweet without the page refreshing

---

## Core Explanation

### The Basic Idea — A Restaurant Analogy

**Without AJAX (old web):**
You walk into a restaurant, order food, then everyone must leave the restaurant, 
the whole place shuts down, rebuilds itself, and reopens with your food on the table.
Insane, right?

**With AJAX (modern web):**
You sit at your table, a waiter takes your order to the kitchen, 
the kitchen prepares it, the waiter brings it back—all while you stay seated 
and the restaurant keeps running normally.

That's AJAX. Your page stays put while data goes back and forth.

### What AJAX Stands For

**A**synchronous **J**avaScript **A**nd **X**ML

- **Asynchronous** = Happens in the background, doesn't freeze the page
- **JavaScript** = The language doing the work
- **XML** = An old data format (today we mostly use JSON instead)

Don't worry about the name—it's historic. Just know: **AJAX = background data fetching**.

### Three Ways to Do AJAX

1. **XMLHttpRequest** — The original way (old, verbose, still works)
2. **Fetch API** — The modern way (cleaner, built into browsers)
3. **jQuery AJAX** — The jQuery way (we'll cover this in the jQuery lesson)

---

## The Fetch API (Modern Way) — Start Here

`fetch()` is built into all modern browsers. It's the cleanest way to get data.

### The Basic Pattern

```javascript
fetch('https://some-api.com/data')
    .then(response => response.json())    // Convert response to usable data
    .then(data => {
        console.log(data);                 // Do something with the data
    })
    .catch(error => {
        console.log('Something went wrong:', error);
    });
```

**Let me translate that to plain English:**

```javascript
fetch('url')                    // "Hey server, give me this data"
    .then(response => ...)      // "When you respond, do this..."
    .then(data => ...)          // "Then with the actual data, do this..."
    .catch(error => ...)        // "If anything goes wrong, do this..."
```

---

## Examples

### Example 1: Fetch a Simple JSON File

Let's get data from a free API that returns random user info:

```javascript
fetch('https://jsonplaceholder.typicode.com/users/1')
    .then(response => response.json())
    .then(user => {
        console.log('Name:', user.name);
        console.log('Email:', user.email);
        console.log('City:', user.address.city);
    });
```

**What happens:**
1. Browser contacts that URL
2. Server sends back JSON data about a user
3. We print the name, email, and city

**The data looks like:**
```json
{
    "id": 1,
    "name": "Leanne Graham",
    "email": "Sincere@april.biz",
    "address": {
        "city": "Gwenborough"
    }
}
```

---

### Example 2: Fetch + Display on Page

**HTML:**
```html
<button id="loadUser">Load Random User</button>
<div id="userInfo">Click the button to load a user</div>
```

**JavaScript:**
```javascript
const button = document.getElementById('loadUser');
const display = document.getElementById('userInfo');

button.addEventListener('click', function() {
    // Show loading message
    display.textContent = 'Loading...';
    
    // Fetch random user (ID 1-10)
    const randomId = Math.floor(Math.random() * 10) + 1;
    
    fetch('https://jsonplaceholder.typicode.com/users/' + randomId)
        .then(response => response.json())
        .then(user => {
            // Display the user info
            display.innerHTML = `
                <h3>${user.name}</h3>
                <p>Email: ${user.email}</p>
                <p>Phone: ${user.phone}</p>
                <p>Company: ${user.company.name}</p>
            `;
        })
        .catch(error => {
            display.textContent = 'Error loading user!';
        });
});
```

**What happens:** Click button → "Loading..." appears → User data loads → Info displays

---

### Example 3: Live Search (Type to Search)

```html
<input type="text" id="searchBox" placeholder="Search users...">
<ul id="results"></ul>
```

```javascript
const searchBox = document.getElementById('searchBox');
const results = document.getElementById('results');

searchBox.addEventListener('input', function() {
    const query = searchBox.value.toLowerCase();
    
    if (query.length < 2) {
        results.innerHTML = '';
        return;  // Don't search for just 1 character
    }
    
    fetch('https://jsonplaceholder.typicode.com/users')
        .then(response => response.json())
        .then(users => {
            // Filter users whose name includes the search query
            const matches = users.filter(user => 
                user.name.toLowerCase().includes(query)
            );
            
            // Display matches
            results.innerHTML = matches
                .map(user => `<li>${user.name} - ${user.email}</li>`)
                .join('');
        });
});
```

---

## Sending Data (POST Requests)

So far we've been **getting** data. But what about **sending** data? 
Like when you submit a form, post a comment, or sign up?

```javascript
// Sending data to a server
fetch('https://jsonplaceholder.typicode.com/posts', {
    method: 'POST',                          // We're sending, not getting
    headers: {
        'Content-Type': 'application/json'   // We're sending JSON
    },
    body: JSON.stringify({                   // The data we're sending
        title: 'My Post',
        body: 'This is the content',
        userId: 1
    })
})
.then(response => response.json())
.then(data => {
    console.log('Post created!', data);
})
.catch(error => {
    console.log('Error:', error);
});
```

### HTTP Methods Explained

| Method | What It Does | Example |
|--------|--------------|---------|
| `GET` | Retrieve data | Loading posts, getting user info |
| `POST` | Create new data | Submitting a form, creating a post |
| `PUT` | Update existing data | Editing a profile |
| `DELETE` | Remove data | Deleting a comment |

---

## Async/Await — Even Cleaner Syntax

The `.then()` chain works, but `async/await` makes it read like normal code:

```javascript
// The .then() way
fetch('https://api.example.com/data')
    .then(response => response.json())
    .then(data => console.log(data));

// The async/await way (same thing, cleaner)
async function getData() {
    const response = await fetch('https://api.example.com/data');
    const data = await response.json();
    console.log(data);
}
getData();
```

**With error handling:**
```javascript
async function loadUser() {
    try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users/1');
        const user = await response.json();
        console.log(user.name);
    } catch (error) {
        console.log('Failed to load user:', error);
    }
}
```

`await` basically means "wait for this to finish before continuing."

---

## The Old Way: XMLHttpRequest

You'll see this in older code. It still works but is more verbose:

```javascript
const xhr = new XMLHttpRequest();
xhr.open('GET', 'https://jsonplaceholder.typicode.com/users/1');

xhr.onload = function() {
    if (xhr.status === 200) {
        const user = JSON.parse(xhr.responseText);
        console.log(user.name);
    }
};

xhr.onerror = function() {
    console.log('Request failed');
};

xhr.send();
```

**Use `fetch()` instead.** XMLHttpRequest is shown here so you recognize it.

---

## Common Misconceptions

| ❌ Wrong Understanding | ✅ Correct Understanding |
|------------------------|-------------------------|
| AJAX requires a library | Built into browsers via `fetch()` |
| AJAX is only for XML | Works with JSON, text, HTML, anything |
| AJAX is synchronous | It's asynchronous (happens in background) |
| You always need a server | You can fetch from any public API |

---

## Practice Questions

1. What does AJAX let you do that old websites couldn't?
2. What's the modern, built-in way to fetch data in JavaScript?
3. What's the difference between GET and POST?
4. How do you handle errors with fetch?

<details>
<summary>Click to reveal answers</summary>

1. Load data in the background without reloading the entire page
2. The `fetch()` API
3. GET retrieves data, POST sends new data to the server
4. Using `.catch()` or try/catch with async/await

</details>

---

## Key Takeaways

- AJAX = fetching data in the background without page reload
- Use `fetch()` for modern code
- `.then()` chains handle the async response
- `async/await` makes it read like normal code
- Always handle errors with `.catch()` or try/catch

## Things to Revisit

- Different HTTP status codes (200, 404, 500, etc.)
- CORS (Cross-Origin Resource Sharing) errors
- Aborting fetch requests
- Handling loading states in UI

## One-Sentence Summary

AJAX lets your JavaScript fetch or send data to servers in the background, keeping the page responsive while data loads.

---

*Last reviewed: 2026-01-12*

