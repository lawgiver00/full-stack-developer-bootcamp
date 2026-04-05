# 22 — Vue SPAs & Inertia.js

> **Phase:** 7 — Advanced Topics | **Before this:** [[21-advanced-laravel]] | **After this:** [[23-ai-assisted-development]]

---

## What It Is

Once you know Vue and Laravel separately, the question becomes: how do they best work together?

**Three integration patterns:**

**1. Blade + Vue Components (Hybrid)**
Traditional Laravel Blade templates with Vue components sprinkled in for interactive islands. Good for content-heavy sites where most pages are server-rendered but some UI elements (like a live search or a notification widget) need reactivity. Simple to start; gets messy at scale.

**2. Full SPA (Vue + REST API)**
Vue handles all routing via Vue Router. Laravel is a pure JSON API. Communication is via Axios/Fetch. This is what the [Laracasts SPA series](https://laracasts.com/series/laravel-vue-and-spas) covers. Requires managing auth tokens, handling client-side routing, and duplicating some validation logic.

**3. Inertia.js (Recommended for most apps)**
Inertia is the "monolith that feels like a SPA." Laravel still handles routing and server-side logic. Inertia replaces Blade templates with Vue components as the response format. No REST API required — controllers return Inertia responses that render Vue pages. Auth, validation, session flash messages work exactly like traditional Laravel. No JSON API to build or maintain.

```php
// Laravel controller with Inertia
public function index()
{
    return Inertia::render('Posts/Index', [
        'posts' => Post::with('user')->paginate(15),
    ]);
}
```

```vue
<!-- resources/js/Pages/Posts/Index.vue -->
<script setup>
defineProps({ posts: Object })
</script>

<template>
  <div v-for="post in posts.data" :key="post.id">
    {{ post.title }}
  </div>
</template>
```

**Vue Router (for the full SPA approach):**
- Defines client-side routes that don't require a server round-trip
- Route parameters, nested routes, navigation guards
- History mode — URLs look like `/posts/42` instead of `/#/posts/42`
- Lazy loading — routes only load their component JS when first visited

**Pinia (Vue's state management):**
- The official replacement for Vuex in Vue 3
- Stores are composable — you can call one store from another
- DevTools integration for time-travel debugging
- Persisted state plugins for things that should survive page refresh

---

## Why We Learn It

Most real-world Laravel applications end up somewhere in this spectrum. Pure Blade is too limited once you need rich client-side interactivity. A full REST API is overkill when one team is building both sides. Inertia is increasingly the standard Laravel + Vue pattern because it keeps the simplicity of server-side routing while giving you full Vue component power.

Understanding all three patterns means you can read any Laravel codebase and understand why it was built the way it was — and contribute confidently.

---

## Resources

### 1. Laravel, Vue and SPAs — Full SPA Pattern (Laracasts · Subscription)
[![Laracasts — Vue SPAs Full](images/lc-vue-spas-full.png)](https://laracasts.com/series/laravel-vue-and-spas)
The foundational SPA series: Vue Router for client-side routing, Pinia for state management, Axios for API calls, and Sanctum for auth. This is the complete Vue SPA + Laravel API pattern.

### 2. Inertia.js From Scratch (YouTube · Free)
[![YouTube — Inertia.js](images/yt-inertiajs.png)](https://www.youtube.com/watch?v=A_-6PW_rXak)
Laravel Daily's 45-minute Inertia.js walkthrough. Covers installation, page components, `useForm()`, shared data, and pagination — the full Inertia pattern without needing a REST API.

### 3. Laravel & Vue JS — Full Stack (Udemy · Subscription)
[![Udemy — Laravel Vue SPA](images/ud-laravel-vue-spa.png)](https://www.udemy.com/course/laravel-vue-fullstack/)
The full-stack course connecting Vue Router, Pinia/Vuex, and the Laravel API. Useful for seeing the SPA architecture from both sides with a single instructor's perspective.

---

## Real-Life / Project Examples

1. **The Laracasts SPA series in practice** — you build an asset management app: Vue Router handles navigation, Axios calls `/api/assets`, Sanctum tokens authenticate the requests, Pinia stores the current user. This is the complete SPA pattern working end-to-end.

2. **Migrating a Blade app to Inertia** — you have a Laravel app with Blade templates. You add Inertia, swap `return view('posts.index', [...])` for `return Inertia::render('Posts/Index', [...])`, and create the corresponding Vue page component. The rest of the application — routes, controllers, middleware, auth — stays exactly the same.

3. **Form handling with Inertia** — Inertia provides a `useForm()` composable that handles submission, validation errors (forwarded directly from Laravel's `FormRequest`), and loading states. You don't write a single line of Axios code for standard forms.

4. **Shared data across all pages** — Inertia's `Inertia::share()` (set in middleware) sends data to every page component — current user, flash messages, app name. Your Vue layout component receives this without any API call.

5. **Pagination with Vue + Inertia** — Laravel's `paginate()` returns a paginator object. Inertia passes it to your Vue page as a prop. The paginator includes `links` for next/prev pages. Clicking a pagination link triggers an Inertia navigation (not a full page reload) that updates the page component props.

**Skill check:** Take the blog API from [[10-laravel-framework]] and add an Inertia front-end. Replace the JSON API responses with `Inertia::render()` calls. Build Post list and Post detail page components in Vue. Form submission for creating posts should use Inertia's `useForm()` composable with server-side validation.

---

---

## ✅ Knowledge Checklist

### ☐ Set up Vue Router with `createWebHistory` and protect routes with a navigation guard

Vue Router handles client-side routing in a SPA. Instead of the server serving a new page for each URL, Vue Router changes components in place. `createWebHistory()` makes URLs look like `/posts/42` instead of `/#/posts/42`. Navigation guards run before every route change — use them to check authentication, permissions, or setup.

**End goal:** You can create a Vue Router instance with multiple routes, set up a guard that requires authentication on protected routes, and navigate between routes without page reloads.

```javascript
// router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/',        component: () => import('@/Pages/Home.vue') },
    { path: '/login',   component: () => import('@/Pages/Login.vue') },
    {
      path: '/dashboard',
      component: () => import('@/Pages/Dashboard.vue'),
      meta: { requiresAuth: true },
    },
  ],
})

// Navigation guard — runs before every route change
router.beforeEach((to) => {
  const auth = useAuthStore()

  if (to.meta.requiresAuth && !auth.token) {
    return { path: '/login', query: { redirect: to.fullPath } }
  }
})

export default router
```

---

### ☐ Set up Pinia and use a store from two different components

Pinia is Vue 3's official state management. A store is a JavaScript class that holds shared state (like the current user or a list of items). Instead of passing data through props and events, components import a store and read/write state directly. This is much cleaner for global state that many components need.

**End goal:** You can create a Pinia store, define state and actions, and use it from two different components.

```javascript
// stores/auth.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null)
  const token = ref(localStorage.getItem('token'))

  const isAuthenticated = computed(() => !!token.value)

  async function login(email, password) {
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify({ email, password }),
    })
    const data = await response.json()
    token.value = data.token
    user.value = data.user
    localStorage.setItem('token', data.token)
  }

  return { user, token, isAuthenticated, login }
})

// Component 1 — Header.vue
import { useAuthStore } from '@/stores/auth'
const auth = useAuthStore()
// Can access auth.user, auth.token, auth.isAuthenticated

// Component 2 — Dashboard.vue
import { useAuthStore } from '@/stores/auth'
const auth = useAuthStore()
// Same store, same state
```

---

### ☐ Use Inertia's `useForm()` to submit a form with server-side validation errors shown in Vue

Inertia provides a `useForm()` composable that handles form submission, loading states, and validation errors without writing any Axios code yourself. When you submit, the form POSTs to a Laravel controller. If validation fails, Laravel sends back errors. Inertia automatically populates `form.errors` and you display them in your template. This keeps the DX of traditional forms while giving you Vue reactivity.

**End goal:** You can create a form component that submits to a Laravel controller, catches server-side validation errors, and displays them below each field.

```vue
<!-- resources/js/Pages/Posts/Create.vue -->
<script setup>
import { useForm } from '@inertiajs/vue3'
import AppLayout from '@/Layouts/AppLayout.vue'

const form = useForm({
  title: '',
  body: '',
  status: 'draft',
})

function submit() {
  form.post(route('posts.store'), {
    onSuccess: () => form.reset(),
  })
}
</script>

<template>
  <AppLayout title="Create Post">
    <form @submit.prevent="submit" class="space-y-4">
      <div>
        <label class="font-medium">Title</label>
        <input v-model="form.title" type="text"
               class="w-full border rounded p-2"
               :class="{ 'border-red-500': form.errors.title }" />
        <p v-if="form.errors.title" class="text-red-500 text-sm">
          {{ form.errors.title }}
        </p>
      </div>

      <button type="submit" :disabled="form.processing"
              class="bg-blue-600 text-white px-4 py-2 rounded">
        {{ form.processing ? 'Saving...' : 'Create Post' }}
      </button>
    </form>
  </AppLayout>
</template>
```

---

### ☐ Use `Inertia::share()` to send the current user to all pages

`Inertia::share()` is middleware that sends the same data to every page component without you having to pass it from each controller. Common uses: current user, app name, flash messages, permissions. Define it in middleware and you never think about it again — every Vue page component automatically receives `user`, `flash`, and other shared props.

**End goal:** You can set up shared data in middleware so that every Inertia page automatically receives the current user and flash messages without controller boilerplate.

```php
// app/Http/Middleware/HandleInertiaRequests.php
class HandleInertiaRequests
{
    public function share(Request $request): array
    {
        return [
            'auth' => [
                'user' => $request->user(),
            ],
            'flash' => [
                'message' => $request->session()->get('message'),
                'error' => $request->session()->get('error'),
            ],
        ];
    }
}

// Now every Vue page has access to these props
// <template>
//   <p>{{ auth.user.name }}</p>
//   <div v-if="flash.message">{{ flash.message }}</div>
// </template>
```

---

### ☐ Handle a paginated Inertia response and render pagination links

When you call `paginate()` in a Laravel controller and pass it to Inertia, the paginator object becomes a prop in your Vue component. It includes `data` (the items), `links` (HTML strings for next/prev buttons), and metadata. Clicking a pagination link triggers an Inertia navigation that fetches the next page and updates the component props — no full page reload.

**End goal:** You can display a list of paginated items in an Inertia page component and render working pagination controls that load the next page without a refresh.

```php
// PostController
public function index(): Response
{
    return Inertia::render('Posts/Index', [
        'posts' => PostResource::collection(
            Post::published()->latest()->paginate(15)
        ),
    ]);
}
```

```vue
<!-- resources/js/Pages/Posts/Index.vue -->
<script setup>
import { Link } from '@inertiajs/vue3'
defineProps({ posts: Object })
</script>

<template>
  <div class="space-y-4">
    <div v-for="post in posts.data" :key="post.id">
      {{ post.title }}
    </div>

    <!-- Pagination links -->
    <div class="flex gap-2">
      <template v-for="link in posts.links" :key="link.label">
        <Link v-if="link.url" :href="link.url"
              :class="{ 'font-bold': link.active }">
          {{ link.label }}
        </Link>
        <span v-else class="opacity-50">{{ link.label }}</span>
      </template>
    </div>
  </div>
</template>
```

---

### ☐ Explain the difference between the SPA pattern and the Inertia pattern

In a full SPA, Vue Router handles all routing on the client. Laravel is a pure JSON API. You manage auth tokens, client-side route protection, and duplicate validation logic between backend and frontend. In Inertia, Laravel still handles routing — you request `/posts/42`, Laravel's router matches it, and the controller returns an Inertia response that renders a Vue page. No REST API to build, no token juggling. It's the simplicity of server-side routing with the DX of a modern component-based frontend.

**End goal:** You can articulate the trade-offs: SPA gives more control and scales to multiple clients (mobile apps, third-party integrations), Inertia is faster to build and requires less boilerplate for traditional web apps.

---

### ☐ Explain when you'd choose Inertia over a full REST API SPA

Choose Inertia when you're building a web app for a single client (the browser), your team is small, and you want to ship fast. Choose a full SPA when you need a separate mobile app, a public API for third parties, or your app is so complex that separating frontend and backend into different repositories makes sense. Most Rails/Laravel shops use Inertia or similar frameworks (like Turbo + Hotwire) because the productivity gain outweighs the architectural flexibility.

**End goal:** You can evaluate a new project and recommend the right pattern based on scope, team size, and future needs.

---

### ☐ Navigate between Inertia pages without a full page reload

Instead of using HTML `<a href="/posts">` links, Inertia provides a `<Link>` component that prevents default browser navigation and updates the page component props in place. This is how an Inertia app feels like a SPA — you click a link, the URL changes, the page updates reactively, but you don't see a full page reload.

**End goal:** You can use `<Link>` in your Vue components to navigate between Inertia pages and see them load without a refresh.

```vue
<!-- Use <Link> instead of <a> for client-side navigation -->
<script setup>
import { Link } from '@inertiajs/vue3'
</script>

<template>
  <Link href="/posts/42" class="text-blue-600">
    View Post
  </Link>

  <!-- With route helper -->
  <Link :href="route('posts.show', post.id)">
    {{ post.title }}
  </Link>
</template>
```

---

*Related: [[07-vue-js]] | [[10-laravel-framework]] | [[12-restful-apis]] | [[13-authentication-and-security]]*
