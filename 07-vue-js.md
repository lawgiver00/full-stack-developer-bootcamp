# 07 — Vue.js

> **Phase:** 2 — Frontend Development | **Before this:** [[06-build-tools-and-vite]] | **After this:** [[08-css-frameworks-tailwind]]

---

## What It Is

Vue.js is a progressive JavaScript framework for building user interfaces. "Progressive" means you can adopt it incrementally — sprinkle it into existing HTML pages, or use it to build a full SPA (Single-Page Application). We use Vue 3 with the **Composition API**.

**Core concepts:**

- **Single-File Components (SFCs)** — `.vue` files that contain `<template>`, `<script>`, and `<style>` in one file
- **Reactivity** — the system that automatically updates the DOM when your data changes (`ref`, `reactive`)
- **Props** — how parent components pass data down to child components
- **Emits** — how child components send events up to parent components
- **Computed properties** — derived state that recalculates only when its dependencies change
- **Watchers** — side effects that run when reactive data changes
- **Lifecycle hooks** — `onMounted`, `onUnmounted`, `onUpdated`
- **v-directives** — `v-if`, `v-for`, `v-bind` (`:attr`), `v-on` (`@event`), `v-model`
- **Slots** — component composition for reusable layout components
- **Composables** — reusable reactive logic extracted from components (replaces mixins)

**Composition API example:**
```vue
<script setup>
import { ref, computed } from 'vue'

const posts = ref([])
const search = ref('')

const filteredPosts = computed(() =>
  posts.value.filter(p => p.title.includes(search.value))
)

async function fetchPosts() {
  const res = await fetch('/api/posts')
  posts.value = await res.json()
}

onMounted(fetchPosts)
</script>
```

---

## Why We Learn It

Vue is the frontend framework we use on this stack. It handles everything from simple interactive widgets inside Blade pages to full SPAs with Vue Router and Pinia for state management. The Composition API is what modern Vue looks like — the Options API still exists but you should learn Composition first because it's cleaner, more TypeScript-friendly, and composables are genuinely superior to mixins.

When you understand Vue's reactivity model, you understand why `push()` to an array works but `array[0] = value` sometimes doesn't in older Vue 2 patterns — and why Vue 3 with Proxy-based reactivity solved these problems.

---

## Resources

### 1. Laravel, Vue and SPAs (Laracasts · Subscription) ← Primary Course
[![Laracasts — Laravel Vue SPAs](images/lc-vue-spas.png)](https://laracasts.com/series/laravel-vue-and-spas)
Jeffrey Way builds a complete real-world SPA: Vue Router for navigation, Axios for API calls, Sanctum auth, component composition, and form handling. This is your primary Vue education — do this before anything else.

### 2. Vue — The Complete Guide (incl. Router & Composition API) (Udemy · Subscription)
[![Udemy — Vue Complete Guide](images/ud-vue-complete.png)](https://www.udemy.com/course/vuejs-2-the-complete-guide/)
Max Schwarzmüller's 31-hour comprehensive Vue 3 course. Use this alongside the Laracasts series — Laracasts for the Laravel integration context, Udemy for deep-dives on Composition API internals, Pinia, and Vue Router edge cases.

### 3. Vue.js Crash Course 2024 (YouTube · Free)
[![Traversy — Vue Crash Course](images/yt-traversy-vue.png)](https://www.youtube.com/watch?v=VeNfHj6MhgA)
Brad Traversy's 1h 40m hands-on Vue 3 project. Best used as a quick orientation before starting the Laracasts series, or as a reference when a concept doesn't click.

---

## Real-Life / Project Examples

1. **The Laravel + Vue SPA** — [Laracasts: Laravel, Vue and SPAs](https://laracasts.com/series/laravel-vue-and-spas) builds a full asset management SPA. Every pattern you'll use daily is here: `ref`, `computed`, `onMounted`, Axios, props/emits, Vue Router.

2. **`useFetch()` composable pattern** — the Vue 3 equivalent of a React hook. Implementation: [Vue Docs — Composables](https://vuejs.org/guide/reusability/composables.html). Real example: [VueUse library — useFetch](https://vueuse.org/core/useFetch/)

3. **Data table with filtering + pagination** — a reference implementation using the Composition API: [Vue Data Table tutorial — Vue School](https://vueschool.io/articles/vuejs-tutorials/how-to-build-a-data-table-in-vue-js/)

4. **Real-time with Reverb + Laravel Echo** — [Laravel Reverb + Vue integration guide](https://laravel.com/docs/reverb#client-side-installation) shows how a Vue component listens to a WebSocket channel and updates `ref()` data automatically.

5. **Forum Vue components** — [Build a Forum With Laravel](https://laracasts.com/series/build-a-forum-with-laravel) uses Vue for the reply editor, thread locking UI, and real-time updates — mixed Blade + Vue, the most common real-world pattern.

**Skill check:** Build a Vue 3 component that fetches items from a public REST API on mount, filters with a `computed` search property, shows a loading spinner, and handles errors.

---

---

## ✅ Knowledge Checklist

### ☐ Explain the difference between `ref()` and `reactive()`

`ref()` wraps a single value (primitive or object) and makes it reactive. You access its value with `.value` in JavaScript but not in templates. `reactive()` makes an entire object reactive without needing `.value`. Both use Vue 3's Proxy-based reactivity system, but `ref()` is more flexible and composable — it works with primitives, is easier to destructure in composables, and is the recommended approach for most cases.

**End goal:** You can choose between `ref()` and `reactive()` for different scenarios, understand when to use `.value` and when not to, and explain why `const count = ref(0)` is better than `const state = reactive({ count: 0 })` for most cases.

```javascript
// ref() for single values — use in composables, use .value in JS
const count = ref(0)
const userName = ref('Alice')

// Mutate with .value in JS
count.value++

// No .value in templates
// <p>{{ count }}</p>

// reactive() for objects — less flexible, harder to destructure
const state = reactive({
  count: 0,
  userName: 'Alice',
})

// No .value needed in JS or templates
state.count++
// <p>{{ state.count }}</p>
```

---

### ☐ Write a `computed()` property that filters a list based on a search string

Computed properties derive state from reactive data and cache their result. If the input doesn't change, the computed property returns the cached value without recalculating — this is crucial for performance with large lists. A computed property with a search filter is one of the most common patterns you'll use: derive a filtered list from reactive `posts` and `search` variables.

**End goal:** You can write a `computed()` that filters an array of objects based on a reactive search input, use it in a template with `v-for`, and explain that it only recalculates when its dependencies change.

```javascript
import { ref, computed } from 'vue'

const posts = ref([
  { id: 1, title: 'First Post' },
  { id: 2, title: 'Second Post' },
])
const search = ref('')

const filteredPosts = computed(() =>
  posts.value.filter(p =>
    p.title.toLowerCase().includes(search.value.toLowerCase())
  )
)

// In template:
// <input v-model="search" />
// <li v-for="post in filteredPosts" :key="post.id">{{ post.title }}</li>
```

---

### ☐ Pass props from a parent to a child and emit an event back up

Components communicate bidirectionally: parent passes data down via props (immutable), child sends events up via emits. This is the core of Vue's component model. Props let parents configure children; emits let children notify parents of important changes. Together they replace the need for scattered global state.

**End goal:** You can define props with types and defaults in a child component using `defineProps()`, accept them in the parent, pass data down, emit events from the child, and listen to them in the parent with `@event-name`.

```vue
<!-- Parent.vue -->
<script setup>
import { ref } from 'vue'
import PostCard from './PostCard.vue'

const posts = ref([...])

function handleDelete(postId) {
  posts.value = posts.value.filter(p => p.id !== postId)
}
</script>

<template>
  <PostCard
    v-for="post in posts"
    :key="post.id"
    :post="post"
    @delete="handleDelete"
  />
</template>

<!-- PostCard.vue (child) -->
<script setup>
defineProps({
  post: { type: Object, required: true },
})

defineEmits(['delete'])
</script>

<template>
  <div>
    <h2>{{ post.title }}</h2>
    <button @click="$emit('delete', post.id)">Delete</button>
  </div>
</template>
```

---

### ☐ Use `v-for` with a `:key`, `v-if`, `v-model`, and `@click`

These are the four essential directives. `v-for` renders a list (always with `:key` for stable identity), `v-if` shows/hides elements conditionally, `v-model` creates two-way binding on form inputs, and `@click` listens to click events. Most Vue templates use all four regularly. Together they let you build interactive, dynamic UIs.

**End goal:** You can render a list of items with `v-for`, conditionally show a loading message with `v-if`, bind a search input with `v-model`, and call a function on a button click with `@click`, all in the same component.

```vue
<script setup>
import { ref } from 'vue'

const items = ref([1, 2, 3])
const search = ref('')
const loading = ref(false)

async function fetchMore() {
  loading.value = true
  await new Promise(r => setTimeout(r, 1000))
  loading.value = false
}
</script>

<template>
  <div>
    <input v-model="search" placeholder="Search..." />
    <button @click="fetchMore">Load More</button>

    <p v-if="loading">Loading...</p>

    <ul v-else>
      <li v-for="item in items" :key="item">
        Item {{ item }}
      </li>
    </ul>
  </div>
</template>
```

---

### ☐ Write a composable that encapsulates fetch + loading + error state

Composables are reusable, reactive logic extracted from components. A data-fetching composable is the classic pattern: it manages a `loading` ref, an `error` ref, and the data ref, plus a function to trigger the fetch. You can use this composable in any component — it's like a custom hook in React.

**End goal:** You can write a `useFetch(url)` or `usePosts()` composable that handles async loading, error states, and retries, then use it in multiple components without duplicating logic.

```javascript
// composables/usePosts.js
import { ref } from 'vue'
import axios from 'axios'

export function usePosts() {
  const posts = ref([])
  const loading = ref(false)
  const error = ref(null)

  async function fetch() {
    loading.value = true
    error.value = null

    try {
      const { data } = await axios.get('/api/posts')
      posts.value = data
    } catch (err) {
      error.value = err.message
    } finally {
      loading.value = false
    }
  }

  return { posts, loading, error, fetch }
}
```

---

### ☐ Use `onMounted` and `onUnmounted` lifecycle hooks

Lifecycle hooks let you run code at specific moments in a component's life. `onMounted` fires after the component is inserted into the DOM (perfect for fetching data), and `onUnmounted` fires before removal (perfect for cleanup). With the Composition API, you import these functions and call them in `<script setup>`.

**End goal:** You can fetch data from an API in `onMounted`, clean up subscriptions or timers in `onUnmounted`, and explain the timing of each hook in the component lifecycle.

```javascript
import { ref, onMounted, onUnmounted } from 'vue'

const count = ref(0)

onMounted(() => {
  // Runs after component is mounted
  console.log('Component mounted!')
  const timer = setInterval(() => count.value++, 1000)

  // Cleanup: store the timer ID for onUnmounted
  window.appTimer = timer
})

onUnmounted(() => {
  // Runs before component is removed
  console.log('Component unmounted!')
  clearInterval(window.appTimer)
})
```

---

### ☐ Define and use a Vue Router route with a dynamic parameter (`/posts/:id`)

Vue Router is the official routing library. Dynamic segments like `:id` are captured from the URL and passed to your component via `route.params`. This lets you build single-page apps where navigation doesn't reload the page — instead, the router swaps components and passes the route parameters.

**End goal:** You can define a route `{ path: '/posts/:id', component: PostDetail }`, navigate to `/posts/42`, access the ID via `route.params.id`, and fetch the post data based on that ID.

```javascript
// router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import PostList from '@/Pages/PostList.vue'
import PostDetail from '@/Pages/PostDetail.vue'

export default createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/posts', component: PostList },
    { path: '/posts/:id', component: PostDetail },
  ],
})
```

```vue
<!-- PostDetail.vue -->
<script setup>
import { useRoute } from 'vue-router'
import { ref, onMounted } from 'vue'

const route = useRoute()
const post = ref(null)

onMounted(async () => {
  const res = await fetch(`/api/posts/${route.params.id}`)
  post.value = await res.json()
})
</script>

<template>
  <div v-if="post">
    <h1>{{ post.title }}</h1>
  </div>
</template>
```

---

### ☐ Create a Pinia store and read its state from two components

Pinia is the official state management library for Vue 3. Unlike local component state, Pinia state is global and shared across all components. Define a store with `defineStore()`, use it in any component with `useStore()`, and all components see the same reactive state. This eliminates prop drilling and callback chains.

**End goal:** You can define a Pinia store with state and actions, import it in two separate components, and show that both components share and can mutate the same state.

```javascript
// stores/counterStore.js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)

  function increment() {
    count.value++
  }

  return { count, increment }
})
```

```vue
<!-- ComponentA.vue -->
<script setup>
import { useCounterStore } from '@/stores/counterStore'

const store = useCounterStore()
</script>

<template>
  <button @click="store.increment">
    Count: {{ store.count }}
  </button>
</template>

<!-- ComponentB.vue (shows same count!) -->
<script setup>
import { useCounterStore } from '@/stores/counterStore'

const store = useCounterStore()
</script>

<template>
  <p>Count is {{ store.count }}</p>
</template>
```

---

### ☐ Explain why mutating an array with `array[0] = value` might not trigger reactivity

In Vue 3 with Proxy-based reactivity, array index assignment usually works, but in certain edge cases (particularly with `reactive()` instead of `ref()`) it may not trigger reactivity. The safer pattern is to use Vue methods like `splice()` or `push()`, or to reassign the entire array. Understanding this prevents frustrating bugs where the DOM doesn't update even though your data changed.

**End goal:** You can explain the difference between reactive and non-reactive array mutations, and know to use `.splice()` or `array.value = [...]` instead of direct index assignment in production code.

```javascript
import { ref } from 'vue'

const items = ref([1, 2, 3])

// Safe: Vue detects this
items.value.push(4)

// Safe: reassignment is always detected
items.value = [...items.value, 4]

// Potentially unsafe: direct index assignment
items.value[0] = 99  // Works in Vue 3, but avoided for consistency

// Always use splice for mutation:
items.value.splice(0, 1, 99)  // Replace first item with 99
```

---

> 📖 Reference: [Vue.js Docs — Composition API](https://vuejs.org/guide/extras/composition-api-faq.html)

*Related: [[08-css-frameworks-tailwind]] | [[12-restful-apis]] | [[22-vue-spas-and-inertia]] | [[10-laravel-framework]]*
