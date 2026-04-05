# 04 — Version Control & Git

> **Phase:** 1 — Foundations | **Before this:** [[03-javascript-fundamentals]] | **After this:** [[05-package-managers-npm]]

---

## What It Is

Git is a distributed version control system — it tracks every change ever made to your code, lets you roll back mistakes, work on new features in isolation (branches), and collaborate with other developers without overwriting each other's work.

**GitHub** is the hosting platform for Git repositories. It's also where code review, pull requests, and team collaboration happen.

**Key concepts:**
- Repository (repo) — the project folder under Git's tracking
- Commit — a saved snapshot of your changes, with a message explaining what changed
- Branch — a parallel version of the codebase for a feature or fix
- Merge — combining changes from one branch into another
- Pull Request (PR) — requesting that your branch be reviewed and merged
- Clone / Fork — copying a remote repo locally or into your own GitHub account
- `.gitignore` — files Git should never track (`.env`, `node_modules/`, `vendor/`)
- Remote — the version of the repo stored on GitHub (or GitLab, Bitbucket, etc.)

**The daily workflow:**
```
git pull origin main        # get the latest code
git checkout -b feature/my-feature  # create a branch
# ... make changes ...
git add .
git commit -m "Add post pagination"
git push origin feature/my-feature
# open a Pull Request on GitHub
```

---

## Why We Learn It

Git is non-negotiable in professional development. Every team, every company, every open source project uses it. If you can't use Git, you can't collaborate. More importantly, Git is your safety net — commit often, and you can always undo. Without it, a bad change can destroy a day of work.

Laravel itself is installed via Composer, which resolves packages from GitHub. When you deploy to AWS, your CI/CD pipeline pulls from a GitHub repo. When you submit work for code review, it happens in a GitHub PR.

This is also where you build the discipline of writing clear commit messages — a professional habit that makes the team's history readable.

---

## Resources

### 1. Git & GitHub Bootcamp (Udemy · Subscription)
[![Udemy — Git Bootcamp](images/ud-git-bootcamp.png)](https://www.udemy.com/course/git-and-github-bootcamp/)
Colt Steele's 17-hour course is the most thorough Git resource for beginners. Covers branching, merging, rebasing, cherry-picking, reflogs, and GitHub collaboration workflows. The "Branching" section is essential.

### 2. Git It? How to Use Git and GitHub (YouTube · Free)
[![Fireship — Git](images/yt-fireship-git.png)](https://www.youtube.com/watch?v=HkdAHXoRtos)
Fireship's 12-minute visual overview of the git workflow and GitHub PRs. Watch before the Udemy course to get the mental model in place first.

### 3. Git & GitHub Crash Course For Beginners (YouTube · Free)
[![Traversy — Git Crash Course](images/yt-traversy-git.png)](https://www.youtube.com/watch?v=SWYqp7iY_Tc)
Traversy Media's 32-minute hands-on walkthrough. Every git command you'll use in your first 6 months, in order. Great reference to rewatch when a command stops making sense.

---

## Real-Life / Project Examples

1. **Feature branch workflow on a Laravel project** — step-by-step PR workflow with real git commands: [GitHub Flow guide](https://guides.github.com/introduction/flow/). This is the branching strategy your team will follow.

2. **`.gitignore` for Laravel projects** — the community-maintained Laravel `.gitignore` template: [github.com/github/gitignore/blob/main/Laravel.gitignore](https://github.com/github/gitignore/blob/main/Laravel.gitignore). Copy this on every new project.

3. **Resolving merge conflicts** — a hands-on video walkthrough: [Resolving Merge Conflicts in VS Code](https://www.youtube.com/watch?v=HosPml1qkrg). The conflict markers make sense after watching this once.

4. **Rolling back a bad commit** — `git revert` vs `git reset` explained clearly: [Atlassian Git Tutorial — Undoing Changes](https://www.atlassian.com/git/tutorials/undoing-changes)

5. **Interactive branching practice** — [Learn Git Branching](https://learngitbranching.js.org/) — the best visual, interactive git game. Do the first 10 levels before your first team project.

**Skill check:** Create a GitHub repo, make three commits on a feature branch, open a PR, leave a review comment on your own PR, and merge it.

---

---

## ✅ Knowledge Checklist

### ☐ Initialize a git repo and make your first commit

Every Git journey starts here. `git init` creates a `.git/` folder that begins tracking changes. `git add` stages files for the next snapshot. `git commit` saves that snapshot permanently with a message. Until you've done this by hand, the mental model of "staging area → commit history" doesn't click.

**End goal:** You can set up a new project under Git from scratch without looking anything up, understand the difference between your working directory, the staging area, and the commit history, and verify your commit with `git log`.

```bash
mkdir my-project && cd my-project
git init
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"
git log --oneline
# a1b2c3d (HEAD -> main) Initial commit
```

---

### ☐ Create a branch, make commits on it, and merge it back to `main`

Branches let you work on a feature in isolation without touching the shared `main` branch. When the feature is done you merge (or open a PR). This is the daily rhythm of professional development — every piece of work lives on its own branch until it's reviewed and approved.

**End goal:** You can run the full branch → commit → push → PR → merge cycle without hesitation. You understand that `main` always stays deployable because feature work happens on branches.

```mermaid
gitGraph
   commit id: "Add post model"
   branch feature/post-pagination
   checkout feature/post-pagination
   commit id: "Add paginate(15) to controller"
   commit id: "Add PostIndexTest"
   checkout main
   merge feature/post-pagination id: "Merge PR #12 ✓"
   commit id: "Hotfix: fix redirect"
   branch feature/user-avatars
   checkout feature/user-avatars
   commit id: "Add avatar upload"
   checkout main
   merge feature/user-avatars id: "Merge PR #15 ✓"
```

```bash
# Full daily workflow
git checkout main && git pull origin main
git checkout -b feature/add-post-pagination
# ...make changes...
git add app/Http/Controllers/PostController.php
git commit -m "Add cursor-based pagination to posts API"
git push origin feature/add-post-pagination
# Open PR on GitHub → review → merge
git checkout main && git pull origin main
git branch -d feature/add-post-pagination  # clean up
```

---

### ☐ Explain what `git pull --rebase` does vs `git merge`

Both `git pull` and `git pull --rebase` bring remote changes into your local branch — but they do it differently. Plain `git pull` creates a merge commit ("Merge branch 'main' into feature/x") that can pollute history with noise. `--rebase` replays your local commits on top of the remote commits, keeping history linear and readable. Most teams require rebase-style pulls on feature branches.

**End goal:** You can explain what rebase does to commit history, know when each is appropriate, and configure your local Git to use rebase by default (`git config pull.rebase true`).

```bash
# Merge-style pull (adds a merge commit)
git pull origin main
# History: A → B → M (merge commit)

# Rebase-style pull (replays your commits on top)
git pull --rebase origin main
# History: A → B → your_commit (linear, clean)

# Set rebase as the default for all future pulls
git config --global pull.rebase true
```

---

### ☐ Resolve a merge conflict by hand

Conflicts happen when two branches change the same lines of the same file. Git marks the conflict with `<<<<<<<`, `=======`, `>>>>>>>` markers inside the file. You open it, decide what the final code should look like, remove the markers, and commit. VS Code shows conflicts with a visual diff that makes this much easier.

**End goal:** You don't panic when you see conflict markers. You know how to open the file, read both versions, pick the correct final code (or combine them), and complete the merge. You've done this at least once on a real file.

```bash
# After git pull or git merge produces a conflict:
git status
# On branch feature/x
# both modified: app/Http/Controllers/PostController.php

# Open the file — it looks like this:
# <<<<<<< HEAD (your version)
#   return Post::paginate(15);
# =======
#   return Post::paginate(20);
# >>>>>>> origin/main (incoming version)

# Decide on the right answer, edit to:
#   return Post::paginate(20);  // or whatever is correct

# Then stage and commit
git add app/Http/Controllers/PostController.php
git commit -m "Resolve pagination conflict"
```

---

### ☐ Write a proper commit message

Commit messages are communication. "fix stuff" tells your team nothing. "Add rate limiting to POST /api/login to prevent brute force" tells them exactly what changed and why. Professional teams write commits in imperative mood ("Add", "Fix", "Remove"), keep the subject under 72 characters, and write the body to explain *why* — not *what* (the diff already shows what).

**End goal:** Every commit you write has a clear subject line that a teammate can understand at a glance in `git log --oneline`. You never write "WIP", "fix", or "asdf" as a commit message.

```bash
# Bad: tells the team nothing
git commit -m "fix"
git commit -m "updates"
git commit -m "WIP"

# Good: imperative, specific, explains the why
git commit -m "Add cursor-based pagination to posts API"
git commit -m "Fix CORS headers missing on /api/auth routes"
git commit -m "Remove N+1 query in PostController by eager-loading comments"

# With a longer body for complex changes:
git commit -m "Switch queue driver from sync to Redis

Sync driver was causing request timeouts on image upload
because email and thumbnail generation ran in-process.
Redis-backed queue moves this to Horizon workers."
```

---

### ☐ Add a `.gitignore` that excludes `vendor/`, `node_modules/`, `.env`, and OS files

`.gitignore` tells Git which files and folders to never track. On a Laravel project, `vendor/` (Composer packages) and `node_modules/` (npm packages) are never committed — they're installed from `composer.lock` and `package-lock.json` respectively. `.env` contains secrets. Committing any of these is a source of bugs, security breaches, and repository bloat.

**End goal:** You set up a correct `.gitignore` on every new project before the first commit. You know why each category of file is excluded and what harm committing it would cause.

```gitignore
# Laravel — generated / installed files
/vendor/
.env
.env.backup
.phpunit.result.cache
/storage/app/public
/bootstrap/cache

# Node / Vite — installed and built files
/node_modules/
/public/build/

# OS junk
.DS_Store
Thumbs.db

# IDE files (personal preference — some teams commit these)
.idea/
.vscode/
*.swp
```

---

### ☐ Open a Pull Request on GitHub, leave a review comment, and merge it

The PR is where code review happens. You push a branch, open a PR comparing it against `main`, write a description of what changed and why, and request a review. Reviewers leave line-level comments. You address feedback, push more commits, and eventually someone approves and merges. This workflow is non-negotiable at every professional team.

**End goal:** You're comfortable with the full GitHub PR flow — opening it with a clear description, responding to review comments, pushing fixup commits, and understanding what the "Squash and merge" vs "Merge commit" options do.

```bash
# Push your branch and open a PR from GitHub UI
git push origin feature/add-post-pagination

# GitHub will show a banner: "Compare & pull request"
# Write a description:
#   ## What this does
#   Adds cursor-based pagination to GET /api/posts.
#   Returns 15 posts per page with next/prev links.
#
#   ## Testing
#   - [ ] PostIndexTest passes
#   - [ ] Tested with Hoppscotch on staging

# After review + approval, merge via GitHub UI
# Then clean up locally:
git checkout main
git pull origin main
git branch -d feature/add-post-pagination
```

---

### ☐ Use `git log --oneline` and `git diff HEAD~1` to inspect history

`git log` shows every commit ever made. `git diff` shows what changed. These two commands are your primary debugging tools when something breaks — you look at recent commits, find the one that introduced the bug, and diff it against the previous commit. Without this skill you're flying blind when production breaks.

**End goal:** When something breaks in production, your first command is `git log --oneline -20` to see recent commits. You can pinpoint the commit that introduced the regression and immediately understand what changed.

```bash
# See recent commit history (one line per commit)
git log --oneline -20
# a1b2c3d (HEAD -> main) Fix N+1 in PostController
# f4e5d6c Add rate limiting to login endpoint
# 9g8h7i6 Switch sessions to Redis driver

# See exactly what changed in the last commit
git diff HEAD~1

# See what changed between two specific commits
git diff f4e5d6c a1b2c3d

# See what changed in a specific file over time
git log --oneline -- app/Http/Controllers/PostController.php

# Search commit messages for a keyword
git log --oneline --grep="migration"
```

---

### ☐ Fix a bad commit — know when to use `git revert` vs `git reset`

`git reset` rewrites history — it removes commits as if they never happened. This is safe on commits you haven't pushed yet, or on private feature branches. `git revert` is safe on shared branches — it creates a new commit that undoes the changes, preserving the full history. Using `git reset --hard` on a shared branch that others have already pulled is the fastest way to cause chaos on a team.

**End goal:** You can diagnose any "undo" situation and instantly know which command is appropriate. You've never force-pushed to `main`.

```mermaid
graph TD
    Bad[💥 Bad commit discovered] --> Pushed{Already pushed?}
    Pushed -->|No| Reset["git reset --soft HEAD~1\nUndo commit, keep changes staged\nFix and re-commit"]
    Pushed -->|Yes| Shared{Shared branch?}
    Shared -->|main / develop| Revert["git revert HEAD\nCreates a new undo commit\nSafe — history preserved"]
    Shared -->|Your private branch| Force["git reset --hard HEAD~1\ngit push --force-with-lease\nSafe because only you use it"]

    style Bad fill:#dc2626,color:#fff
    style Reset fill:#f59e0b,color:#000
    style Revert fill:#16a34a,color:#fff
    style Force fill:#f59e0b,color:#000
```

---

### ☐ Explain what `git stash` does and when you'd use it

`git stash` temporarily saves your uncommitted changes and reverts the working directory to a clean state — useful when you need to switch branches without committing half-done work, or when you realize you've been working on the wrong branch. `git stash pop` restores the saved changes.

**End goal:** You reach for `git stash` instinctively when someone asks you to review their branch urgently while you're mid-feature. You don't commit WIP code just to switch branches.

```bash
# You're mid-feature (changes not ready to commit) and need to hotfix main
git stash                         # Save current state
git checkout main
git checkout -b hotfix/login-bug  # Fix the bug
git add . && git commit -m "Fix login redirect loop"
git push origin hotfix/login-bug  # Open PR

# Back to your feature
git checkout feature/my-feature
git stash pop                     # Restore your changes

# See everything in the stash
git stash list
# stash@{0}: WIP on feature/my-feature: a1b2c3d Add post model

# Apply a specific stash without removing it
git stash apply stash@{0}
```

> 📖 Reference: [Learn Git Branching](https://learngitbranching.js.org/) — interactive visual exercises for every concept above.

*Related: [[19-ci-cd]] | [[18-aws-deployment]] | [[23-ai-assisted-development]]*
