# 05 — Package Managers (npm & Composer)

> **Phase:** 2 — Frontend Development | **Before this:** [[04-version-control-git]] | **After this:** [[06-build-tools-and-vite]]

---

## What It Is

A package manager automates the process of installing, updating, and managing third-party libraries (packages) that your project depends on.

**npm (Node Package Manager)** — manages JavaScript dependencies. Every Vue project uses it.

**Composer** — manages PHP dependencies. Every Laravel project uses it.

Both work on the same principle: you declare your dependencies in a manifest file, and the package manager resolves, downloads, and locks the exact versions.

| | npm | Composer |
|---|---|---|
| Manifest file | `package.json` | `composer.json` |
| Lock file | `package-lock.json` | `composer.lock` |
| Install all deps | `npm install` | `composer install` |
| Add a package | `npm install vue` | `composer require laravel/sanctum` |
| Dev-only package | `npm install --save-dev vite` | `composer require --dev phpunit/phpunit` |
| Run a script | `npm run dev` | N/A (use Artisan) |

**Key concepts:**
- `dependencies` vs `devDependencies` — production vs development-only packages
- Semantic versioning — `^1.2.3` means "compatible with 1.x.x"
- Lock files — ensures every developer and every server installs the exact same versions
- `node_modules/` and `vendor/` — where packages live; never commit these to Git
- npm scripts — custom commands defined in `package.json` (e.g., `npm run dev` to start Vite)

---

## Why We Learn It

Every modern web project uses package managers. In a Laravel + Vue project, you'll use Composer to install PHP packages (Sanctum, Telescope, Horizon) and npm to install JavaScript packages (Vue, Vite, Tailwind, Axios). When a package has a security vulnerability, you run `npm audit fix` or `composer update`. When you onboard to a new project, `composer install && npm install` is your first command.

Understanding `package.json` also means you can add custom build scripts, which is the bridge to CI/CD automation.

---

## Resources

### 1. Laravel From Scratch (2026 Edition) — Composer & npm setup (Laracasts · Subscription)
[![Laracasts — Laravel From Scratch 2026](images/lc-laravel-from-scratch-2026.png)](https://laracasts.com/series/laravel-from-scratch-2026)
The series opens with environment setup — `composer create-project`, `npm install`, and `npm run dev`. This is the most practical introduction to how both package managers work together on a real project.

### 2. NPM Crash Course (YouTube · Free)
[![Traversy — NPM Crash Course](images/yt-npm-crash.png)](https://www.youtube.com/watch?v=jHDhaSSKmB0)
Brad Traversy's 23-minute course covers `npm init`, installing packages, `devDependencies`, npm scripts, and `package-lock.json`. Exactly what you need before touching a real project.

### 3. JavaScript Modules in 100 Seconds (YouTube · Free)
[![Fireship — JS Modules](images/yt-fireship-npm.png)](https://www.youtube.com/watch?v=-zM_WcckdmE)
Fireship's 3-minute explainer connects the dots between npm packages and the `import/export` system. Answers "why does `npm install` make `import Vue from 'vue'` work?"

---

## Real-Life / Project Examples

1. **New Laravel + Vue project from zero** — `composer create-project laravel/laravel my-app && cd my-app && npm install && npm run dev`. The exact sequence is shown in [Laravel From Scratch Episode 2](https://laracasts.com/series/laravel-from-scratch-2026).

2. **Installing Tailwind CSS via npm** — official guide: [Tailwind CSS — Installation with Vite](https://tailwindcss.com/docs/guides/vite). The `--save-dev` flag and why Tailwind is a devDependency is explained clearly here.

3. **Composer installing Laravel Sanctum** — `composer require laravel/sanctum`. [Laravel Docs — Sanctum Installation](https://laravel.com/docs/sanctum#installation) shows the full sequence including `vendor:publish`.

4. **Understanding lock files** — why `composer.lock` and `package-lock.json` exist and why you must commit them: [npm Docs — package-lock.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-lock-json)

5. **`npm audit fix` for security vulnerabilities** — [npm audit documentation](https://docs.npmjs.com/cli/v10/commands/npm-audit) — how to read audit output and apply fixes safely.

**Skill check:** `npm init` a fresh project, install `axios` as a production dependency and `vite` as a devDependency, then add a `"dev"` script. Open `package.json` and explain every field.

---

---

## ✅ Knowledge Checklist

### ☐ Explain the difference between `dependencies` and `devDependencies`

`dependencies` are packages your application needs to run in production — Vue, Axios, Pinia, Laravel Echo. `devDependencies` are tools used only during development — Vite (build tool), Tailwind CSS (preprocessor), ESLint (linter). When you deploy to production, you run `npm ci --omit=dev` or `npm install --production` to skip devDependencies, keeping your production bundle smaller and faster. Understanding this distinction is essential for keeping production deployments lean.

**End goal:** You classify packages correctly, understand why Vite and Tailwind are dev-only, and know that `npm install` includes devDependencies but production doesn't.

```json
{
  "dependencies": {
    "vue": "^3.4.0",
    "axios": "^1.7.4",
    "pinia": "^2.2.0"
  },
  "devDependencies": {
    "vite": "^6.0.0",
    "tailwindcss": "^4.0.0",
    "@vitejs/plugin-vue": "^5.0.0"
  }
}
```

---

### ☐ Explain what semantic versioning (`^1.2.3` vs `~1.2.3`) means

Semantic versioning is MAJOR.MINOR.PATCH — for `1.2.3`: 1 is major (breaking changes), 2 is minor (new features, backward compatible), 3 is patch (bug fixes). `^1.2.3` means "compatible with 1.x.x" (minor and patch updates allowed), `~1.2.3` means "compatible with 1.2.x" (patch updates only). You'll encounter this in every `package.json`. Using `^` is standard for libraries; `~` is more conservative. Understanding this prevents surprise breaking changes when `npm install` runs.

**End goal:** You read version ranges in `package.json`, understand what updates each range allows, and know why npm defaults to `^`.

```json
{
  "dependencies": {
    "vue": "^3.4.0",        /* Allows 3.5.0, 3.99.0, NOT 4.0.0 */
    "axios": "~1.7.4"       /* Allows 1.7.5, 1.7.99, NOT 1.8.0 */
  }
}
```

---

### ☐ Explain why `package-lock.json` exists and why you commit it to git

`package-lock.json` locks exact versions of every package (including transitive dependencies). Without it, different developers or CI/CD environments might install slightly different versions. `package-lock.json` ensures reproducibility: running `npm ci` installs exact locked versions every time. You always commit this file to git. It's why you run `npm ci` in production/CI and `npm install` locally (install may update the lock file).

**End goal:** You commit `package-lock.json`, use `npm ci` in CI/production, and understand why reproducibility matters.

```bash
# Local development: may update package-lock.json if new versions exist
npm install

# CI and production: exact reproducible install
npm ci
```

---

### ☐ Add a custom npm script and run it

npm scripts are custom commands defined in `package.json` under `scripts`. They're the interface to build tools, linters, and deployment tasks. `npm run dev` (defined as `vite`), `npm run build`, `npm run lint` are all scripts. You can add `"test": "vitest"` or `"format": "prettier --write ."` and run them with `npm run test`. This is how you automate development workflows.

**End goal:** You add scripts to `package.json`, run them with `npm run`, and understand that scripts are just shell commands.

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint src --fix",
    "format": "prettier --write .",
    "test": "vitest"
  }
}
```

Then run:
```bash
npm run dev      # Starts Vite dev server
npm run build    # Builds for production
npm run lint     # Lints and fixes code
```

---

### ☐ Use `npm ci` vs `npm install` and explain when each is correct

`npm install` is for local development — it installs packages and may update `package-lock.json` if versions have changed. `npm ci` (clean install) is for CI and production — it installs exact locked versions and errors if the lock file is out of sync. In GitHub Actions, Docker, or production servers, always use `npm ci`. Locally, use `npm install`. This distinction prevents "it works on my machine" problems.

**End goal:** You use `npm ci` in CI/production pipelines, `npm install` locally, and understand why they differ.

```bash
# Local development: allows updates
npm install

# CI/production: strict reproducibility
npm ci
```

---

### ☐ Install a package as dev-only and explain why Tailwind is devDependency

Use `npm install --save-dev package-name` or `npm i -D package-name` to install a development-only package. Tailwind CSS is a dev-only dependency because it's a CSS preprocessor: `npm run build` compiles your CSS into final stylesheets, and the Tailwind package itself isn't needed in production. Same with Vite, ESLint, and test runners. Understanding this prevents bloated production bundles.

**End goal:** You install dev packages correctly, explain why CSS/build tools are dev-only, and verify your dependencies are classified correctly.

```bash
# Install Tailwind as dev-only
npm install --save-dev tailwindcss

# In package.json
{
  "devDependencies": {
    "tailwindcss": "^4.0.0"
  }
}
```

---

### ☐ Use Composer to install a Laravel package and publish its config

Composer installs PHP packages (Laravel extensions, libraries). Many packages include config files or migrations that need to be published into your project. The command `php artisan vendor:publish --provider="..."` copies these files. For example, `composer require laravel/sanctum` adds API authentication, then `php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"` publishes its config file so you can customize it. This pattern is standard in Laravel.

**End goal:** You install Laravel packages with Composer, publish their configs, run migrations, and understand why some packages require extra setup steps.

```bash
# Install Laravel Sanctum
composer require laravel/sanctum

# Publish the config and migrations
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"

# Run the migrations
php artisan migrate
```

---

### ☐ Explain what `composer.lock` is and why it must be committed

`composer.lock` is to Composer what `package-lock.json` is to npm — it locks exact versions of every PHP package. Always commit it to git. When a new developer clones the project or you deploy, `composer install` reads the lock file and installs exact versions. Without it, different environments might have different versions and cause "it works on my machine" bugs. This file is critical for reproducibility.

**End goal:** You commit `composer.lock`, run `composer install` (not `composer update`) in production/CI, and understand lock file importance.

```bash
# Local: may update composer.lock
composer install

# Production/CI: exact reproducibility
composer install  # Uses existing composer.lock
```

---

### ☐ Run `npm audit` and interpret the output

`npm audit` scans your packages for known security vulnerabilities. It reports vulnerabilities by severity (critical, high, moderate, low) and suggests fixes. `npm audit fix` automatically patches fixable vulnerabilities. You should run this regularly, especially before deployment. Most projects run it in CI. Understanding the output helps you decide which vulnerabilities to fix immediately vs. defer.

**End goal:** You run `npm audit`, read the vulnerability list, use `npm audit fix` to patch, and decide when to force-upgrade a package for a fix.

```bash
# Check for vulnerabilities
npm audit

# Example output:
# found 3 vulnerabilities (1 critical, 2 high)
# run `npm audit fix` to fix them

# Automatically fix what it can
npm audit fix

# Fix force-upgrade if needed
npm audit fix --force
```

---

> 📖 Reference: [npm Docs — package.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-json)

*Related: [[06-build-tools-and-vite]] | [[10-laravel-framework]] | [[07-vue-js]]*
