# Roadmap Checkpoints (from roadmap.sh/full-stack)

> This file maps the official roadmap.sh/full-stack checkpoints to our LAMP/Vue/Laravel stack. The roadmap recommends Node.js + PostgreSQL + React — we substitute PHP/Laravel + MySQL + Vue. The learning order and checkpoint structure is identical.

---

## ✅ Checkpoint 1 — Static Webpages
**Roadmap topics covered:** [[01-internet-fundamentals]], [[02-html-and-css]]

**Build this:** A multi-page static website with a navigation header, homepage, about page, and contact form (no backend yet). Use semantic HTML5 and a responsive CSS layout with Flexbox or Grid. Deploy to GitHub Pages (free).

**You're ready when you can:** Build a page layout from scratch without looking up `display: flex` syntax.

---

## ✅ Checkpoint 2 — Interactivity
**Roadmap topics covered:** [[03-javascript-fundamentals]]

**Build this:** Add JavaScript to your static site — a working contact form that validates inputs and shows success/error messages without a page reload. Fetch a public API (e.g., weather or GitHub user data) and display the results.

**You're ready when you can:** Explain what happens in `fetch('/api').then(res => res.json()).then(data => console.log(data))` line by line.

---

## ✅ Checkpoint 3 — External Packages
**Roadmap topics covered:** [[05-package-managers-npm]], [[06-build-tools-and-vite]]

**Build this:** Set up a Vite project from scratch (no framework). Install and use two npm packages — one for utility functions (like `date-fns`) and one UI-related. Configure a path alias. Confirm HMR works.

**You're ready when you can:** Explain what `package-lock.json` is for and why you should commit it to Git.

---

## ✅ Checkpoint 4 — Collaborative Work
**Roadmap topics covered:** [[04-version-control-git]]

**Build this:** Create a GitHub repo for one of your previous projects. Make three feature branches, open PRs for each, leave comments on your own PRs as if reviewing them, and merge them. Write a `.gitignore` that excludes `node_modules/`, `.env`, and OS files.

**You're ready when you can:** Resolve a merge conflict without panicking.

---

## ✅ Checkpoint 5 — Frontend Apps
**Roadmap topics covered:** [[07-vue-js]], [[08-css-frameworks-tailwind]]

> Note: roadmap.sh suggests React here. We use Vue. The skill is the same: a component-based reactive framework.

**Build this:** A single-page Vue 3 app (with Vite) that consumes a public REST API. Should have: multiple components, computed properties, v-for rendering, a search filter, and styling with Tailwind CSS.

**You're ready when you can:** Explain the difference between `ref()` and `reactive()` and when you'd choose each.

---

## ✅ Checkpoint 6 — CLI Apps
**Roadmap topics covered:** [[09-php-fundamentals]], [[16-linux-and-cli]]

> Note: roadmap.sh suggests Node.js here. We use PHP + Laravel's Artisan CLI.

**Build this:** Write a custom Artisan command (`php artisan app:import-users`) that reads a CSV file, validates each row, and inserts users into the database — skipping duplicates and logging errors.

**You're ready when you can:** SSH into a Linux server and navigate the filesystem, read logs, and restart services without looking up syntax.

---

## ✅ Checkpoint 7 — Simple CRUD Apps
**Roadmap topics covered:** [[10-laravel-framework]], [[11-databases-mysql]]

> Note: roadmap.sh suggests PostgreSQL here. We use MySQL. The CRUD patterns are identical.

**Build this:** A full Laravel CRUD application — posts with titles, bodies, and published status. Web routes with Blade templates for the UI. Full create/read/update/delete. MySQL database with proper migrations. Deployed to a local development environment with `php artisan serve`.

**You're ready when you can:** Write a migration that adds a nullable foreign key to an existing table and roll it back cleanly.

---

## ✅ Checkpoint 8 — Complete App
**Roadmap topics covered:** [[11-databases-mysql]], [[17-redis]], [[12-restful-apis]], [[13-authentication-and-security]], [[15-testing]]

**Build this:** A fully authenticated REST API (Sanctum) consumed by a Vue SPA. Features: user registration/login, token auth, CRUD for a resource (posts, tasks, etc.), Redis caching on list endpoints, background job for email on registration, and Pest feature tests covering auth and CRUD.

**You're ready when you can:** Explain the difference between a 401 and 403, how Sanctum tokens differ from session cookies, and how to debug a queue job that silently fails.

---

## ✅ Checkpoint 9 — Deployment
**Roadmap topics covered:** [[16-linux-and-cli]], [[18-aws-deployment]]

**Build this:** Deploy your Complete App to AWS manually. EC2 (Ubuntu) + Nginx + PHP-FPM + MySQL RDS. HTTPS via CloudFront + ACM. Files on S3. Email via SES. Custom domain in Route53. Document every step.

**You're ready when you can:** Explain what a VPC subnet is and why your database should be in a private one.

---

## ✅ Checkpoint 10 — Monitoring
**Roadmap topics covered:** [[20-monitoring]]

**Build this:** Configure Monit on your EC2 instance to supervise Nginx and PHP-FPM. Set up Flare (or Sentry) for exception tracking. Configure CloudWatch alarms for CPU and RDS connections. Add UptimeRobot for external uptime checks.

**You're ready when you can:** Be woken up at 3am by a Monit alert and know exactly what commands to run to diagnose the issue.

---

## ✅ Checkpoint 11 — CI/CD
**Roadmap topics covered:** [[19-ci-cd]]

**Build this:** A GitHub Actions workflow that runs your full test suite on every PR, and a second workflow that deploys to your EC2 instance on every push to `main` — only after tests pass. No manual SSH deploys.

**You're ready when you can:** Explain why you should deploy to a staging environment before production, and set one up.

---

## 🔵 Checkpoint 12 — Automation (Ansible)
> From roadmap.sh — Checkpoint: Automation. Advanced DevOps territory.

Ansible automates server provisioning — instead of manually running `apt install`, you write playbooks that configure servers idempotently. One playbook can set up a brand new EC2 instance from scratch. Research: Ansible vs Terraform, when to use each.

**Build this:** An Ansible playbook that provisions a fresh Ubuntu EC2 instance: installs Nginx, PHP 8.3, Composer, sets up a Laravel app directory, and configures the Nginx vhost.

---

## 🔵 Checkpoint 13 — Infrastructure (Terraform)
> From roadmap.sh — Checkpoint: Infrastructure. Advanced DevOps territory.

Terraform is Infrastructure as Code — you define your entire AWS infrastructure (VPC, subnets, EC2, RDS, S3, Route53) in `.tf` files, commit them to Git, and `terraform apply` creates or updates everything. Infrastructure becomes reproducible and version-controlled.

**Build this:** A Terraform configuration that creates a VPC with public and private subnets, an EC2 instance in the public subnet, and an RDS MySQL instance in the private subnet.

---

*Return to [[INDEX]]*
