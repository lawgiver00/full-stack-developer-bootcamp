# 21 — Advanced Laravel

> **Phase:** 7 — Advanced Topics | **Before this:** [[20-monitoring]] | **After this:** [[22-vue-spas-and-inertia]]

---

## What It Is

Once you have the Laravel fundamentals solid, there's a second tier of the ecosystem that separates a developer who can build features from one who can build systems. These are the packages and capabilities that make Laravel production-grade at scale.

**Laravel Horizon**
A beautiful dashboard and configuration system for Redis-backed queues. You define "worker pools" in `config/horizon.php` — how many workers run which queues, with what priority. The dashboard shows queue throughput, failed jobs, job runtime, and more in real time. Run with `php artisan horizon`.

**Laravel Reverb**
Laravel's first-party WebSocket server (released 2024). Replaces the need for Pusher for real-time features. Powers broadcasting — your server emits events, all connected clients receive them instantly. Used for live notifications, real-time collaboration, and chat.

**Laravel Prism**
Laravel's AI package. Provides a unified interface to multiple LLM providers (OpenAI, Anthropic, Mistral). Structure prompts, handle tool calls, and integrate AI features into your Laravel application using the same patterns you already know.

**Laravel Octane**
Runs Laravel on Swoole or FrankenPHP instead of PHP-FPM, keeping the application booted in memory between requests. Result: 10-40x faster responses. Requires careful handling of state (singletons that persist between requests need special attention).

**Eloquent Advanced Patterns**
- **Scopes** — reusable query constraints: `Post::published()->recent()->paginate()`
- **Observers** — hook into model lifecycle events without polluting the model
- **Custom casts** — transform attribute values on get/set
- **Polymorphic relationships** — a comment that can belong to a post, a video, or a photo
- **Many-to-many with pivot data** — a user belongs to many projects, with a `role` on the pivot table

**Service Pattern**
Moving business logic out of controllers into dedicated Service classes. A `PaymentService` that handles Stripe interactions. A `PostPublishingService` that fires events, sends notifications, and updates caches. Controllers become thin HTTP handlers.

**Event-Driven Architecture**
`event(new OrderPlaced($order))` fires an event. Multiple listeners respond — one sends a confirmation email, one updates inventory, one notifies the admin. Changes to one listener don't affect others. This is how large Laravel apps stay maintainable.

---

## Why We Learn It

These are the tools that appear in every mature Laravel codebase. Horizon is how every serious app manages background jobs. Reverb is how you add real-time without paying Pusher. The Service pattern is how you keep controllers readable. Advanced Eloquent patterns are what you'll see in code review on a senior engineer's PR.

Prism is specifically relevant now because AI features are increasingly expected in applications — and Laravel's first-party support via Prism means you can integrate them without leaving the ecosystem you know.

---

## Resources

### 1. Laravel Queues in Action — Horizon & Advanced Patterns (Laracasts · Subscription)
[![Laracasts — Advanced Queues](images/lc-queues-advanced.png)](https://laracasts.com/series/laravel-queues-in-action)
The definitive resource for Laravel Horizon, Redis queues, job batching, chaining, retry logic, and the complete Horizon dashboard. Everything you need to run background jobs professionally.

### 2. Build a Forum With Laravel — Events, Observers, Service Pattern (Laracasts · Subscription)
[![Laracasts — Forum Advanced](images/lc-forum-advanced.png)](https://laracasts.com/series/build-a-forum-with-laravel)
Jeffrey Way demonstrates Events, Listeners, Observers, and the Service pattern in a real project. The [github.com/laracasts/council](https://github.com/laracasts/council) repo is reference-quality Laravel architecture.

### 3. Laravel Reverb — Real-Time WebSockets (YouTube · Free)
[![YouTube — Laravel Reverb](images/yt-laravel-reverb.png)](https://www.youtube.com/watch?v=7ZPVkHzFPK0)
Laravel Daily's 40-minute walkthrough of setting up Reverb, broadcasting events from the server, and receiving them in a Vue component via Laravel Echo. The real-time piece of the advanced Laravel stack.

---

## Real-Life / Project Examples

1. **Horizon managing a notification pipeline** — when a user receives a mention in the forum, three jobs are dispatched: `SendEmailNotification`, `CreateDatabaseNotification`, and `UpdateUserBadge`. Horizon routes them to appropriate worker pools. The dashboard shows all three processing in parallel.

2. **Reverb for live notifications** — a user's forum reply gets marked as the solution. The server broadcasts a `ThreadSolved` event to the Reverb channel. All users viewing that thread see the "Solved" badge appear without refreshing. Vue listens via Laravel Echo.

3. **Prism for AI-powered content** — a blog platform uses Prism to call the Anthropic API, generating SEO meta descriptions for new posts. The controller calls `Prism::text()->using('anthropic', 'claude-haiku-4-5-20251001')->withPrompt(...)->generate()`. The result is stored on the post model.

4. **Event-driven order processing** — `event(new OrderPlaced($order))` triggers three listeners simultaneously: `SendOrderConfirmation`, `DeductInventory`, `NotifyWarehouse`. Adding a fourth listener (e.g., a loyalty points award) requires zero changes to the controller or other listeners.

5. **Custom Eloquent cast for encrypted fields** — sensitive user data (SSN, medical info) is stored encrypted in the database. A custom `EncryptedCast` automatically encrypts on save and decrypts on read. Controllers use `$user->ssn` as if it were plain text — the encryption is invisible.

**Skill check:** Refactor the blog API from [[10-laravel-framework]] to use: a `PostService` class for creation logic, an `OrderCreated` event with two listeners, and a background job that generates an AI summary using Prism.

---

---

## ✅ Knowledge Checklist

### ☐ Configure Horizon with worker pools for different queue priorities

Horizon is Laravel's Redis queue dashboard and management system. You define "worker pools" in `config/horizon.php` — each pool specifies how many workers run, which queues they listen to, and how to prioritize them. Horizon monitors throughput, failures, and job runtimes in real time without you writing any dashboard code yourself.

**End goal:** You can configure Horizon for a multi-queue system where critical jobs (notifications, payments) run on dedicated fast workers while less urgent jobs (reports, cleanup) run on slower pools.

```php
// config/horizon.php
'environments' => [
    'production' => [
        'supervisor-1' => [
            'connection' => 'redis',
            'queue' => ['critical', 'default'],  // Watch multiple queues
            'balance' => 'simple',
            'processes' => 10,
            'tries' => 2,
        ],
        'supervisor-2' => [
            'connection' => 'redis',
            'queue' => ['background'],  // Lower-priority jobs
            'balance' => 'simple',
            'processes' => 3,
            'tries' => 1,
        ],
    ],
],
```

> 📖 Reference: [Laravel Docs — Horizon](https://laravel.com/docs/horizon)

---

### ☐ Write a job with `$tries`, `$timeout`, and a `failed()` method

When you dispatch a queued job, you need to tell Laravel how resilient it should be. The `$tries` property controls how many times the job retries if it fails. The `$timeout` property defines the maximum seconds a job can run before being killed (preventing infinite loops). The `failed()` method is called when all retries are exhausted — use it for logging, alerting, or cleanup.

**End goal:** You can write a job for critical work (like payment processing) that retries intelligently, times out gracefully, and logs failures for manual review.

```php
class ProcessPayment implements ShouldQueue
{
    public $tries = 3;
    public $timeout = 120;  // 2 minutes max

    public function __construct(public readonly Order $order) {}

    public function handle(PaymentGateway $gateway): void
    {
        $gateway->charge($this->order);
    }

    public function failed(Throwable $exception): void
    {
        Log::error('Payment failed after retries', [
            'order_id' => $this->order->id,
            'reason' => $exception->getMessage(),
        ]);

        $this->order->markAsFailed();
    }
}
```

---

### ☐ Set up Reverb and broadcast an event from a controller

Reverb is Laravel's first-party WebSocket server (released 2024). Instead of paying Pusher for real-time features, you run Reverb locally and broadcast events directly from your application. When you call `broadcast(new EventName())` in a controller, all connected WebSocket clients receive that event instantly — no polling, no delay.

**End goal:** You can configure Reverb, create a broadcastable event, and broadcast it from a controller action so connected clients see updates in real time.

```php
// Laravel controller
public function update(Post $post, UpdatePostRequest $request): PostResource
{
    $post->update($request->validated());

    // Broadcast to all users viewing this post
    broadcast(new PostUpdated($post))->toOthers();

    return new PostResource($post->fresh());
}

// app/Events/PostUpdated.php
class PostUpdated implements ShouldBroadcast
{
    public function __construct(public readonly Post $post) {}

    public function broadcastOn(): Channel
    {
        return new Channel("posts.{$this->post->id}");
    }

    public function broadcastWith(): array
    {
        return ['post' => new PostResource($this->post)];
    }
}
```

---

### ☐ Listen to a Reverb channel in a Vue component with Laravel Echo

Laravel Echo is the JavaScript client that listens to Reverb broadcast channels. In your Vue component, you subscribe to a channel with `window.Echo.channel()`, then call `.listen()` to react to specific events. When the event fires from the server, the Vue component updates reactively without a page refresh.

**End goal:** You can set up Laravel Echo in a Vue component to listen for server broadcasts and update local component state in response.

```javascript
// Vue component — listening with Laravel Echo
import Echo from 'laravel-echo'
import Pusher from 'pusher-js'

onMounted(() => {
  window.Echo.channel(`posts.${props.post.id}`)
    .listen('PostUpdated', (event) => {
      // Reactive update — Vue re-renders automatically
      currentPost.value = event.post
    })
})

onUnmounted(() => {
  window.Echo.leave(`posts.${props.post.id}`)
})
```

---

### ☐ Call an LLM via Prism and use the response in a controller

Laravel Prism is the first-party AI integration package. It provides a unified interface to multiple LLM providers (OpenAI, Anthropic, Mistral). In a controller, you build a prompt with `Prism::text()`, specify which model to use, and call `generate()` to get back a structured result. The response is just a string or object — use it however you need.

**End goal:** You can make a controller action that calls an LLM via Prism, processes the response, and returns it to the user — all without leaving the Laravel ecosystem.

```php
use EchoLabs\Prism\Prism;
use EchoLabs\Prism\Enums\Provider;

public function generateSeoMeta(Post $post): string
{
    $result = Prism::text()
        ->using(Provider::Anthropic, 'claude-haiku-4-5-20251001')
        ->withSystemPrompt('You are an SEO expert. Generate concise meta descriptions under 160 characters.')
        ->withPrompt("Generate an SEO meta description for this article: \n\nTitle: {$post->title}\n\nContent: " . Str::limit($post->body, 500))
        ->generate();

    return $result->text;
}
```

---

### ☐ Write an Eloquent Observer and explain when to use it vs an event

An Eloquent Observer is a class that hooks into model lifecycle events (creating, created, updating, updated, deleting, deleted) without putting that logic directly in the model. Observers are better when your logic is tied tightly to a single model. Events are better when multiple unrelated systems need to react — an event is broadcast to all listeners, but an observer is only for that one model.

**End goal:** You can identify a piece of model-related logic and decide whether to implement it as an Observer or an event, and write the appropriate code.

```php
// app/Observers/PostObserver.php
class PostObserver
{
    // Runs after a post is created
    public function created(Post $post): void
    {
        // Increment user's post count, cache invalidation, etc.
        $post->author->increment('posts_count');
        cache()->forget("posts:{$post->author->id}");
    }

    // Runs before a post is deleted
    public function deleting(Post $post): void
    {
        // Clean up related data
        $post->comments()->delete();
    }
}

// app/Providers/AppServiceProvider.php
Post::observe(PostObserver::class);
```

---

### ☐ Extract business logic from a controller into a Service class

A Service class is a plain PHP class that contains business logic — database operations, external API calls, complex calculations. Controllers become thin HTTP handlers: they validate input, call a service, and return a response. This makes logic reusable (you can call the service from a command, a job, an event listener) and testable (you test the service independently of HTTP).

**End goal:** You can identify logic in a controller, extract it into a Service class with a clear, focused public method, and refactor the controller to use it.

```php
// app/Services/PostPublishingService.php
class PostPublishingService
{
    public function __construct(private readonly Logger $log) {}

    public function publish(Post $post): Post
    {
        if ($post->status === PostStatus::Published) {
            throw new LogicException('Post already published');
        }

        $post->update([
            'status' => PostStatus::Published,
            'published_at' => now(),
        ]);

        event(new PostPublished($post));
        $this->log->info("Post {$post->id} published");

        return $post->fresh();
    }
}

// In a controller
public function publish(Post $post, PostPublishingService $service): PostResource
{
    return new PostResource($service->publish($post));
}
```

---

### ☐ Write a custom Eloquent cast

By default, Eloquent casts map database columns to PHP types (string to int, JSON to array). A custom cast lets you transform attribute values automatically on get and set. For example, a `EncryptedCast` decrypts when you read an attribute and encrypts when you save. The controller code uses `$user->ssn` as plain text — the encryption is transparent.

**End goal:** You can write a custom cast for a specific data type (encrypted fields, value objects, enums) and register it on a model.

```php
// app/Casts/EncryptedCast.php
class EncryptedCast implements CastsAttributes
{
    public function get($model, $key, $value, $attributes): string
    {
        return decrypt($value);
    }

    public function set($model, $key, $value, $attributes): string
    {
        return encrypt($value);
    }
}

// app/Models/User.php
protected $casts = [
    'ssn' => EncryptedCast::class,
    'medical_id' => EncryptedCast::class,
];

// Usage — encryption is invisible
$user->ssn = '123-45-6789';  // Automatically encrypted on save
echo $user->ssn;  // Automatically decrypted on read
```

---

### ☐ Use `event()` to fire a domain event with two listeners

Domain events are the core of event-driven architecture. You fire an event with `event(new EventName())`, and multiple listeners respond independently. Each listener does one thing well. Adding a new listener doesn't touch the event or other listeners — this is loose coupling. You register listeners in `EventServiceProvider`.

**End goal:** You can create a domain event, write two separate listeners for it, register them, and fire the event to see both listeners respond.

```php
// app/Events/PostPublished.php
class PostPublished
{
    public function __construct(public readonly Post $post) {}
}

// app/Listeners/NotifyFollowers.php
class NotifyFollowers implements ShouldQueue
{
    public function handle(PostPublished $event): void
    {
        $event->post->author->followers->each(function (User $follower) use ($event) {
            $follower->notify(new NewPostFromFollowing($event->post));
        });
    }
}

// app/Listeners/UpdateSearchIndex.php — completely separate concern
class UpdateSearchIndex
{
    public function handle(PostPublished $event): void
    {
        SearchIndex::upsert($event->post);
    }
}

// app/Providers/EventServiceProvider.php
protected $listen = [
    PostPublished::class => [
        NotifyFollowers::class,
        UpdateSearchIndex::class,
    ],
];

// Fire the event
event(new PostPublished($post));  // Both listeners run
```

---

*Related: [[10-laravel-framework]] | [[17-redis]] | [[22-vue-spas-and-inertia]] | [[23-ai-assisted-development]]*
