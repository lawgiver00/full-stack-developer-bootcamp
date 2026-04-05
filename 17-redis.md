# 17 — Redis

> **Phase:** 6 — Infrastructure & Deployment | **Before this:** [[16-linux-and-cli]] | **After this:** [[18-aws-deployment]]
> **Roadmap node:** Explicitly listed on roadmap.sh/full-stack as a key topic before the "Complete App" checkpoint

---

## What It Is

Redis is an in-memory data store — it keeps data in RAM instead of on disk, which makes it extremely fast (microsecond response times). It's used as a cache, a message broker, a session store, and a queue backend.

**What Redis stores:**
- Strings — simple key-value pairs; the most common use case is caching
- Lists — ordered sequences (great for queues)
- Hashes — key-value maps (storing objects)
- Sets — unique collections
- Sorted sets — scored rankings
- Expiring keys — data that automatically deletes itself after a TTL

**How Laravel uses Redis:**
- **Cache** — `Cache::remember('posts', 3600, fn() => Post::all())` — stores the result in Redis for 1 hour; subsequent calls return the cached value without hitting the database
- **Queues** — `QUEUE_CONNECTION=redis` in `.env`; dispatched jobs are stored in Redis lists; queue workers pull from those lists
- **Sessions** — `SESSION_DRIVER=redis` — faster than file-based sessions, and works across multiple server instances
- **Rate limiting** — Laravel's rate limiter uses Redis as its backend when configured
- **Broadcasting** — used with Reverb/Pusher for WebSocket pub/sub

---

## Why We Learn It

Redis is the difference between an app that handles 50 users and one that handles 50,000. When your database query takes 200ms and you're running it on every page load for every user, Redis lets you run it once and serve the cached result for all subsequent requests.

It's also the backbone of Laravel Queues. Every background job (sending emails, processing images, generating reports) goes through Redis. When you `php artisan horizon`, you're watching Redis-backed queues. Redis is not optional at any meaningful scale.

---

## Resources

### 1. Laravel Queues in Action (Laracasts · Subscription)
[![Laracasts — Queues in Action](images/lc-queues.png)](https://laracasts.com/series/laravel-queues-in-action)
Jeffrey Way's dedicated queues series covers Redis as the queue driver, Horizon setup and dashboard, job batching, chaining, retry logic, and monitoring failed jobs. The most practical Redis resource for Laravel developers.

### 2. Redis Crash Course (YouTube · Free)
[![Traversy — Redis Crash Course](images/yt-redis-crash.png)](https://www.youtube.com/watch?v=jgpVdJB2sKQ)
Brad Traversy's 40-minute Redis crash course. Covers data types, CLI commands, caching patterns, pub/sub, and use cases. Essential before configuring Laravel's Redis cache and queue drivers.

### 3. Redis in 100 Seconds (YouTube · Free)
[![Fireship — Redis 100s](images/yt-fireship-redis.png)](https://www.youtube.com/watch?v=G1rOthIU-uo)
Fireship's 2-minute overview of Redis: why it's fast, what problems it solves, and where it fits in the stack. Watch this before Traversy's longer course.

---

## Real-Life / Project Examples

1. **Caching an expensive dashboard query** — your admin dashboard aggregates sales data across three joined tables. The query takes 800ms. Wrap it in `Cache::remember('dashboard_stats', now()->addMinutes(15), function() { ... })`. Now it runs once per 15 minutes; all other requests get the cached result in under 1ms.

2. **Queue-backed email delivery** — user registers, you dispatch `SendWelcomeEmail::dispatch($user)`. The job is serialized and pushed into a Redis list. The queue worker (running as a systemd service) pulls it off the list and processes it. User gets their email without the registration request waiting for SMTP.

3. **Redis-backed sessions on multiple EC2 instances** — if you run two EC2 instances behind a load balancer and use file-based sessions, a user might log in on Server A but get routed to Server B, which has no session file — they're suddenly logged out. Redis sessions are shared across all instances, solving this completely.

4. **Horizon for queue monitoring** — `php artisan horizon` starts a beautiful real-time dashboard showing queue throughput, failed jobs, and worker status. It uses Redis Pub/Sub internally. When a job fails, it appears in the Horizon dashboard immediately.

5. **Rate limiting an API endpoint** — `RateLimiter::for('api', fn($request) => Limit::perMinute(60)->by($request->user()->id))` uses Redis to track request counts per user ID. When they exceed 60/minute, they get `429 Too Many Requests`.

**Skill check:** Install Redis locally and connect to it with `redis-cli`. Set a key, read it, set an expiry, and watch it disappear. Then configure your local Laravel app to use Redis for caching, and verify a query is cached by checking the Redis key with `redis-cli`.

---

---

## ✅ Knowledge Checklist

### ☐ Install Redis locally and connect with `redis-cli`

Redis runs as a background service on your machine. Most development environments (Laravel Homestead, Docker, etc.) have it pre-installed. `redis-cli` is the command-line client that lets you connect and run Redis commands directly. You can inspect keys, set data, and see what's stored.

**End goal:** You can start Redis, connect with `redis-cli`, and interact with it to understand how data is stored.

```bash
# Start Redis (on most systems; check your OS docs)
brew services start redis              # macOS with Homebrew
sudo systemctl start redis-server       # Ubuntu/Linux

# Connect with the CLI
redis-cli

# In redis-cli:
127.0.0.1:6379> PING                   # Test connection
127.0.0.1:6379> SET mykey "hello"      # Set a string
127.0.0.1:6379> GET mykey              # Get a string
127.0.0.1:6379> DEL mykey              # Delete a key
127.0.0.1:6379> FLUSHDB                # Clear entire database
127.0.0.1:6379> exit                   # Quit redis-cli
```

---

### ☐ Set a key with a TTL and verify it expires

TTL (Time To Live) makes a key expire automatically after N seconds. This is perfect for caching: set the key with a TTL, and Redis deletes it when the TTL expires. You can check the remaining TTL with `TTL` command. This is why Redis is ideal for short-lived data like API rate limits or session tokens.

**End goal:** You can set a key with an expiration time, verify it exists, and watch it disappear when the TTL runs out.

```bash
# Using redis-cli directly
redis-cli SET mykey "value" EX 10      # Set with 10-second expiry
redis-cli TTL mykey                    # Check remaining seconds (should be ~10)
redis-cli GET mykey                    # Still exists
sleep 11 && redis-cli GET mykey        # After 11 seconds: (nil)

# In redis-cli interactive mode
127.0.0.1:6379> SET session:123 '{"user_id":5}' EX 3600
127.0.0.1:6379> TTL session:123        # Should show ~3600
127.0.0.1:6379> GET session:123        # Returns the session data
127.0.0.1:6379> EXPIRE session:123 60  # Change TTL to 60 seconds
```

---

### ☐ Configure Laravel's cache driver to use Redis

By default, Laravel uses file-based caching. Change `CACHE_DRIVER=redis` in your `.env` and configure Redis connection details. Now `Cache::put()`, `Cache::get()`, and `Cache::remember()` store data in Redis instead of files, making them extremely fast and shareable across multiple server instances.

**End goal:** You can switch your Laravel cache driver from files to Redis and verify that cache operations use Redis backend.

```bash
# .env file
CACHE_DRIVER=redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=null
REDIS_DB=1

# config/cache.php (usually already configured)
'default' => env('CACHE_DRIVER', 'redis'),
'stores' => [
    'redis' => [
        'driver' => 'redis',
        'connection' => 'cache',
    ],
]
```

---

### ☐ Use `Cache::remember()` to cache a database query result

`Cache::remember()` is the Swiss Army knife of caching. It takes a key, TTL, and a closure. If the key exists in cache, it returns the cached value immediately. If not, it runs the closure, caches the result, and returns it. No more manual `get` or `put` logic.

**End goal:** You can wrap an expensive database query with `Cache::remember()` and have it cached for a specified duration without manual cache invalidation logic.

```php
use Illuminate\Support\Facades\Cache;

public function dashboard(): array
{
    // Runs the closure once; subsequent calls return cached value for 15 minutes
    $stats = Cache::remember('dashboard:stats', now()->addMinutes(15), function () {
        return [
            'total_posts'    => Post::published()->count(),
            'total_users'    => User::active()->count(),
            'posts_today'    => Post::whereDate('created_at', today())->count(),
            'revenue_month'  => Order::thisMonth()->sum('total'),
        ];
    });

    return $stats;
}

// Invalidate manually when needed
public function publishPost(Post $post)
{
    $post->publish();
    Cache::forget('dashboard:stats');  // Clear the cache
}
```

---

### ☐ Configure Laravel's queue driver to use Redis

Set `QUEUE_CONNECTION=redis` in your `.env` and Laravel will push dispatched jobs into Redis lists instead of storing them in the database. Queue workers pull from these Redis lists and process jobs. This is much faster and cleaner than database-backed queues.

**End goal:** You can configure your Laravel app to use Redis as the job queue backend and understand that jobs are stored as serialized messages in Redis lists.

```bash
# .env
QUEUE_CONNECTION=redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=null
REDIS_DB=0

# Verify configuration in config/queue.php
'default' => env('QUEUE_CONNECTION', 'redis'),
'connections' => [
    'redis' => [
        'driver' => 'redis',
        'connection' => 'default',
        'queue' => env('REDIS_QUEUE', 'default'),
        'retry_after' => 90,
    ],
]
```

---

### ☐ Dispatch a job and verify it appears in the Redis queue

When you dispatch a job with `SendEmail::dispatch($user)`, it's serialized and pushed into a Redis list. You can watch it being added and removed by monitoring Redis with `redis-cli`. This confirms the job is queued before a worker picks it up.

**End goal:** You can dispatch a job, use `redis-cli` to verify it appears in the Redis queue list, then start a worker to process it.

```php
// In your Laravel application
use App\Jobs\SendWelcomeEmail;

SendWelcomeEmail::dispatch($user);  // Pushed to Redis

// Check in redis-cli
redis-cli LLEN queues:default        // Queue length
redis-cli LRANGE queues:default 0 -1 // See the queued jobs (serialized)
```

---

### ☐ Start Horizon and find a failed job in the dashboard

Laravel Horizon is a beautiful dashboard for monitoring Redis queues. Run `php artisan horizon`, visit `http://localhost:8000/horizon`, and see real-time queue throughput, worker status, and failed jobs. When a job fails after all retries, it appears in the "Failed" tab with the full exception message.

**End goal:** You can start Horizon, see jobs being processed in real time, and troubleshoot failed jobs via the web dashboard.

```bash
# Start Horizon (listens on port 8000)
php artisan horizon

# Visit in browser
# http://localhost:8000/horizon

# Monitor from CLI
php artisan horizon:list              # Show Horizon stats
php artisan horizon:pause             # Pause queue processing
php artisan horizon:continue           # Resume queue processing
```

---

### ☐ Configure sessions to use Redis (`SESSION_DRIVER=redis`)

By default, Laravel stores sessions in files or the database. Set `SESSION_DRIVER=redis` and sessions are stored in Redis with automatic expiration. This is crucial for multi-server deployments: users can log in on Server A and be routed to Server B, and their session is still accessible because it's in shared Redis.

**End goal:** You understand that Redis-backed sessions make your app scalable across multiple server instances because sessions are no longer tied to a single server's filesystem.

```bash
# .env
SESSION_DRIVER=redis
SESSION_LIFETIME=120  # Minutes

# config/session.php usually pre-configured
'driver' => env('SESSION_DRIVER', 'file'),
'lifetime' => env('SESSION_LIFETIME', 120),
```

---

### ☐ Explain when to use a Redis List vs a Redis Hash

A **List** is an ordered sequence of values — perfect for queues (LPUSH/RPOP). A **Hash** is a key-value map within a single key — perfect for storing object attributes without creating separate keys. Use Lists for queues and job processing. Use Hashes when you need to store related fields together (user profile, product details).

**End goal:** You can choose the right Redis data structure for a given problem: Lists for queues and sequences, Hashes for objects.

```bash
# Redis List — job queue
redis-cli LPUSH jobs:default '{"job":"SendEmail","user_id":5}'
redis-cli RPOP jobs:default

# Redis Hash — user session or object data
redis-cli HSET user:123 id 123 email "john@example.com" name "John"
redis-cli HGET user:123 email          # "john@example.com"
redis-cli HGETALL user:123             # All fields

# In Laravel
// List (queue)
Cache::store('redis')->lpush('queue', 'job_data');
// Hash (object)
Cache::store('redis')->hset('user:123', 'email', 'john@example.com');
```

---

> 📖 Reference: [Laravel Docs — Cache](https://laravel.com/docs/cache)

*Related: [[10-laravel-framework]] | [[21-advanced-laravel]] | [[18-aws-deployment]] | [[15-testing]]*
