# 08 — CSS Frameworks & Tailwind CSS

> **Phase:** 2 — Frontend Development | **Before this:** [[07-vue-js]] | **After this:** [[09-php-fundamentals]]

---

## What It Is

CSS frameworks provide pre-built styles so you're not writing CSS from scratch on every project. There are two dominant approaches:

**Component-based** (Bootstrap, Bulma) — pre-built components with their own HTML structure and class names. You get a nav, a card, a modal. Fast to start, but opinionated and harder to customize.

**Utility-first** (Tailwind CSS) — dozens of small, single-purpose CSS classes that you compose directly in HTML. No pre-built components — you assemble them from primitives.

**Why we use Tailwind:**

```html
<!-- Tailwind: classes tell you exactly what the element looks like -->
<button class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-4 rounded-lg shadow">
  Submit
</button>

<!-- vs traditional CSS: you have to context-switch to a separate file -->
<button class="btn btn-primary">Submit</button>
```

**Key Tailwind concepts:**
- Utility classes — `flex`, `grid`, `p-4`, `mt-2`, `text-xl`, `font-bold`, `rounded`, `shadow`
- Responsive prefixes — `md:flex-row`, `lg:grid-cols-3` (mobile-first by default)
- State variants — `hover:bg-blue-700`, `focus:ring-2`, `disabled:opacity-50`
- Dark mode — `dark:bg-gray-900`
- The `@apply` directive — extracting repeated utility combinations into a CSS class
- Tailwind config — `tailwind.config.js` for custom colors, fonts, spacing

---

## Why We Learn It

Tailwind is the dominant CSS approach in the Laravel/Vue ecosystem. Laravel Breeze (the official starter kit) ships with Tailwind. Filament (Laravel admin panel) uses Tailwind. The Laracasts series you're following uses it. You'll see it on every new project.

More practically: Tailwind eliminates the "naming things" problem in CSS. You never write `.card-header-inner-wrapper`. The styles are co-located with your Vue components, which fits the component model perfectly. And because Tailwind purges unused classes at build time, production CSS is tiny.

---

## Resources

### 1. Tailwind CSS Full Course for Beginners (YouTube · Free)
[![Dave Gray — Tailwind Course](images/yt-tailwind-crash.png)](https://www.youtube.com/watch?v=lCxcTsOHrjo)
Dave Gray's 4-hour comprehensive Tailwind course covers every utility class category, responsive design, dark mode, and building real UI components. The best free Tailwind resource available.

### 2. Tailwind CSS From Scratch (Udemy · Subscription)
[![Udemy — Tailwind From Scratch](images/ud-tailwind-scratch.png)](https://www.udemy.com/course/tailwind-from-scratch/)
Brad Traversy's 12.5-hour course builds multiple real projects using Tailwind. Strong on responsive layouts and component patterns. Use this to move from "I know the classes" to "I can design with Tailwind."

### 3. Tailwind in 100 Seconds (YouTube · Free)
[![Fireship — Tailwind 100s](images/yt-fireship-tailwind.png)](https://www.youtube.com/watch?v=mr15Xzb1Ook)
Fireship's 2-minute overview of the utility-first philosophy. Watch this first to understand *why* Tailwind works differently from traditional CSS.

---

## Real-Life / Project Examples

1. **Laravel Breeze Tailwind scaffolding** — install Breeze and read the generated auth pages: `php artisan breeze:install vue`. The login, register, and dashboard pages are real-world Tailwind in action. [Laravel Breeze Docs](https://laravel.com/docs/starter-kits#laravel-breeze)

2. **Reusable `<AppButton>` Vue component with variant props** — pattern from [Vue School — Reusable Components with Tailwind](https://vueschool.io/articles/vuejs-tutorials/build-reusable-vue-components-with-tailwind-css/)

3. **Responsive sidebar layout** — [Flowbite — Sidebar component](https://flowbite.com/docs/components/sidebar/) shows real Tailwind classes for the most common app layout. Read the source, understand every class.

4. **Dark mode implementation** — [Tailwind Docs — Dark Mode](https://tailwindcss.com/docs/dark-mode). The `class` strategy + a Vue composable that toggles `dark` on `<html>` gives you full dark mode with zero custom CSS.

5. **Forum post cards** — [Build a Forum With Laravel](https://laracasts.com/series/build-a-forum-with-laravel) styles all post cards, user avatars, and reply threads entirely with Tailwind in Blade templates.

**Skill check:** Rebuild the [[02-html-and-css]] skill check (header, two-column main, footer, responsive) using only Tailwind classes. Then add a dark mode toggle.

---

---

## ✅ Knowledge Checklist

### ☐ Build a responsive card grid using only Tailwind utility classes

Cards are the bread and butter of modern UIs. Building one from scratch with Tailwind teaches you how utilities compose: `grid` for layout, `gap` for spacing between items, `bg` for backgrounds, `rounded` for corners, `shadow` for depth, and `overflow-hidden` to contain the border radius. Doing this without a pre-built card component shows you're thinking in utility-first.

**End goal:** You can build a responsive card grid (1 column on mobile, 2 on tablet, 3 on desktop) with image, title, excerpt, and button, styled entirely with Tailwind classes, with no custom CSS.

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 p-4">
  <div class="bg-white dark:bg-gray-800 rounded-xl shadow-md overflow-hidden
              hover:shadow-lg transition-shadow duration-200">
    <img src="/post-image.jpg" alt="Post" class="w-full h-48 object-cover">
    <div class="p-4">
      <h2 class="text-xl font-bold text-gray-900 dark:text-white">Post Title</h2>
      <p class="text-gray-600 dark:text-gray-400 text-sm mt-1">
        by John Doe · April 5, 2026
      </p>
      <p class="text-gray-700 dark:text-gray-300 mt-2 line-clamp-3">
        Post excerpt goes here...
      </p>
      <a href="/posts/1"
         class="inline-block mt-4 px-4 py-2 bg-blue-600 text-white rounded-lg
                text-sm font-semibold hover:bg-blue-700 transition-colors">
        Read More
      </a>
    </div>
  </div>
</div>
```

---

### ☐ Use `flex`, `grid`, `gap`, `p-*`, `m-*`, `text-*`, `font-*`, `rounded`, `shadow`

These are the core utilities you'll use in 80% of your HTML. `flex` and `grid` handle layout, `gap` adds spacing between children, `p-*` and `m-*` control padding and margin, `text-*` and `font-*` style typography, `rounded` rounds corners, and `shadow` adds depth. Master these and you can build almost any UI.

**End goal:** You can visually design a component using only these utilities, adjusting spacing, layout, typography, and visual polish without touching custom CSS.

```html
<!-- Flexbox example: horizontal layout with spacing -->
<div class="flex gap-4 p-6">
  <button class="px-4 py-2 bg-blue-600 text-white rounded font-semibold">
    Click me
  </button>
  <p class="text-lg text-gray-700 m-auto">
    This button and text are side-by-side
  </p>
</div>

<!-- Grid example: 3-column layout -->
<div class="grid grid-cols-3 gap-8 p-6">
  <div class="rounded-lg shadow-md p-4">Column 1</div>
  <div class="rounded-lg shadow-md p-4">Column 2</div>
  <div class="rounded-lg shadow-md p-4">Column 3</div>
</div>
```

---

### ☐ Apply responsive prefixes: `sm:`, `md:`, `lg:`, `xl:`

Responsive design in Tailwind means prefixing utilities with breakpoints. `md:text-lg` means "on medium screens and up, make the text large." Tailwind is mobile-first by default — unprefixed classes apply to all screens, then breakpoint prefixes override as the screen grows. This eliminates media queries and keeps styling adjacent to your HTML.

**End goal:** You can design a page that stacks on mobile (full width), becomes a two-column layout on tablets, and three-column on desktop, using only responsive prefixes and no media queries.

```html
<!-- Mobile-first responsive design -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  <div class="text-base md:text-lg lg:text-xl font-normal md:font-semibold">
    Text size and weight increase on larger screens
  </div>
</div>

<!-- Navigation that stacks on mobile, flexes horizontally on md+ -->
<nav class="flex flex-col md:flex-row gap-2 md:gap-8">
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/contact">Contact</a>
</nav>
```

---

### ☐ Apply state variants: `hover:`, `focus:`, `disabled:`, `group-hover:`

State variants let you style elements based on user interaction without JavaScript. `hover:bg-blue-700` darkens the background on hover, `focus:ring-2` adds a ring on focus (accessibility), `disabled:opacity-50` dims disabled buttons, and `group-hover:` styles children when the parent is hovered. These are critical for interactive components.

**End goal:** You can style a button that changes color on hover, shows a focus ring when tabbed to, dims when disabled, and make a card's children react when the parent is hovered.

```html
<!-- Button with hover, focus, disabled states -->
<button class="px-4 py-2 bg-blue-600 text-white rounded
               hover:bg-blue-700
               focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2
               disabled:opacity-50 disabled:cursor-not-allowed">
  Click me
</button>

<!-- Card where image scales on hover -->
<div class="group border rounded overflow-hidden">
  <img src="/image.jpg" class="group-hover:scale-105 transition-transform" />
  <h3 class="group-hover:text-blue-600 transition-colors">Title</h3>
</div>
```

---

### ☐ Implement dark mode with `dark:` prefix and a class toggle on `<html>`

Dark mode in Tailwind is simple: prefix any class with `dark:` (e.g., `dark:bg-gray-900`) and toggle the `dark` class on your `<html>` element. When `<html class="dark">`, all `dark:` prefixed classes activate. This eliminates JavaScript complexity — you just toggle one class and Tailwind handles the cascading color changes.

**End goal:** You can design a UI with both light and dark variants using `dark:` prefixes, then toggle dark mode by adding/removing the `dark` class on `<html>`, and verify it works by toggling in your browser's DevTools.

```html
<!-- Dark mode example -->
<div class="bg-white dark:bg-gray-900 text-black dark:text-white">
  <button class="bg-blue-600 dark:bg-blue-500 hover:bg-blue-700 dark:hover:bg-blue-600">
    Button
  </button>
</div>

<!-- Toggle dark mode with this JavaScript -->
<script>
function toggleDarkMode() {
  document.documentElement.classList.toggle('dark')
  localStorage.setItem('darkMode', document.documentElement.classList.contains('dark'))
}
</script>
```

---

### ☐ Use `@apply` to extract a repeated utility combination into a CSS class

When you find yourself copy-pasting the same utility class combo across many elements, `@apply` extracts it into a reusable CSS class. This keeps your HTML clean while preserving the benefits of utilities. It's a last resort — only use `@apply` when utilities truly repeat, not as an excuse to avoid learning Tailwind.

**End goal:** You can identify repeated utility patterns in your HTML, extract them with `@apply` in your CSS, and use the new class to keep your markup DRY.

```css
/* resources/css/app.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn-primary {
    @apply px-4 py-2 bg-blue-600 text-white rounded-lg font-semibold
           hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500;
  }

  .card {
    @apply bg-white dark:bg-gray-800 rounded-xl shadow-md overflow-hidden;
  }
}
```

```html
<!-- Now use the extracted classes -->
<button class="btn-primary">Submit</button>
<div class="card"><!-- content --></div>
```

---

### ☐ Configure `tailwind.config.js` to add a custom color and font

Every project has brand colors and fonts. `tailwind.config.js` extends Tailwind's defaults: add your brand blue to the color palette, add your font family to `theme.fontFamily`, and Tailwind generates all the variants automatically. `text-brand-blue`, `bg-brand-blue`, `border-brand-blue` all work without you writing CSS.

**End goal:** You can open `tailwind.config.js`, add your company's brand color and custom font, save it, and use `bg-brand-primary` and `font-sans` across your templates.

```javascript
// tailwind.config.js
export default {
  theme: {
    extend: {
      colors: {
        brand: {
          primary: '#0F766E',   // Your brand color
          secondary: '#06B6D4',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        serif: ['Merriweather', 'Georgia', 'serif'],
      },
    },
  },
}
```

```html
<!-- Now use custom colors and fonts -->
<div class="bg-brand-primary font-sans text-white">
  Branded content here
</div>
```

---

### ☐ Explain why Tailwind's CSS output is small in production (content scanning + purge)

Tailwind generates thousands of utility classes. In development, you get all of them for speed. Before shipping, Tailwind scans your template files, finds which classes you actually used (e.g., `bg-blue-600`, `text-lg`), and removes everything else from the final CSS. This purging shrinks your CSS from hundreds of KB to tens of KB. The `content` array in `tailwind.config.js` tells Tailwind where to scan.

**End goal:** You can explain to a colleague why your final `app.css` is only 15 KB when there are 10,000+ possible Tailwind classes, and why updating the `content` array is important when you add new template directories.

```javascript
// tailwind.config.js — the content array tells Tailwind where to scan
export default {
  content: [
    './resources/views/**/*.blade.php',      // Blade templates
    './resources/js/**/*.vue',                // Vue components
    './resources/js/**/*.js',                 // JS files with classes
  ],
  theme: { /* ... */ },
}

// Build process:
// 1. Scan all files matching content patterns
// 2. Find all class names (bg-blue-600, text-lg, etc.)
// 3. Generate only CSS for those classes
// 4. Output tiny CSS file (~15-30 KB typical)

// npm run build
// ✓ Generated public/build/app.abc123def.css (18 KB)
```

---

> 📖 Reference: [Tailwind CSS Docs](https://tailwindcss.com/docs)

*Related: [[07-vue-js]] | [[02-html-and-css]] | [[10-laravel-framework]] | [[22-vue-spas-and-inertia]]*
