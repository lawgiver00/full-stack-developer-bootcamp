# 06 — Build Tools & Vite

> **Phase:** 2 — Frontend Development | **Before this:** [[05-package-managers-npm]] | **After this:** [[07-vue-js]]

---

## What It Is

Modern frontend code isn't shipped to the browser as-is. It goes through a **build process** that transforms it into optimized files the browser can actually run. Build tools handle:

- **Bundling** — combining many JS/CSS files into fewer, optimized files
- **Transpiling** — converting modern JS (ES2022+) to browser-compatible JS
- **Hot Module Replacement (HMR)** — updating the browser instantly as you save files, without a full reload
- **Tree shaking** — removing unused code from production builds
- **Asset hashing** — adding version hashes to filenames so browsers don't cache stale files

**Vite** is the build tool Laravel uses by default (via the `laravel-vite-plugin`). It uses native ES modules in development (making it extremely fast) and Rollup for production builds.

Other concepts in this space:
- **Linters** (ESLint) — catch code quality issues and potential bugs automatically
- **Formatters** (Prettier) — enforce consistent code style across the team
- **PostCSS** — processes CSS; used by Tailwind to scan your templates and build a minimal CSS file

---

## Why We Learn It

When you run `npm run dev` in a Laravel project, Vite is what starts. When you run `npm run build`, Vite generates the production-optimized files that go to your server. When HMR isn't working, or your CSS isn't updating, or you need to add an alias, you edit `vite.config.js`. You don't need to be a Vite expert, but you need to understand what it does so you're not afraid of it.

This is also where you learn why you can `import Vue from 'vue'` — Vite resolves that module from `node_modules` and bundles it into your output.

---

## Resources

### 1. Vite Crash Course (YouTube · Free)
[![Traversy — Vite Crash Course](images/yt-vite-crash.png)](https://www.youtube.com/watch?v=89NJdbYTgJ8)
Traversy Media's 34-minute hands-on Vite setup video. Covers project scaffolding, hot reload, config file structure, path aliases, and production builds. Directly applicable to how Laravel uses Vite.

### 2. Vite in 100 Seconds (YouTube · Free)
[![Fireship — Vite 100 Seconds](images/yt-fireship-vite.png)](https://www.youtube.com/watch?v=KCrXgy8qtjM)
Fireship's 2-minute explainer of why Vite is 10-100x faster than Webpack in development. Understand this before configuring it.

### 3. Laravel From Scratch (2026 Edition) — Vite integration (Laracasts · Subscription)
[![Laracasts — Laravel From Scratch 2026](images/lc-laravel-from-scratch-2026b.png)](https://laracasts.com/series/laravel-from-scratch-2026)
The series configures Vite with `laravel-vite-plugin` and the Vue plugin from episode 2 onward. See a real `vite.config.js` built step-by-step alongside the application.

---

## Real-Life / Project Examples

1. **`vite.config.js` for Laravel + Vue** — the actual config from the official Laravel docs: [Laravel Vite — Official Docs](https://laravel.com/docs/vite). Copy and understand every line before modifying it.

2. **Path alias `@` setup** — [Vite Docs — resolve.alias](https://vitejs.dev/config/shared-options.html#resolve-alias). One config change eliminates all `../../..` relative import paths across your entire codebase.

3. **Production build for AWS CloudFront** — `npm run build` outputs hashed filenames to `public/build/`. CloudFront caches them indefinitely. The `@vite()` Blade directive generates the correct URL automatically. [Laravel Vite — Asset Versioning](https://laravel.com/docs/vite#asset-versioning)

4. **Tailwind + PostCSS in the Vite pipeline** — [Tailwind with Vite installation guide](https://tailwindcss.com/docs/guides/vite) — shows exactly how PostCSS processes `@tailwind` directives during `npm run dev` and `npm run build`.

5. **ESLint + Prettier for a team** — [Vue ESLint setup guide](https://eslint.vuejs.org/user-guide/) — official plugin-vue ESLint rules so everyone's Vue code follows the same standards.

**Skill check:** Set up a fresh Vite project (no Laravel), add the Vue plugin, configure a `@` alias to `src/`, and confirm HMR works by editing a component live.

---

---

## ✅ Knowledge Checklist

### ☐ Explain what a bundler does and why we use one

A bundler takes your many source files (modules) and combines them into fewer, optimized files that browsers can load efficiently. Without bundling, serving 50 separate JS files means 50 network requests; with bundling, that becomes 1-2 files. Vite uses Rollup for production to handle this alongside other optimizations like minification and tree-shaking.

**End goal:** You can explain why `import { Button } from './components/Button.vue'` requires a build step, and describe what Vite outputs in `public/build/` after you run `npm run build`.

```bash
# Development server with HMR
npm run dev

# Production build outputs to public/build/
npm run build
ls -la public/build/

# Result: optimized, hashed, minified bundles ready for production
```

---

### ☐ Explain what HMR (Hot Module Replacement) is and why it matters

Hot Module Replacement lets you edit your Vue components and see changes in the browser instantly without a full page reload. Your component state, scroll position, and form inputs persist. This is the difference between "edit → wait 3 seconds → see change" (full reload) and "edit → see change in 100ms" (HMR). It transforms development from frustrating to flow-state.

**End goal:** You can save a Vue component file and watch your browser update live, understanding that Vite detects the file change and injects only that module without losing your application state.

```bash
# With HMR enabled (the default in 'npm run dev'):
# Edit resources/js/components/Counter.vue, save
# → Browser updates within 100ms
# → Counter state preserved
# → No full page reload needed

# Verify HMR is working by checking Vite's terminal output
# (look for "built in Xms" after each save)
```

---

### ☐ Configure a `@` path alias in `vite.config.js`

Path aliases eliminate relative import hell (`../../../components/Button.vue`). The `@` symbol conventionally maps to `resources/js/`, so you can import from `@/components/Button.vue` from anywhere in your codebase. This is a single config line in `resolve.alias` that makes your imports cleaner and your refactoring safer.

**End goal:** You can add the `@` alias to `vite.config.js`, then use `import Button from '@/components/Button.vue'` from any file, and have both Vite and your IDE resolve it correctly.

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import { resolve } from 'path'

export default defineConfig({
  resolve: {
    alias: {
      '@': resolve(__dirname, 'resources/js'),
    },
  },
})
```

---

### ☐ Add the Vue plugin to a Vite project

Vite is framework-agnostic by default — it doesn't know how to handle `.vue` files. The `@vitejs/plugin-vue` adds that support, teaching Vite to parse Single-File Components, extract their `<template>`, `<script>`, and `<style>`, and bundle them correctly. Without this plugin, Vite would error on any `.vue` import.

**End goal:** You can install the Vue plugin and add it to `vite.config.js`, then successfully import and use `.vue` components in your app.

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import laravel from 'laravel-vite-plugin'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [
    laravel({ input: ['resources/js/app.js'] }),
    vue(),
  ],
})
```

---

### ☐ Explain what `npm run build` produces and where the files go

`npm run build` runs Vite's production pipeline: minification, tree-shaking, code-splitting, and asset hashing. The output lands in `public/build/`, with filenames like `app.abc123def.js` and `app.xyz789.css`. These hashed names prevent browser caching issues — if the content changes, the hash changes, so users always get the latest version.

**End goal:** You can run `npm run build`, see the output in `public/build/`, and explain that these are the files Laravel serves to the browser in production.

```bash
npm run build

# Output structure:
# public/build/
#   app.a1b2c3d4.js         (minified Vue app)
#   manifest.json           (maps original names to hashed names)
```

---

### ☐ Explain why production build files have hashes in their names

Browser caching is powerful but dangerous: a user visits your site, the browser caches `app.js` forever, you deploy a bug fix, but the user still sees the old cached version. Vite solves this by including a content hash in the filename — if the code changes, the hash changes, the filename changes, and the browser fetches the new file. Only your CSS or JS that actually changed gets a new hash.

**End goal:** You understand that `app.a1b2c3d4.js` and `app.x9y8z7w6.js` are different versions of your app, and explain this to a colleague as "cache-busting through content hashing."

```bash
# First build
npm run build
# → public/build/app.a1b2c3d4.js

# After editing a component and rebuilding
npm run build
# → public/build/app.x9y8z7w6.js (different hash!)
```

---

### ☐ Use the `@vite()` Blade directive and explain what it outputs

In your Blade layout, `@vite(['resources/js/app.js'])` generates the correct `<script>` and `<link>` tags pointing to your bundled assets. In development, it points to Vite's dev server (http://localhost:5173 by default) for HMR. In production, it reads `public/build/manifest.json` and inserts the hashed filenames. You never hardcode script tags.

**End goal:** You can add `@vite(['resources/js/app.js', 'resources/css/app.css'])` to your Blade layout and understand that it dynamically outputs the correct URLs for both development and production.

```blade
<!-- resources/views/layouts/app.blade.php -->
<!DOCTYPE html>
<html>
  <head>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
  </head>
  <body>
    @yield('content')
  </body>
</html>

<!-- In development, outputs:
<link rel="stylesheet" href="http://localhost:5173/resources/css/app.css">
<script type="module" src="http://localhost:5173/resources/js/app.js"></script>

<!-- In production, outputs (from manifest.json):
<link rel="stylesheet" href="/build/app.a1b2c3d4.css">
<script type="module" src="/build/app.a1b2c3d4.js"></script>
-->
```

---

### ☐ Install and configure ESLint with the Vue plugin

ESLint catches potential bugs and style issues in your code before runtime. The `eslint-plugin-vue` extends ESLint to understand Vue syntax and rules. You install both ESLint and the plugin, create an `.eslintrc.json` config, and run `npx eslint resources/js/` to scan your files. Most teams integrate this into CI/CD so bad code never reaches production.

**End goal:** You can install ESLint, add the Vue plugin, create a config file, and run linting to catch issues like unused variables, missing keys in `v-for`, and non-reactive data patterns.

```bash
npm install --save-dev eslint eslint-plugin-vue
npx eslint --init   # Creates .eslintrc.json

# Add to .eslintrc.json:
# "extends": ["eslint:recommended", "plugin:vue/vue3-recommended"]

npx eslint resources/js/
```

---

### ☐ Explain what tree-shaking is and why it matters for bundle size

Tree-shaking removes unused code during the production build. If you import a utility library but only use one function, tree-shaking eliminates all the other functions from your final bundle. Modern bundlers like Rollup (used by Vite) are aggressive tree-shakers, but only if you write code they can analyze statically — avoid dynamic requires and use ES modules.

**End goal:** You can explain why `import { debounce } from 'lodash-es'` produces a smaller bundle than `import _ from 'lodash'`, and understand that dead code doesn't ship to production.

```javascript
// lodash-es uses ES modules, so tree-shaking works:
// Only debounce() gets bundled
import { debounce } from 'lodash-es'

// vs traditional lodash: entire library gets bundled
import _ from 'lodash'

// Verify with npm run build and inspect public/build/manifest.json
```

---

> 📖 Reference: [Vite Docs](https://vitejs.dev/guide/)

*Related: [[07-vue-js]] | [[08-css-frameworks-tailwind]] | [[10-laravel-framework]] | [[19-ci-cd]]*
