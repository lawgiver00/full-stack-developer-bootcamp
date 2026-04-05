# 11 — Databases & MySQL

> **Phase:** 3 — Backend Development | **Before this:** [[10-laravel-framework]] | **After this:** [[12-restful-apis]]

---

## What It Is

A relational database stores data in structured tables with rows and columns, and defines relationships between tables using foreign keys. MySQL is the most widely used open-source relational database — and the M in LAMP.

**Core database concepts:**

- **Tables, rows, columns, and data types** — the basic structure
- **Primary keys** — unique identifiers for rows (usually `id`)
- **Foreign keys** — columns that reference rows in another table (establishing relationships)
- **SQL** — Structured Query Language; the language all relational databases speak
  - `SELECT`, `INSERT`, `UPDATE`, `DELETE` — the four operations
  - `WHERE`, `ORDER BY`, `LIMIT`, `GROUP BY`, `HAVING`
  - `JOIN` types: `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`
  - Aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MAX()`, `MIN()`
- **Indexes** — make queries faster by creating lookup structures on columns
- **Transactions** — group multiple operations so they all succeed or all fail
- **Normalization** — organizing tables to reduce redundancy (1NF, 2NF, 3NF)
- **N+1 Problem** — a performance trap where you execute one query per row instead of one joined query

**Eloquent-specific database concepts:**
- Migrations — version-controlled schema changes (`Schema::create`, `Schema::table`)
- Eloquent relationships: `hasOne`, `hasMany`, `belongsTo`, `belongsToMany`, `hasManyThrough`
- Eager loading with `with()` — the fix for N+1 queries
- Query Builder — `DB::table()->where()->get()`
- Model scopes — reusable query constraints

---

## Why We Learn It

Every web application stores data. Users, posts, orders, sessions, products — it all lives in a database. Even if Eloquent abstracts most of the SQL, you need to understand what's happening underneath to write efficient queries, design schemas that can scale, and debug performance problems. The N+1 problem is one of the most common performance bugs in Laravel apps — you won't recognize it without understanding how database queries work.

On AWS, we use **RDS (MySQL)** as our managed database. Understanding how MySQL works helps you configure things like read replicas, connection pooling, and backup windows.

---

## Resources

### 1. The Ultimate MySQL Bootcamp (Udemy · Subscription)
[![Udemy — MySQL Bootcamp](images/ud-mysql-bootcamp.png)](https://www.udemy.com/course/the-ultimate-mysql-bootcamp-go-from-sql-beginner-to-expert/)
Colt Steele's 37-hour comprehensive SQL course. Covers SELECT, JOINs, aggregates, subqueries, indexes, triggers, and real-world data design. The "Relationships" section is essential before touching Eloquent.

### 2. Laravel From Scratch (2026) — Migrations & Eloquent (Laracasts · Subscription)
[![Laracasts — Laravel From Scratch DB](images/lc-laravel-from-scratch-db.png)](https://laracasts.com/series/laravel-from-scratch-2026)
Jeffrey Way covers migrations, seeding, factories, Eloquent relationships, and eager loading in the context of building a real application. The most practical MySQL introduction for a Laravel developer.

### 3. MySQL Tutorial for Beginners — Full Course (YouTube · Free)
[![Programming with Mosh — MySQL](images/yt-mysql-crash.png)](https://www.youtube.com/watch?v=7S_tz1z_5bA)
Programming with Mosh's 3-hour free course. Covers schema design, SQL fundamentals, and joins with clean, clear examples. Good supplement to the Udemy course.

---

## Real-Life / Project Examples

1. **Forum database schema** — [Build a Forum With Laravel](https://laracasts.com/series/build-a-forum-with-laravel) — `threads`, `replies`, `channels`, `subscriptions`, `likes` (pivot). The GitHub source shows the migrations: [github.com/laracasts/council/database/migrations](https://github.com/laracasts/council/tree/master/database/migrations)

2. **The N+1 problem and how to fix it** — [Laravel Docs — Eager Loading](https://laravel.com/docs/eloquent-relationships#eager-loading). `Post::with('user')->get()` vs 21 separate queries. Detect it with [Laravel Telescope](https://laravel.com/docs/telescope).

3. **Adding a composite index** — [Laravel Docs — Migrations — Indexes](https://laravel.com/docs/migrations#available-index-types). `$table->index(['status', 'published_at'])` in a migration turns a 2-second query into 5ms on large tables.

4. **Database transactions in Laravel** — [Laravel Docs — Database Transactions](https://laravel.com/docs/database#database-transactions). `DB::transaction(function() { ... })` — all or nothing.

5. **AWS RDS MySQL setup walkthrough** — [AWS Docs — Creating a MySQL DB Instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html). Private subnet, security group allowing EC2 only, `.env` pointing at the endpoint.

**Skill check:** Write the raw SQL (no Eloquent) to get posts from the last 30 days with their author's name, ordered by reply count descending, limited to 10. Then write the Eloquent equivalent.

---

---

## ✅ Knowledge Checklist

### ☐ Write a `SELECT` with a `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY`, and `LIMIT`

These are the core SQL building blocks. `SELECT` chooses columns. `JOIN` combines rows from multiple tables. `WHERE` filters rows. `GROUP BY` aggregates rows into groups. `ORDER BY` sorts. `LIMIT` caps the result count. Mastering these SQL fundamentals is essential — even when you use Eloquent, you need to understand what queries run underneath.

**End goal:** You can write SQL queries that join tables, filter results, aggregate data, and apply ordering without looking up syntax. You can trace through a complex query and predict its output.

```sql
SELECT
    users.name,
    COUNT(posts.id) AS post_count,
    MAX(posts.published_at) AS latest_post
FROM users
LEFT JOIN posts ON users.id = posts.user_id
WHERE users.active = 1
GROUP BY users.id
HAVING COUNT(posts.id) > 0
ORDER BY post_count DESC
LIMIT 10;
```

---

### ☐ Explain what an index does and when you should add one

An index is a lookup structure on one or more columns (like a book's index for a topic). Without an index, MySQL scans every row; with an index, it jumps directly to matching rows. Indexes speed up queries but slow down inserts/updates. Add indexes to columns in `WHERE` clauses, `JOIN ON` conditions, and `ORDER BY` clauses.

**End goal:** You understand the tradeoff between query speed and write speed, can identify which columns need indexes, and know how to add them in migrations.

```php
// Migration example
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained();
    $table->string('title');
    $table->string('status');
    $table->timestamp('published_at')->nullable();
    $table->timestamps();

    // Single column index
    $table->index('user_id');

    // Composite index for: WHERE status = ? ORDER BY published_at
    $table->index(['status', 'published_at']);
});
```

---

### ☐ Explain the N+1 problem and how `with()` fixes it in Eloquent

The N+1 problem happens when you loop over a collection and access a related model inside the loop. Query 1 fetches the collection. Then N more queries fetch related data for each row. Solution: eager load with `with()` — fetch all related data upfront in one query. This turns N+1 queries into 2.

**End goal:** You can identify N+1 queries in code, use `with()` to eager load relationships, understand which relationships need loading, and use Laravel Telescope to detect hidden N+1s.

```php
// N+1 problem
$posts = Post::all();  // 1 query
foreach ($posts as $post) {
    echo $post->user->name;  // N more queries (accessing user for each post)
}

// Fixed with eager loading
$posts = Post::with('user')->get();  // 2 queries total
foreach ($posts as $post) {
    echo $post->user->name;  // No query — already loaded
}
```

---

### ☐ Write a migration with a foreign key and cascade delete

Migrations version-control schema changes. A foreign key constraint enforces referential integrity — a post's `user_id` must exist in the users table. `cascadeOnDelete()` means deleting a user automatically deletes their posts. Without it, you'd have orphaned posts pointing to non-existent users.

**End goal:** You can write migrations that create and modify table structures, add foreign key constraints with cascading behavior, and understand the implications of each cascade option.

```php
<?php

namespace Database\Migrations;

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->string('title');
            $table->longText('body');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('posts');
    }
};
```

---

### ☐ Define `hasMany`, `belongsTo`, and `belongsToMany` with a pivot table

Relationships in Eloquent mirror database relationships. `hasMany` is one-to-many. `belongsTo` is the inverse. `belongsToMany` is many-to-many through a pivot table. The pivot table (e.g., `post_tag`) links two tables together. Eloquent handles the JOINs and populates the relationships automatically.

**End goal:** You can define all three relationship types in models, create migrations for pivot tables, attach/detach records through pivot tables, and access related data fluently.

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
        return $this->belongsToMany(Tag::class)->withTimestamps();
    }
}

// Usage
$post = Post::find(1);
$post->tags()->attach([1, 2, 3]);  // Link tag IDs to this post
$post->tags()->detach(1);           // Unlink tag 1
$post->tags()->sync([1, 2]);        // Set tags to exactly 1 and 2
```

---

### ☐ Use a database transaction to wrap multiple operations

Transactions group multiple database operations so they all succeed or all fail together. If something goes wrong mid-transaction, everything rolls back. This prevents data inconsistency (e.g., an order created but inventory not decremented). Wrap all-or-nothing logic in `DB::transaction()`.

**End goal:** You understand ACID properties, can identify when transactions are necessary, write transactional code in Laravel, and know how to handle transaction failures.

```php
<?php

use Illuminate\Support\Facades\DB;

public function createOrderWithItems(Request $request): Order
{
    return DB::transaction(function () use ($request) {
        // If any operation fails, all roll back automatically
        $order = Order::create($request->validated());

        foreach ($request->items as $item) {
            $order->items()->create($item);

            // Decrement inventory
            Product::find($item['product_id'])
                   ->decrement('inventory_count', $item['quantity']);
        }

        // Dispatch notification job
        SendOrderConfirmation::dispatch($order);

        return $order;
    });
}
```

---

### ☐ Explain the difference between `find()`, `first()`, `firstOrFail()`, and `get()`

These are four ways to retrieve records. `find()` gets by primary key. `first()` gets one record matching your constraints. `firstOrFail()` throws an exception if not found (good for detail pages). `get()` returns all matching records as a collection. Choosing the right method prevents bugs and makes intent clear.

**End goal:** You understand what each method returns, when to use each one, and how they affect error handling in your application.

```php
<?php

// find() — get by primary key, returns null if not found
$post = Post::find(1);

// first() — get one record matching constraints, returns null if not found
$post = Post::where('slug', 'my-post')->first();

// firstOrFail() — get one or throw 404, good for route model binding
$post = Post::where('slug', $slug)->firstOrFail();

// get() — get all matching records as a collection
$posts = Post::where('status', 'published')->get();

// Chaining — build complex queries
$post = Post::where('user_id', 1)
    ->where('status', 'published')
    ->first();
```

---

### ☐ Write a local scope on an Eloquent model and use it in a query chain

Model scopes are reusable query constraints. Define a `scope*` method on your model, and call it without the `scope` prefix. `scopePublished()` becomes `->published()`. Scopes keep your query logic in one place and make controller code cleaner and more readable.

**End goal:** You can write scopes that encapsulate common query patterns, chain multiple scopes together, use scopes in relationships, and understand the difference between local and global scopes.

```php
<?php

// Post model
class Post extends Model
{
    // Local scope — called as ->published()
    public function scopePublished(Builder $query): Builder
    {
        return $query->where('status', 'published')
                     ->whereNotNull('published_at');
    }

    // Another scope — called as ->recent()
    public function scopeRecent(Builder $query): Builder
    {
        return $query->orderBy('published_at', 'desc');
    }

    // Scope with parameters
    public function scopeByUser(Builder $query, User $user): Builder
    {
        return $query->where('user_id', $user->id);
    }
}

// In controller — chain scopes together
$posts = Post::published()
    ->byUser($user)
    ->recent()
    ->paginate(15);
```

---

> 📖 Reference: [Laravel Docs — Eloquent](https://laravel.com/docs/eloquent)

*Related: [[10-laravel-framework]] | [[12-restful-apis]] | [[18-aws-deployment]] | [[21-advanced-laravel]]*
