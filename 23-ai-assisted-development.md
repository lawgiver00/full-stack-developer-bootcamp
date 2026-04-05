# 23 — AI-Assisted Development

> **Phase:** 7 — Advanced Topics | **Before this:** [[22-vue-spas-and-inertia]] | **After this:** You're a full-stack developer. Keep building.

---

## What It Is

AI coding tools (Claude Code, Cursor, GitHub Copilot) use large language models to write, explain, refactor, and debug code. They are genuinely powerful — and genuinely limited. Understanding how they work and where they fail is what separates a developer who uses them effectively from one who gets burned by them.

**The tools:**
- **Claude Code** — Anthropic's agentic CLI tool; can read your codebase, run commands, write files, and make multi-step changes
- **Cursor** — VS Code fork with Claude and GPT-4 deeply integrated; inline suggestions, chat, and file edits
- **GitHub Copilot** — inline code completion in VS Code and JetBrains IDEs
- **Kevin Kern's Cursor + Claude Code hybrid setup** — [this video from our Discord](https://www.youtube.com/watch?v=RJZ5aTDpqKM) shows using both tools together for maximum leverage

**How context windows work:**
Every AI tool has a context limit — the amount of text it can "see" at once. Claude's context is large (200k tokens) but not infinite. The bigger your codebase and the more files you include, the more likely the AI starts losing track of earlier parts of the conversation. This is why:

> "Build MODULES, not apps." — Dad

Send the AI one file, one class, one problem at a time. Ask it to write a `PostService` with defined inputs and outputs. Don't ask it to "build the whole app."

**What AI is actually good at:**
- Writing boilerplate you already understand (migrations, routes, factories, test stubs)
- Explaining code you're reading for the first time
- Suggesting patterns and refactors for code you understand the intent of
- Writing tests for logic you've already written
- Translating documentation into working code examples
- Debugging when you can explain what you expected vs what happened

**What AI is bad at:**
- Designing systems from scratch without constraints
- Knowing your codebase's conventions without being told
- Catching security vulnerabilities (it'll write `{!! $var !!}` without warning you)
- Replacing the mental model you build by doing things yourself
- Staying consistent across long, complex sessions

**The Reddit thread in our Discord put it best:**
> "Anybody saying they built a whole app using Claude with no experience is lying for profit or online cred."

AI is a multiplier on skills you already have. A 10x developer with Claude becomes a 100x developer. A developer with no foundation with Claude produces code they can't read, debug, or explain in an interview.

---

## Why We Learn It

These tools are real and here. Ignoring them puts you at a disadvantage. Using them without understanding what they're doing puts you in a more dangerous position — you ship code you can't maintain, debug, or defend.

The right mental model: use AI to do things faster that you already know how to do. Learn new things the hard way first (with documentation and building), then use AI to accelerate once the foundation is there.

**The simulation engineer point from Discord is real** — AI agents that can run code, coordinate, and produce structured outputs are going to be a large category of application. Understanding how to build and orchestrate these systems is where this whole learning path leads.

---

## Resources

### 1. Use Claude Code in Cursor — Best of Both Worlds (YouTube · Free) ← Watch This
[![YouTube — Kevin Kern Cursor + Claude](images/yt-cursor-claude.png)](https://www.youtube.com/watch?v=RJZ5aTDpqKM)
The video Dad shared on 3/15/2026. Kevin Kern shows how to run Claude Code inside Cursor to get inline completion AND agentic file-editing in one workflow. This is the setup to copy.

### 2. Claude Code Tutorial (YouTube · Free)
[![YouTube — Claude Code Guide](images/yt-claude-code-guide.png)](https://www.youtube.com/results?search_query=claude+code+tutorial+2025)
Multiple tutorials available. Search for "Claude Code tutorial CLAUDE.md" specifically — the CLAUDE.md pattern (which this wiki uses) is the key to effective agentic coding.

### 3. GitHub Copilot — AI-Assisted Coding (Udemy · Subscription)
[![Udemy — GitHub Copilot](images/ud-github-copilot.png)](https://www.udemy.com/courses/search/?q=github+copilot)
Understanding how AI code completion works — even if you use Claude — helps you understand what these tools can and can't see. Copilot's inline suggestions are the most common entry point for team members.

---

## Real-Life / Project Examples

1. **Generating test factories** — you have a `Post` model with 12 attributes. Instead of writing the factory by hand, you paste the migration into Claude and ask it to generate the factory. You review it (checking that `state('published')` uses the correct enum value), adjust one line, and move on. 3 minutes instead of 15.

2. **Explaining legacy code** — you inherit a Laravel codebase. There's a `QueryOptimizer` class with 200 lines of complex query building. You paste it into Claude and ask "explain what this class does and why." You get a clear explanation in 30 seconds. You still read the code — now you read it with context.

3. **Refactoring a fat controller** — your `PostController@store` has 80 lines. You ask Claude to extract the business logic into a `PostPublishingService` following the Service pattern from [[21-advanced-laravel]]. Claude drafts the service and updated controller. You review each change, understanding exactly what moved where.

4. **Writing PHPDoc blocks** — every public method in your service classes needs documentation. You paste the class and ask Claude to add PHPDoc comments. You review them. This is legitimate AI-assisted work: you understand the code, you're just using AI to do the tedious documentation faster.

5. **The CLAUDE.md pattern** — this entire knowledge base uses a `CLAUDE.md` schema file. When you run Claude Code in a project, the first thing it reads is `CLAUDE.md`. That file tells it your conventions, your stack, and what it should and shouldn't do. Every project you work on professionally should have one.

**Skill check:** Take a feature you've already built by hand (from any earlier skill check) and re-implement it using Claude Code or Cursor. Note: (1) where the AI got it right without prompting, (2) where you had to correct it, (3) what context the AI lacked that you had to provide. This is what it feels like to use AI as a tool rather than a crutch.

---

---

## ✅ Knowledge Checklist

### ☐ Set up Claude Code in your project with a `CLAUDE.md` schema file

Claude Code is an agentic tool that reads your codebase, runs commands, and writes/edits files across multiple steps. When you run Claude Code in a project, it reads `CLAUDE.md` first — a file that describes your stack, conventions, folder structure, and what it should never do. A well-written `CLAUDE.md` means Claude Code applies your patterns consistently throughout the project without you correcting it every time.

**End goal:** You can create a `CLAUDE.md` file that documents your stack and conventions so that Claude Code (or any AI) can contribute consistent code to your project.

```markdown
# CLAUDE.md

## Stack
- PHP 8.3, Laravel 12, MySQL 8
- Vue 3 (Composition API), Vite, Tailwind CSS, Inertia.js
- Redis for cache and queues, Laravel Horizon
- AWS: EC2, RDS, S3, CloudFront, Route53, SES
- Tests: Pest PHP with RefreshDatabase

## Conventions
- Controllers are thin — business logic goes in `app/Services/`
- All API responses use JsonResource; list responses use ResourceCollection
- All models use PHP 8.1 Enums for status fields, not raw strings
- Tests live in `tests/Feature/` — one file per controller
- Factories use states: `Post::factory()->published()->create()`
- Never use `{!! $var !!}` with user input — always use `{{ $var }}`

## Do Not
- Write raw SQL — use Eloquent or the query builder
- Store secrets in .env in production — use AWS Secrets Manager
- Return 200 for a resource creation — use 201 Created
- Commit to main directly — always use a feature branch + PR

## Folder Structure
app/
  Http/
    Controllers/   ← thin HTTP handlers
    Requests/      ← FormRequest validation
    Resources/     ← JsonResource shapes
  Services/        ← business logic
  Policies/        ← authorization
  Events/          ← domain events
  Listeners/       ← event handlers
  Jobs/            ← queued background work
```

> 📖 Reference: [Anthropic — Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)

---

### ☐ Use Claude Code to write a migration, controller, and test — then review every line

Claude Code can generate complete features: database migrations, controller methods, service classes, and tests. The workflow is: prompt Claude Code with a clear task, wait for it to generate files, then review every line. Don't just accept and move on. You're building muscle memory for patterns, understanding trade-offs, and catching mistakes before they get to production.

**End goal:** You can ask Claude Code to generate a complete feature (e.g., "Create a comment system with migration, model, controller, and tests"), review the output for correctness and security, and approve or request changes.

---

### ☐ Use Cursor's inline suggestion to autocomplete a function you already know how to write

Cursor is VS Code with Claude deeply integrated. As you type, Cursor suggests next lines of code. These suggestions are most useful when you already know what you're writing — you're just typing it faster. If a suggestion is wrong, you edit it. If it's right, you press Tab. This is different from asking Claude to generate something from scratch.

**End goal:** You can use Cursor's inline autocomplete to write code faster for patterns you already understand, while staying in control of every line.

---

### ☐ Identify a piece of AI-generated code that has a security issue

AI will confidently write code with security vulnerabilities. Raw SQL strings, unescaped HTML output, storing secrets in .env, missing permission checks. You must develop a security mindset — when reviewing AI output, ask: "Can a user control this input? Is it parameterized? Is output escaped?" This skill is non-negotiable.

**End goal:** You can read a code snippet and identify at least three classes of security issues (SQL injection, XSS, authorization bypass, token leakage).

```php
// ❌ AI might generate this — raw string interpolation in SQL
public function searchPosts(string $query): Collection
{
    return DB::select("SELECT * FROM posts WHERE title LIKE '%{$query}%'");
    // SQL INJECTION VULNERABILITY — user controls $query directly
}

// ✅ What it should be
public function searchPosts(string $query): Collection
{
    return Post::where('title', 'LIKE', "%{$query}%")->get();
    // Eloquent parameterizes the query — safe
}
```

---

### ☐ Prompt an AI to explain an existing piece of code you don't understand

When you inherit a codebase or read someone else's library, use AI to understand it faster. Paste a method or class into Claude and ask "explain what this does" or "what problem is this solving?" You get a clear explanation in 30 seconds. This is a legitimate use — you still read the code, you're just reading it with context instead of blind.

**End goal:** You can paste unfamiliar code into Claude Code or Claude web interface and get a clear explanation of what it does and why.

---

### ☐ Use AI to refactor a fat controller into a Service class — review the output

A common pattern: you have a 100-line controller method with database logic, API calls, and validation mixed together. Ask Claude Code to extract the business logic into a Service class and update the controller to use it. Review the extraction — did it move the right lines? Are the dependencies correct? Is error handling preserved?

**End goal:** You can identify code that violates the Service pattern, ask Claude Code to refactor it, and critically review the changes before merging.

---

### ☐ Write a prompt that specifies the exact code pattern, type hints, and error handling you want

Vague prompts get vague code. Good prompts specify: what pattern to use, what types and return types, what exceptions to throw, what edge cases to handle. The more detail you provide, the more likely Claude Code produces code you can use without modification.

**End goal:** You can write a detailed prompt that would get the exact code you'd write yourself, including error handling, type hints, and architectural decisions.

```
Context: I'm working on a Laravel 12 app following the conventions in CLAUDE.md.

Task: Create a PostService class with a `publish(Post $post): Post` method.

Requirements:
- Accept a Post model
- Throw a LogicException if the post is already published
- Update status to PostStatus::Published and set published_at to now()
- Fire a PostPublished event after updating
- Return the fresh post

Type hints: strict PHP 8.3, readonly constructor promotion for dependencies.
The Logger should be injected as Psr\Log\LoggerInterface.
```

---

### ☐ Explain what "context window" means and why you build modules instead of full apps

Every AI model has a context limit — the amount of text it can "see" at once. Claude's context is large (200k tokens) but not infinite. A full app with 50 files and 100k lines of code exceeds the window. When you include too much, the AI loses track of earlier parts of the conversation and generates inconsistent code. Solution: send the AI one file, one class, one problem at a time. Build modules with clear inputs and outputs, not full apps.

**End goal:** You can explain why "build MODULES, not apps" is the core principle of effective AI-assisted development, and apply it to break down large tasks into AI-sized chunks.

---

*Related: All previous topics — this is the capstone*

---

> **From Discord (4/3/2026):** "2010s: copying code you stole from Stack Overflow. 2020s: copying code you stole from ChatGPT. History doesn't repeat itself but often rhymes."
>
> The developers who win are the ones who understand what they're copying.
