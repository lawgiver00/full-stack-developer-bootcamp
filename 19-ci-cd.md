# 19 — CI/CD (GitHub Actions)

> **Phase:** 6 — Infrastructure & Deployment | **Before this:** [[18-aws-deployment]] | **After this:** [[20-monitoring]]
> **Roadmap node:** GitHub Actions → Checkpoint — CI/CD

---

## What It Is

**CI (Continuous Integration)** — automatically running tests every time code is pushed to a shared repository, so broken code is caught immediately rather than at deployment time.

**CD (Continuous Deployment/Delivery)** — automatically deploying code to a server after it passes CI, so every merge to `main` becomes a production deploy without manual steps.

**GitHub Actions** is the CI/CD platform built into GitHub. You define workflows in `.yml` files inside `.github/workflows/`. GitHub runs them on every push, pull request, or schedule.

**A basic Laravel CI workflow:**

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_DATABASE: testing
          MYSQL_ROOT_PASSWORD: password
        ports: ['3306:3306']

    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'

      - name: Install dependencies
        run: composer install --no-interaction

      - name: Copy .env
        run: cp .env.example .env && php artisan key:generate

      - name: Run tests
        run: php artisan test
```

**Key concepts:**
- **Workflow** — a YAML file that defines when and what to run
- **Job** — a set of steps that run on a single machine
- **Step** — a single command or action
- **Action** — a reusable unit of workflow logic (e.g., `actions/checkout`, `shivammathur/setup-php`)
- **Secrets** — encrypted environment variables stored in GitHub (`Settings → Secrets`); used for AWS credentials, SSH keys, etc.
- **Matrix builds** — running the same job across multiple PHP/Node versions simultaneously
- **Environments** — GitHub's concept of staging and production, with deployment protection rules

---

## Why We Learn It

Without CI/CD, deploying is a manual, error-prone process: SSH to the server, `git pull`, `composer install`, `php artisan migrate`, restart services. Someone forgets a step. A migration breaks. A test that would have caught it was skipped. Production is down.

With CI/CD, every PR is automatically tested before merge. Every merge to `main` automatically deploys. The same steps run every time in a clean environment. Deploying becomes a non-event instead of an anxiety-inducing ritual.

This is standard practice at every professional development team. If you can't set up a CI/CD pipeline, you will be the person holding everyone else back.

---

## Resources

### 1. Continuous Integration with GitHub Actions (Laracasts · Subscription)
[![Laracasts — GitHub Actions](images/lc-github-actions.png)](https://laracasts.com/series/continuous-integration-with-github-actions)
Jeffrey Way's Laravel-specific CI/CD series. Covers workflow YAML syntax, running tests on every push, MySQL services in CI, deploy jobs, and secrets management — all in a Laravel context.

### 2. GitHub Actions — The Complete Guide (Udemy · Subscription)
[![Udemy — GitHub Actions](images/ud-github-actions.png)](https://www.udemy.com/course/github-actions-the-complete-guide/)
Maximilian Schwarzmüller's 12-hour comprehensive course. Covers every aspect of GitHub Actions: triggers, jobs, steps, matrix builds, environments, reusable workflows, and deployment patterns.

### 3. GitHub Actions Tutorial — CI/CD Pipeline from Scratch (YouTube · Free)
[![YouTube — GitHub Actions Tutorial](images/yt-github-actions-crash.png)](https://www.youtube.com/watch?v=R8_veQiYBjI)
TechWorld with Nana's 32-minute CI/CD walkthrough. Creates a real GitHub Actions workflow from scratch. Good orientation before diving into the full courses.

---

## Real-Life / Project Examples

1. **Automatic test runs on PRs** — every time a developer opens a PR, GitHub Actions spins up an Ubuntu container, installs PHP 8.3, creates a test database, runs `php artisan test`. If any test fails, the PR shows a red X and cannot be merged until fixed. The team's `main` branch stays green.

2. **Deploy to EC2 on push to main** — after tests pass on `main`, a second job SSHs into the EC2 instance (using a private key stored as a GitHub Secret) and runs the deployment script: `git pull`, `composer install --no-dev`, `php artisan migrate --force`, `php artisan optimize`, `sudo systemctl reload php8.3-fpm`. Fully automated.

3. **Deploying to AWS with Laravel Forge** — Forge (Laravel's official server management tool) has a built-in deployment webhook. Your GitHub Actions workflow calls the webhook URL (stored as a Secret) after tests pass. Forge handles the rest.

4. **Running npm build in CI** — your Vue assets need to be compiled. The workflow includes Node.js setup and `npm ci && npm run build` before deploying. The built assets are either uploaded to S3 or included in the deploy.

5. **Matrix testing across PHP versions** — before a major Laravel version upgrade, you configure a matrix to run tests against PHP 8.2 and 8.3 simultaneously. Any deprecations show up before you commit to the upgrade.

**Skill check (roadmap.sh CI/CD Checkpoint):** Create a `.github/workflows/tests.yml` for your Laravel blog API project. It should run on every push and pull request, install dependencies, set up a MySQL service, run `php artisan test`, and block merges if tests fail.

---

---

## ✅ Knowledge Checklist

### ☐ Write a GitHub Actions workflow YAML from scratch

A GitHub Actions workflow is a YAML file in `.github/workflows/` that defines when and what to run. Workflows trigger on `push`, `pull_request`, or scheduled events. Each workflow contains jobs, and each job contains steps. You write the YAML by hand — no UI builder needed.

**End goal:** You can write a basic `.github/workflows/test.yml` file from scratch that runs on every push and pull request.

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: php artisan test
```

---

### ☐ Configure a MySQL service container in a workflow

GitHub Actions runs jobs in a clean container. To test your Laravel app against a real MySQL database, you define a `services:` section that spins up a MySQL container with environment variables. The container is accessible on localhost inside the job's steps.

**End goal:** You can add a MySQL service to your workflow, run migrations against it, and execute your test suite successfully.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: password
          MYSQL_DATABASE: testing
        ports: ['3306:3306']
        options: --health-cmd="mysqladmin ping" --health-retries=5
    steps:
      - uses: actions/checkout@v4
      - name: Run migrations
        run: php artisan migrate --force
```

---

### ☐ Use a GitHub Secret in a workflow without exposing it in logs

GitHub Secrets are encrypted environment variables stored in your repository settings. When you reference a secret in a workflow (e.g., `${{ secrets.DEPLOY_KEY }}`), GitHub automatically masks its value in logs — it will never appear as plain text in job output, protecting credentials from accidental exposure.

**End goal:** You can create a secret in your GitHub repository settings and use it in a workflow step without worrying about it leaking in logs.

```yaml
steps:
  - name: Deploy
    run: curl -X POST "${{ secrets.FORGE_DEPLOY_URL }}"
    # Even if this fails, the actual URL value is masked in the log
```

---

### ☐ Block PR merges when a required workflow fails

You can configure branch protection rules in GitHub to require certain workflows to pass before a PR can be merged. If your `Tests` workflow fails, the PR shows a red X and the merge button is disabled. This ensures no broken code reaches `main`.

**End goal:** You understand how to set branch protection rules (`Settings → Branches`) so PRs cannot be merged without a passing workflow.

---

### ☐ Write a deploy job that only runs after tests pass on `main`

A workflow can have multiple jobs. You can use the `needs:` keyword to make one job depend on another, and the `if:` condition to run a job only on a specific branch and event. This creates a two-stage pipeline: tests run first, and if they pass, deployment runs automatically.

**End goal:** You can write a `deploy` job that only executes after the `test` job succeeds, and only when pushing to `main`.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: php artisan test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - name: Trigger Forge deployment
        run: curl -X POST "${{ secrets.FORGE_DEPLOY_URL }}"
```

---

### ☐ Explain what `needs:` does in a multi-job workflow

The `needs:` keyword creates a dependency between jobs. If job A has `needs: B`, job A will not start until job B completes. If B fails, A is skipped. This ensures sequential execution and prevents deploying code that didn't pass tests.

**End goal:** You understand that `needs:` enforces job ordering and allows you to build multi-stage pipelines (test → build → deploy).

---

### ☐ Run tests in parallel across two PHP versions using a matrix

A `strategy.matrix` allows you to run the same job with different variable combinations. For example, `php-version: [8.2, 8.3]` runs the job twice — once with PHP 8.2 and once with 8.3 — in parallel. This catches version-specific issues before deployment.

**End goal:** You can configure a matrix to test your Laravel app against multiple PHP versions simultaneously.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        php-version: [8.2, 8.3]
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php-version }}
      - run: composer install
      - run: php artisan test
```

---

### ☐ Trigger a Forge deploy webhook from a GitHub Actions step

Laravel Forge provides a deploy webhook URL. When you POST to it from GitHub Actions after tests pass, Forge automatically pulls your code, runs migrations, clears caches, and restarts services on your server. This is the simplest way to automate deployments without managing SSH keys in GitHub.

**End goal:** You can retrieve your Forge webhook URL, store it as a GitHub Secret, and call it from a GitHub Actions step to trigger a production deployment.

```yaml
- name: Trigger Forge deployment
  run: curl --silent --fail -X POST "${{ secrets.FORGE_DEPLOY_URL }}"
```

> 📖 Reference: [GitHub Actions Docs](https://docs.github.com/en/actions)

*Related: [[04-version-control-git]] | [[15-testing]] | [[18-aws-deployment]] | [[20-monitoring]]*
