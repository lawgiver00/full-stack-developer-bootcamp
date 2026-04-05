# 10 — Laravel Framework

> **Phase:** 3 — Backend Development | **Before this:** [[09-php-fundamentals]] | **After this:** [[11-databases-mysql]]

---

## What It Is

Laravel is the most popular PHP framework for building web applications. It provides a complete, opinionated structure for building everything from APIs to full-stack apps. It is the center of our entire backend stack.

**Core Laravel concepts:**

- **Routing** — `routes/web.php` and `routes/api.php` define URL patterns and what code handles them
- **Controllers** — PHP classes that handle HTTP requests and return responses
- **Blade Templates** — Laravel's templating engine for server-rendered HTML
- **Eloquent ORM** — the database layer; models map to database tables
- **Migrations** — version-controlled database schema changes
- **Seeders & Factories** — generating test data
- **Middleware** — code that runs before/after a request (auth, rate limiting, logging)
- **Service Container** — Laravel's dependency injection system; the core of the framework
- **Service Providers** — bootstrap the application and register bindings
- **Artisan CLI** — `php artisan` commands for everything from migrations to code generation
- **Queues & Jobs** — async background processing (email, notifications, heavy computation)
- **Events & Listeners** — decoupled communication between parts of the app
- **Policies & Gates** — authorization logic (who can do what)
- **Validation** — `FormRequest` classes for validating and authorizing incoming data
- **Mail** — built-in email with Mailables and Markdown templates
- **Notifications** — multi-channel notifications (email, SMS, Slack, database)
- **Storage** — filesystem abstraction for local and S3

---

## Why We Learn It

Laravel is not just a library — it's an entire ecosystem. Sanctum for API auth, Horizon for queue monitoring, Telescope for debugging, Reverb for WebSockets, Prism for AI integration, Octane for high-performance serving. As the article in our Discord noted: "The Service Container, Eloquent, Redis, Horizon, Reverb, Prism — these are not consolation prizes. They're a coherent, production-tested AI application stack."

Everything in this learning path converges here. MySQL is accessed through Eloquent. Vue calls the API routes defined in `routes/api.php`. AWS S3 is used through Laravel's Storage facade. Tests run via PHPUnit or Pest against the full application. This is your primary professional tool.

---

## Resources

### 1. Laravel From Scratch (2026 Edition) (Laracasts · Subscription) ← Do This First
[![Laracasts — Laravel From Scratch 2026](images/lc-laravel-from-scratch.png)](https://laracasts.com/series/laravel-from-scratch-2026)
43 episodes, 9h 40m. Jeffrey Way's definitive Laravel 12+ series covers routing, Eloquent, auth, queues, testing, and full deployment. This is the most important resource in this entire wiki. Complete it before anything else on the backend.

### 2. Build a Forum With Laravel (Laracasts · Subscription)
[![Laracasts — Build a Forum](images/lc-forum-laravel.png)](https://laracasts.com/series/build-a-forum-with-laravel)
The follow-up to Laravel From Scratch. Builds a feature-rich forum application with policies, observers, events, spam detection, reputation, and Vue-powered UI. The code in this series is what senior-level Laravel looks like.

### 3. Laravel & Vue JS — Fullstack Web Development (Udemy · Subscription)
[![Udemy — Laravel & Vue](images/ud-laravel-vue.png)](https://www.udemy.com/course/laravel-vue-fullstack/)
Connects the full stack: Laravel REST API on the backend, Vue SPA on the frontend. Use this after completing the Laracasts series to see how both sides integrate in a production-like project.

---

## Real-Life / Project Examples

1. **Laravel From Scratch complete app** — [laracasts.com/series/laravel-from-scratch-2026](https://laracasts.com/series/laravel-from-scratch-2026). By episode 43 you have a fully deployed application with auth, CRUD, file uploads, queues, and tests.

2. **Forum application architecture** — [Build a Forum](https://laracasts.com/series/build-a-forum-with-laravel) — the GitHub source for the completed forum: [github.com/laracasts/council](https://github.com/laracasts/council). Read the Service Providers, Policies, and Events directories.

3. **REST API + JsonResource pattern** — [Laravel Docs — API Resources](https://laravel.com/docs/eloquent-resources) with working examples. This is the exact pattern your Vue SPA will consume.

4. **Queue-based email on registration** — [Laravel Docs — Queues](https://laravel.com/docs/queues#dispatching-jobs). The `ShouldQueue` interface turns any Mailable or Job into a background task. Three lines of code.

5. **File uploads to AWS S3** — [Laravel Docs — File Storage — S3](https://laravel.com/docs/filesystem#amazon-s3-compatible-filesystems). The `Storage::disk('s3')->put()` call is identical to local storage — the disk abstraction handles the AWS SDK underneath.

**Skill check:** Build a Laravel blog API: CRUD for posts, Sanctum auth, `FormRequest` validation, `JsonResource` responses, and Pest feature tests for create, read, and auth protection.

---

---

## ✅ Knowledge Checklist

### ☐ Explain the Laravel request lifecycle: from HTTP hit to response

When a browser hits your Laravel app, the request travels through multiple layers. The web server (nginx/Apache) routes it to your entry point (`public/index.php`), which boots the application and registers service providers. The router matches the URL to a route. Middleware runs before and after the controller. Finally, the controller returns a response. Understanding this flow is essential for debugging and knowing where to hook in custom logic.

**End goal:** You can trace a request from URL to response, explain where middleware runs, understand the role of service providers and the container, and identify where to place custom code for different needs.

```
Client Request
  ↓
public/index.php (Bootstrap)
  ↓
Service Providers Boot
  ↓
Route Matching
  ↓
Before Middleware
  ↓
Controller/Handler
  ↓
After Middleware
  ↓
Response to Client
```

---

### ☐ Define a route group with middleware and name prefix

Route groups let you organize routes with shared attributes: middleware, prefix, namespace, or name prefix. They reduce repetition and make your `routes/` files readable. Grouping related routes (e.g., all authenticated API routes) lets you apply auth middleware once instead of per-route.

**End goal:** You can create route groups with middleware and prefixes, understand the difference between URL prefix and name prefix, use nested groups, and apply middleware conditionally to route subsets.

```php
// routes/api.php
Route::middleware('auth:sanctum')->prefix('v1')->name('api.')->group(function () {

    Route::apiResource('posts', PostController::class);
    // Routes automatically named: api.posts.index, api.posts.show, etc.

    // Nested resource: /v1/posts/{post}/comments
    Route::apiResource('posts.comments', CommentController::class)->shallow();
});
```

---

### ☐ Create a resourceful controller and explain what each method does

A resourceful controller implements the seven RESTful actions: `index` (list), `show` (detail), `create` (form for new), `store` (save new), `edit` (form for editing), `update` (save changes), `destroy` (delete). Artisan scaffolds them: `php artisan make:controller PostController --resource`. Each method handles one part of CRUD.

**End goal:** You understand what each resourceful method does, can create a resourceful controller and matching routes with `Route::resource()`, and know which methods return views vs JSON.

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;

class PostController extends Controller
{
    public function index() { }           // GET /posts — list all
    public function create() { }          // GET /posts/create — show form
    public function store(Request $r) { } // POST /posts — save new
    public function show(Post $post) { }  // GET /posts/{id} — show one
    public function edit(Post $post) { }  // GET /posts/{id}/edit — show form
    public function update(Request $r, Post $post) { } // PUT/PATCH /posts/{id} — update
    public function destroy(Post $post) { } // DELETE /posts/{id} — delete
}

// routes/web.php
Route::resource('posts', PostController::class);
```

---

### ☐ Write a migration that adds a foreign key constraint with cascade delete

Migrations are version-controlled database schema changes. A foreign key constraint links one table to another. The `cascadeOnDelete()` modifier means: if you delete the parent row, child rows are deleted automatically. This prevents orphaned records and maintains referential integrity.

**End goal:** You can write migrations that create tables with foreign keys, understand cascading deletes, use `constrained()` shorthand, and know how to add indexes alongside relationships.

```php
<?php

// database/migrations/2026_01_01_create_posts_table.php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('title');
    $table->longText('body');
    $table->timestamps();

    $table->index('user_id');
});
```

---

### ☐ Define `hasMany`, `belongsTo`, and `belongsToMany` relationships

Eloquent relationships map the database structure to code. `hasMany` means "this model has many of those" (one user has many posts). `belongsTo` is the inverse ("this post belongs to one user"). `belongsToMany` is many-to-many through a pivot table (posts have many tags, tags have many posts). Relationships handle the SQL JOINs behind the scenes.

**End goal:** You can define all three relationship types in models, understand their inverse relationships, use eager loading to prevent N+1 queries, and access related data fluently.

```php
<?php

// Post model
class Post extends Model
{
    public function user(): BelongsTo {
        return $this->belongsTo(User::class);
    }

    public function comments(): HasMany {
        return $this->hasMany(Comment::class);
    }

    public function tags(): BelongsToMany {
        return $this->belongsToMany(Tag::class);
    }
}

// Usage
$posts = Post::with(['user', 'comments', 'tags'])->get();
foreach ($posts as $post) {
    echo $post->user->name;        // No query — eager loaded
    echo $post->comments->count(); // No query — eager loaded
}
```

---

### ☐ Write a `FormRequest` with `authorize()` and `rules()`

`FormRequest` classes centralize validation and authorization logic. `authorize()` checks if the user can perform this action (before validation runs). `rules()` returns an array of validation rules. When the request is invalid, Laravel automatically returns JSON or redirects to the form with errors. This keeps controllers clean.

**End goal:** You can create FormRequest classes with custom authorization, write complex validation rules, handle enum casting in rules, and understand how failed validation flows back to the user.

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rule;

class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user() !== null;
    }

    public function rules(): array
    {
        return [
            'title'  => ['required', 'string', 'min:5', 'max:255'],
            'body'   => ['required', 'string', 'min:20'],
            'status' => ['required', Rule::enum(\App\Enums\PostStatus::class)],
        ];
    }
}
```

---

### ☐ Transform a model to JSON with `JsonResource`

`JsonResource` classes shape your API responses. Instead of returning the raw model (which exposes all columns), define a `toArray()` method that returns only the fields you want. Use `$this->when()` to conditionally include fields. This controls what information leaves your API.

**End goal:** You can create JsonResource classes that shape responses precisely, use conditional fields, format timestamps and enums, and understand how resources replace the raw model in API responses.

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class PostResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id'           => $this->id,
            'title'        => $this->title,
            'status'       => $this->status->value,
            'published_at' => $this->published_at?->toISOString(),
            'author'       => [
                'id'   => $this->user->id,
                'name' => $this->user->name,
            ],
            // Include body only on detail, not in list
            'body' => $this->when($request->routeIs('posts.show'), $this->body),
        ];
    }
}
```

---

### ☐ Dispatch a queued job and write its `handle()` method

Jobs are classes that perform background work. Implement `ShouldQueue` to make them async. `dispatch()` sends them to a queue (Redis, database, sync for testing). The job's `handle()` method runs asynchronously, letting your request return immediately. This is how you send emails, process uploads, or run heavy computations without slowing down users.

**End goal:** You can create jobs, dispatch them from controllers/models, understand the difference between sync and async queues, write handle() methods that do real work, and monitor queue processing.

```php
<?php

namespace App\Jobs;

use App\Models\Post;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class NotifyFollowersOfNewPost implements ShouldQueue
{
    use Queueable;

    public function __construct(public Post $post) {}

    public function handle(): void
    {
        $followers = $this->post->user->followers;
        foreach ($followers as $follower) {
            $follower->notify(new NewPostNotification($this->post));
        }
    }
}

// In controller
public function store(StorePostRequest $request): JsonResponse
{
    $post = Post::create($request->validated());
    NotifyFollowersOfNewPost::dispatch($post); // Runs in background
    return new PostResource($post);
}
```

---

### ☐ Write a Blade component with a slot and props

Blade components are reusable view fragments with props and slots. Props are data passed in; slots are HTML passed inside the opening/closing tags. This lets you build custom UI elements (buttons, cards, modals) once and reuse them throughout your templates.

**End goal:** You can create Blade components with props and slots, understand the difference between anonymous and class-based components, and compose complex UIs from simple components.

```php
<!-- resources/views/components/card.blade.php -->
<div class="card border-gray-200">
    @if ($title)
        <h2>{{ $title }}</h2>
    @endif
    <div class="card-body">
        {{ $slot }}
    </div>
</div>

<!-- Usage in a view -->
<x-card title="Recent Posts">
    <ul>
        @foreach ($posts as $post)
            <li>{{ $post->title }}</li>
        @endforeach
    </ul>
</x-card>
```

---

### ☐ Fire an event and write a listener for it

Events decouple different parts of your application. One class fires an event ("UserCreated"); listeners respond independently ("SendWelcomeEmail", "IncrementUserCount"). This prevents the controller from knowing about every side effect. Adding a new listener doesn't touch existing code.

**End goal:** You can create event and listener classes, register them in an EventServiceProvider, dispatch events from controllers, and understand how events enable loose coupling.

```php
<?php

// App/Events/UserCreated.php
class UserCreated
{
    public function __construct(public User $user) {}
}

// App/Listeners/SendWelcomeEmail.php
class SendWelcomeEmail
{
    public function handle(UserCreated $event): void
    {
        Mail::to($event->user)->send(new WelcomeEmail($event->user));
    }
}

// In controller
public function store(StoreUserRequest $request): JsonResponse
{
    $user = User::create($request->validated());
    event(new UserCreated($user)); // Listeners respond
    return new UserResource($user);
}
```

---

> 📖 Reference: [Laravel Docs](https://laravel.com/docs)

*Related: [[09-php-fundamentals]] | [[11-databases-mysql]] | [[12-restful-apis]] | [[13-authentication-and-security]] | [[21-advanced-laravel]] | [[22-vue-spas-and-inertia]]*
