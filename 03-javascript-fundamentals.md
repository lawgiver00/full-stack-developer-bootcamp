# 03 — JavaScript Fundamentals

> **Phase:** 1 — Foundations | **Before this:** [[02-html-and-css]] | **After this:** [[04-version-control-git]]

---

## What It Is

JavaScript (JS) is the programming language of the web browser — the only language that runs natively in every browser without plugins. It makes pages interactive: responding to clicks, updating content without a full page reload, validating forms, calling APIs, and more.

**Core concepts every developer must know:**

- Variables (`let`, `const`, `var`) and data types
- Functions, arrow functions, and scope
- Arrays and objects — the two data structures you'll use constantly
- The DOM (Document Object Model) — JavaScript's interface to HTML elements
- Events — `click`, `submit`, `input`, and how to listen for them
- Asynchronous JS — `setTimeout`, Promises, `async/await`, and the Fetch API
- ES6+ features — destructuring, spread, template literals, optional chaining
- Modules (`import` / `export`) — how code is split into files
- Error handling (`try/catch`)

**Concepts that trip up beginners:**
- Hoisting — why `var` declarations are moved to the top
- Closures — functions that remember their outer scope
- `this` — changes depending on how a function is called
- Event bubbling and delegation
- The call stack and event loop — why JS is single-threaded but can be async

---

## Why We Learn It

Vue.js is JavaScript. The Composition API is JavaScript. Inertia.js is JavaScript. The `axios` library that calls your Laravel API is JavaScript. You cannot use these tools confidently without understanding what they're built on. When Vue's reactivity doesn't work the way you expect, the reason is usually a JavaScript fundamentals gap — mutating an array directly instead of replacing it, or losing `this` context in a callback.

This is also the section where you build the programming muscle memory that applies everywhere. PHP and JavaScript share most of the same constructs.

---

## Resources

### 1. The Complete JavaScript Course 2024 (Udemy · Subscription)
[![Udemy — Complete JS Course](images/ud-complete-js.png)](https://www.udemy.com/course/the-complete-javascript-course/)
Jonas Schmedtmann's 69-hour masterclass is the most complete JS resource available. Covers closures, the event loop, Promises, async/await, OOP, and functional patterns. The "Behind the Scenes" section alone is worth the subscription.

### 2. JavaScript Full Course — Beginner to Pro (YouTube · Free)
[![Dave Gray — JS Full Course](images/yt-javascript-info.png)](https://www.youtube.com/watch?v=EfAl9bwzVZk)
Dave Gray's 7-hour free course is structured, project-based, and modern. Covers DOM manipulation, events, fetch API, and ES6+ with clean examples.

### 3. JavaScript in 100 Seconds (YouTube · Free)
[![Fireship — JS 100 Seconds](images/yt-fireship-js-100.png)](https://www.youtube.com/watch?v=DHjqpvDnNGE)
Fireship's 2-minute overview gives you the right mental model before diving deep. Watch as an orientation, not a replacement for the courses above.

---

## Real-Life / Project Examples

1. **Vue + Laravel API call pattern** — `async/await` fetching data from Laravel on component mount. See the exact pattern in the Laracasts SPA series: [Laravel, Vue and SPAs](https://laracasts.com/series/laravel-vue-and-spas)

2. **Debouncing a search input** — classic JS closures + setTimeout in production. Working implementation on GitHub: [lodash debounce patterns](https://github.com/lodash/lodash/blob/main/src/debounce.ts)

3. **Array methods in Vue computed properties** — [javascript.info — Array methods](https://javascript.info/array-methods) has the clearest explanation with interactive examples. `filter`, `map`, `reduce` — you'll use all three daily.

4. **Understanding the event loop** — the most important 26 minutes in JS education: [What the heck is the event loop anyway? (JSConf)](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

5. **Scope and closures explained** — the exact concepts that make Vue's Composition API make sense: [javascript.info — Closures](https://javascript.info/closure)

**Skill check:** Write a function that takes an array of user objects (`name`, `age`, `active`) and returns only the names of active users over 18, sorted alphabetically. No libraries. Then explain what your arrow functions captured in their closure.

---

---

## ✅ Knowledge Checklist

### ☐ Explain the difference between `var`, `let`, and `const`

`var` is function-scoped and hoisted (confusing for beginners). `let` is block-scoped and temporal dead zone aware (use this by default). `const` is block-scoped like `let` but cannot be reassigned (use this whenever possible). Modern JavaScript practice: prefer `const`, use `let` when you need to reassign, never use `var`. Understanding this distinction prevents bugs where variables leak into unexpected scopes.

**End goal:** You use `const` by default, reach for `let` only when reassigning, and never use `var` in new code. You understand why a `for` loop's counter must be `let`, not `const`.

```javascript
const x = 10;           // Cannot reassign
// x = 20;              // Error: Assignment to constant variable

let y = 10;
y = 20;                 // OK: reassignment is fine with let
y = 30;

var z = 10;             // Function-scoped (avoid this in modern code)
// Hoisting weirdness:
console.log(hoisted);   // undefined (not an error)
var hoisted = 5;        // var declarations are hoisted

// let and const have temporal dead zone
// console.log(blocked); // ReferenceError (better behavior)
// let blocked = 5;
```

---

### ☐ Write an arrow function and a regular function; explain when `this` differs between them

Arrow functions (`() => {}`) are shorter but have a critical difference: they don't have their own `this`. They inherit `this` from their surrounding scope. Regular functions (`function() {}`) have their own `this`, which depends on how they're called. In Vue methods, callbacks, and event handlers, this distinction matters: arrow functions in `setTimeout` callbacks preserve `this`, but regular functions lose it. This is one of the most common bugs in JavaScript.

**End goal:** You write arrow functions by default but can identify situations where you need a regular function for correct `this` binding. You understand why `setTimeout(() => { this.count++ })` works but `setTimeout(function() { this.count++ })` doesn't.

```javascript
const user = {
  name: 'Alice',
  count: 0,

  // Arrow function — inherits 'this' from user object
  incrementArrow: () => {
    this.count++;  // 'this' is window/global, not user
  },

  // Regular function — has its own 'this'
  incrementRegular: function() {
    this.count++;  // 'this' is user
  },

  // Method that uses arrow in callback — this is correct
  delayedIncrement: function() {
    setTimeout(() => {
      this.count++;  // 'this' is user (arrow inherited it)
    }, 1000);
  },

  // Method that uses regular function in callback — 'this' is lost
  delayedIncrementBroken: function() {
    setTimeout(function() {
      this.count++;  // 'this' is window/global (wrong!)
    }, 1000);
  }
};
```

---

### ☐ Use `Array.filter()`, `Array.map()`, and `Array.reduce()` without looking at docs

These three methods transform arrays without loops. `filter()` keeps elements that pass a test, `map()` transforms each element, `reduce()` combines all elements into a single value. You'll use these daily in Vue computed properties, component data transformations, and API response processing. They're faster to write than `for` loops and express intent more clearly.

**End goal:** You chain these methods together fluently, understand what `reduce()` does with accumulators, and never write a `for` loop for simple transformations.

```javascript
const users = [
  { name: 'Alice', age: 22, active: true,  role: 'admin' },
  { name: 'Bob',   age: 17, active: true,  role: 'user' },
  { name: 'Carol', age: 30, active: false, role: 'admin' },
  { name: 'Dave',  age: 25, active: true,  role: 'user' },
]

// Get names of active users over 18, sorted alphabetically
const result = users
  .filter(u => u.active && u.age >= 18)
  .map(u => u.name)
  .sort()

console.log(result) // ['Alice', 'Dave']

// Sum all users' ages
const totalAge = users.reduce((sum, u) => sum + u.age, 0)
console.log(totalAge) // 94

// Group users by role
const byRole = users.reduce((acc, u) => {
  if (!acc[u.role]) acc[u.role] = []
  acc[u.role].push(u.name)
  return acc
}, {})
console.log(byRole) // { admin: ['Alice', 'Carol'], user: ['Bob', 'Dave'] }
```

---

### ☐ Explain what a Promise is and write `async/await` to fetch data from an API

A Promise represents an asynchronous operation that will either resolve (succeed) or reject (fail) in the future. Instead of nesting callbacks (callback hell), you use `async/await` to write async code that looks synchronous. `async` marks a function as asynchronous, `await` pauses execution until the Promise resolves. This is how every Vue component fetches data from a Laravel API. Understanding async/await prevents race conditions and makes error handling clearer.

**End goal:** You write async functions with try/catch/finally, understand what `await` does, and never have a Vue component that doesn't handle loading and error states.

```javascript
// In a Vue component <script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const posts = ref([])
const loading = ref(false)
const error = ref(null)

async function fetchPosts() {
  loading.value = true
  error.value = null

  try {
    const { data } = await axios.get('/api/posts')
    posts.value = data.data
  } catch (err) {
    error.value = err.response?.data?.message ?? 'Failed to load posts'
  } finally {
    loading.value = false
  }
}

onMounted(fetchPosts)
```

---

### ☐ Explain what a closure is with a real code example

A closure is a function that "remembers" variables from the scope it was created in, even after that scope has exited. Closures are how you create private variables and factories. A classic example is `debounce`: the returned function remembers the `timer` variable even though `debounce` has finished executing. Vue's Composition API is built on closures. Understanding closures unlocks patterns like event handlers that remember state.

**End goal:** You recognize when a function is a closure, create a closure intentionally to encapsulate state, and understand why `debounce` works.

```javascript
// Simple closure: function remembers variable from outer scope
function makeCounter() {
  let count = 0;  // This variable is "closed over"

  return function() {
    count++;
    console.log(count);
  };
}

const counter = makeCounter();
counter(); // 1
counter(); // 2
counter(); // 3
// count variable is private — no way to access it directly

// Debounce uses closure to remember the timer
function debounce(fn, delay) {
  let timer;    // this variable is captured in the closure

  return function (...args) {
    clearTimeout(timer)
    timer = setTimeout(() => fn.apply(this, args), delay)
  }
}

// Usage in Vue
const debouncedSearch = debounce(async (query) => {
  const { data } = await axios.get(`/api/posts?search=${query}`)
  posts.value = data.data
}, 300)
```

---

### ☐ Explain event bubbling and how to stop it

When you click an element, the browser fires the `click` event on that element, then its parent, then its parent, all the way up to the document root. This is event bubbling. Sometimes you want to stop it: clicking a button inside a clickable card shouldn't navigate the page. `event.stopPropagation()` prevents bubbling. `event.preventDefault()` stops the browser's default action (like form submission). Understanding bubbling prevents accidental double-handlers and makes event delegation work.

**End goal:** You use `event.stopPropagation()` when nested elements have their own handlers, use `event.preventDefault()` on forms, and understand when event delegation is useful.

```javascript
// Event bubbling example
document.querySelector('.card').addEventListener('click', (e) => {
  console.log('Card clicked');
  // This fires even if you click the button inside
});

document.querySelector('.card button').addEventListener('click', (e) => {
  e.stopPropagation();  // Stop the click from bubbling to .card
  console.log('Button clicked (card handler does NOT fire)');
});

// preventDefault example
document.querySelector('form').addEventListener('submit', (e) => {
  e.preventDefault();  // Don't actually submit the form yet
  console.log('Form submission prevented');
  // You could now validate and submit via AJAX instead
});
```

---

### ☐ Explain the difference between `==` and `===`

`==` is loose equality — it tries to convert types before comparing, often leading to surprising results. `===` is strict equality — it compares both value and type. In modern JavaScript, always use `===`. The quirks of `==` ("" == false, 0 == false, null == undefined) are sources of bugs. Some languages only have strict equality; JavaScript's `==` is a legacy footgun.

**End goal:** You use `===` everywhere, understand why `==` is dangerous, and can explain why `0 == false` is true but `0 === false` is false.

```javascript
// Loose equality (==) — type coercion, often wrong
console.log(0 == false);      // true (0 is coerced to false)
console.log("" == false);     // true (empty string is falsy)
console.log(null == undefined); // true (weird special case)
console.log("5" == 5);        // true (string "5" coerced to number)

// Strict equality (===) — no type coercion, always correct
console.log(0 === false);     // false (number !== boolean)
console.log("" === false);    // false (string !== boolean)
console.log(null === undefined); // false (different types)
console.log("5" === 5);       // false (string !== number)

// Best practice: always use ===
if (count === 0) { /* ... */ }
```

---

### ☐ Use destructuring on an object and an array

Destructuring is a shorthand to extract values from objects and arrays into variables. Instead of `const name = user.name; const age = user.age;`, you write `const { name, age } = user;`. Array destructuring works similarly: `const [first, second] = array;`. This is everywhere in modern JavaScript — Vue props, function parameters, API responses. It makes code shorter and clearer about which values you care about.

**End goal:** You use object and array destructuring without thinking, combine them in function parameters, and use rest patterns like `{ id, ...rest }`.

```javascript
// Object destructuring
const user = { name: 'Alice', age: 22, email: 'alice@example.com' };
const { name, age } = user;
console.log(name, age); // 'Alice', 22

// With renaming
const { name: userName } = user;
console.log(userName); // 'Alice'

// With defaults
const { role = 'user' } = user;
console.log(role); // 'user' (user.role doesn't exist)

// Array destructuring
const [first, second] = ['Alice', 'Bob'];
console.log(first); // 'Alice'

// Skip elements
const [first, , third] = [1, 2, 3];
console.log(first, third); // 1, 3

// Rest pattern
const [head, ...tail] = [1, 2, 3, 4];
console.log(head, tail); // 1, [2, 3, 4]

// In function parameters (very common in Vue)
function greet({ name, age = 0 }) {
  console.log(`${name} is ${age}`);
}
greet({ name: 'Alice', age: 22 }); // 'Alice is 22'
greet({ name: 'Bob' }); // 'Bob is 0'
```

---

### ☐ Explain what `undefined` vs `null` vs `NaN` is

`undefined` means a variable has been declared but not assigned a value, or a function returned nothing. `null` is an explicit "no value" assignment (you set it). `NaN` (Not a Number) is the result of invalid math operations like `0 / 0` or `parseInt("hello")`. All three are falsy, but they're different: `undefined == null` is true, but `undefined === null` is false. `NaN` is especially tricky: `NaN === NaN` is false; use `Number.isNaN()` to check.

**End goal:** You distinguish between these three in code, use `Number.isNaN()` correctly, and understand why a function with no return statement gives `undefined`.

```javascript
// undefined — variable declared but not assigned
let x;
console.log(x);  // undefined
console.log(typeof x);  // 'undefined'

// Function with no return
function noReturn() {}
console.log(noReturn());  // undefined

// null — explicit "no value"
let y = null;
console.log(y);  // null
console.log(typeof y);  // 'object' (quirky!)

// Loose equality: null == undefined is true
console.log(null == undefined);   // true
console.log(null === undefined);  // false

// NaN — result of invalid math
console.log(0 / 0);  // NaN
console.log(parseInt("hello"));  // NaN
console.log(typeof NaN);  // 'number' (quirky!)

// NaN quirk: NaN === NaN is false!
console.log(NaN === NaN);  // false
console.log(Number.isNaN(NaN));  // true (use this)

// All three are falsy
if (!undefined) console.log("undefined is falsy");
if (!null) console.log("null is falsy");
if (!NaN) console.log("NaN is falsy");
```

---

> 📖 Reference: [javascript.info — The Modern JavaScript Tutorial](https://javascript.info/)

*Related: [[07-vue-js]] | [[12-restful-apis]] | [[23-ai-assisted-development]]*
