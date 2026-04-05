# 09 — PHP Fundamentals

> **Phase:** 3 — Backend Development | **Before this:** [[08-css-frameworks-tailwind]] | **After this:** [[10-laravel-framework]]

---

## What It Is

PHP is a server-side scripting language that runs on the web server (not in the browser). It processes requests, talks to databases, applies business logic, and returns HTML or JSON. Modern PHP (8.0+) is a very different language from the PHP 5 spaghetti code you might have seen in old WordPress themes.

**Modern PHP 8+ concepts you need:**

- Types — `string`, `int`, `float`, `bool`, `array`, `null`, `mixed`, and union types (`string|null`)
- Named arguments — `array_slice(array: $items, offset: 0, length: 5)`
- Match expressions — cleaner than `switch`
- Nullsafe operator — `$user?->profile?->bio` instead of nested null checks
- Readonly properties — immutable class properties
- Fibers — lightweight concurrency (used internally by Laravel queues)
- Enums — native backed enums instead of constants

**OOP concepts (essential for Laravel):**
- Classes, properties, methods, and constructors
- Interfaces and abstract classes
- Traits — PHP's way to share methods across classes
- Visibility: `public`, `protected`, `private`
- Static methods and properties
- Dependency injection — passing dependencies as constructor arguments instead of creating them inside the class

**The Laravel-relevant PHP you'll use every day:**
- Arrays and array functions (`array_map`, `array_filter`, `array_keys`, `in_array`)
- String functions and manipulation
- `foreach`, `while`, `match`
- Error handling with exceptions
- Closures and first-class callables
- Autoloading and namespaces (PSR-4)

---

## Why We Learn It

Laravel is PHP. Every time you open a controller, a model, a service class, or a middleware, you're reading PHP. When Eloquent builds a query, it's PHP executing behind the scenes. When a job is dispatched to a queue, it's a PHP class being serialized and deserialized. You don't need to be a PHP expert before touching Laravel, but you need to understand classes, dependency injection, and closures or you'll be confused by Laravel's "magic" constantly.

---

## Resources

### 1. PHP for Beginners (2023 Edition) (Laracasts · Free)
[![Laracasts — PHP for Beginners](images/lc-php-beginners.png)](https://laracasts.com/series/php-for-beginners-2023-edition)
Jeffrey Way's free PHP series is the best PHP introduction available, period. It uses modern PHP 8 from the start — no legacy patterns. OOP, types, closures, and namespaces are all covered before you touch Laravel.

### 2. Object-Oriented Principles in PHP (Laracasts · Subscription)
[![Laracasts — OOP PHP](images/lc-oop-php.png)](https://laracasts.com/series/object-oriented-principles-in-php)
The follow-up series that covers interfaces, abstract classes, traits, and dependency injection in the context of Laravel patterns. Read this before you try to understand the Laravel Service Container.

### 3. PHP for Absolute Beginners (YouTube · Free)
[![Traversy — PHP Beginners](images/yt-traversy-php.png)](https://www.youtube.com/watch?v=2eebptXfEvw)
Brad Traversy's 1h 22m hands-on PHP 8 fundamentals video. Useful as a quick reference alongside the Laracasts series or as a warm-up if you have no PHP experience at all.

---

## Real-Life / Project Examples

1. **Laravel Service class with dependency injection** — the pattern Jeffrey Way uses throughout the forum project. [Build a Forum With Laravel](https://laracasts.com/series/build-a-forum-with-laravel) shows real Service classes extracted from fat controllers.

2. **PHP Enums in a Laravel model** — [Laravel Docs — Eloquent Casting to Enums](https://laravel.com/docs/eloquent-mutators#enum-casting) — a `PostStatus` enum backed by a string, auto-cast from the database column. This is modern PHP 8.1 in production.

3. **Closures as middleware** — see how Laravel's middleware pipeline uses closures: [Laravel Docs — Middleware](https://laravel.com/docs/middleware). The `$next` parameter is a PHP closure wrapping the rest of the request pipeline.

4. **PHP 8 named arguments and match expressions** — [PHP 8.0 release notes](https://www.php.net/releases/8.0/) with code examples. `match` expressions replace `switch` in almost every Laravel codebase written since 2021.

5. **Laravel Collections — PHP arrays supercharged** — [Laravel Docs — Collections](https://laravel.com/docs/collections). Every method (`filter`, `map`, `pluck`, `groupBy`) is a PHP closure applied to an array. Understanding both makes Collections obvious.

**Skill check:** Write a `UserService` class with a method `getActiveAdmins(array $users): array`, typed constructor, and use a `match` expression inside it. Explain what `readonly` would change if you added it to the properties.

---

---

## ✅ Knowledge Checklist

### ☐ Declare a typed class with `public`, `protected`, and `private` properties

Classes are the foundation of modern PHP. Type hints tell the PHP engine exactly what kind of data each property holds, making your code self-documenting and catching errors at runtime. Visibility modifiers (`public`, `protected`, `private`) control what code can access each property — essential for encapsulation and maintainability.

**End goal:** You can create a class with typed properties, understand what each visibility modifier means, and use them appropriately to hide internal implementation details from callers.

```php
<?php

class Post
{
    public string $title;                  // Accessible from anywhere
    protected string $internalStatus;      // Only this class and subclasses
    private int $revisionCount = 0;        // Only this class

    public function __construct(string $title) {
        $this->title = $title;
    }
}
```

---

### ☐ Write a constructor with dependency injection using PHP 8 promoted properties

PHP 8's promoted properties let you declare and initialize class properties directly in the constructor signature. Instead of writing the parameter, then assigning it to `$this->property`, you write it once with visibility. This pairs perfectly with dependency injection — passing dependencies in to prevent tight coupling.

**End goal:** You can write concise constructors with promoted properties, understand why injecting dependencies is better than creating them inside the class, and use this pattern in service classes.

```php
<?php

namespace App\Services;

use Psr\Log\LoggerInterface;

class PostService
{
    public function __construct(
        private readonly LoggerInterface $logger,
        private readonly MailerInterface $mailer,
    ) {}

    public function publish(Post $post): void
    {
        $this->logger->info('Publishing post', ['id' => $post->id]);
    }
}
```

---

### ☐ Use `match` expression instead of `switch`

`match` is PHP 8's cleaner alternative to `switch`. It evaluates a condition and returns a value directly (not just executing statements). Unlike `switch`, `match` uses strict comparison (===), preventing accidental type juggling bugs. It exhaustiveness is checked — forgetting a case is caught quickly.

**End goal:** You can write readable conditional logic using `match` expressions, understand the difference from `switch`, and handle complex branching without nested if-statements.

```php
<?php

enum PostStatus: string
{
    case Draft = 'draft';
    case Published = 'published';
    case Archived = 'archived';
}

$message = match ($post->status) {
    PostStatus::Draft     => 'This is a draft',
    PostStatus::Published => 'Live on the site',
    PostStatus::Archived  => 'No longer visible',
};
```

---

### ☐ Use the nullsafe operator `?->` to avoid nested null checks

The nullsafe operator `?->` lets you chain property/method access on a variable that might be null. If any step is null, the whole expression returns null instead of throwing an error. This eliminates verbose nested `if` checks that clutter your code.

**End goal:** You can safely access nested properties without wrapping them in protective null checks, understand when `?->` returns null, and write cleaner conditional chains.

```php
// Old way — verbose
$city = null;
if ($user !== null && $user->profile !== null && $user->profile->address !== null) {
    $city = $user->profile->address->city;
}

// PHP 8 nullsafe operator — cleaner
$city = $user?->profile?->address?->city;
```

---

### ☐ Write an interface and implement it in two different classes

Interfaces define a contract — a list of public methods a class must implement. They let you code against abstractions instead of concrete classes, making your code flexible and testable. Two classes implementing the same interface can be swapped interchangeably.

**End goal:** You can write interfaces that define contracts, implement them in multiple classes, and use interfaces to reduce coupling between parts of your application.

```php
<?php

interface StorageInterface {
    public function put(string $path, string $contents): bool;
    public function get(string $path): string;
}

class LocalStorage implements StorageInterface {
    public function put(string $path, string $contents): bool { /* ... */ }
    public function get(string $path): string { /* ... */ }
}

class S3Storage implements StorageInterface {
    public function put(string $path, string $contents): bool { /* ... */ }
    public function get(string $path): string { /* ... */ }
}
```

---

### ☐ Explain what a trait is and when to use one vs inheritance

Traits are reusable method collections you mix into classes without inheritance. Use them when multiple unrelated classes need the same methods (timestamps, soft-delete behavior, UUID generation). Inheritance is for "is-a" relationships; traits are for "has-this-behavior" needs.

**End goal:** You understand the difference between inheritance and trait composition, can identify when a trait is appropriate, and can write traits that other classes include via the `use` keyword.

```php
<?php

trait HasTimestamps {
    public function touchedAt(): DateTime {
        return $this->updated_at;
    }
}

class Post {
    use HasTimestamps;
    public DateTime $updated_at;
}

class Comment {
    use HasTimestamps;
    public DateTime $updated_at;
}
```

---

### ☐ Use `array_map`, `array_filter`, and `array_reduce` without docs

These three functions apply transformations to arrays using closures. `array_map` transforms each element, `array_filter` keeps only matching elements, `array_reduce` combines all elements into a single value. They're the backbone of functional programming in PHP and used constantly in Laravel.

**End goal:** You can use these functions fluently without looking up syntax, chain them together for complex transformations, and understand how they compare to Laravel Collections.

```php
<?php

$users = [
    ['id' => 1, 'name' => 'Alice', 'role' => 'admin', 'active' => true],
    ['id' => 2, 'name' => 'Bob', 'role' => 'user', 'active' => true],
    ['id' => 3, 'name' => 'Charlie', 'role' => 'admin', 'active' => false],
];

// Filter active admins, then pluck names
$adminNames = array_map(
    fn($user) => $user['name'],
    array_filter($users, fn($u) => $u['active'] && $u['role'] === 'admin')
);

// Reduce to count by role
$byRole = array_reduce($users, function($carry, $user) {
    $carry[$user['role']] ??= 0;
    $carry[$user['role']]++;
    return $carry;
}, []);
```

---

### ☐ Explain closures and write one that captures a variable from outer scope

Closures are anonymous functions you can store in variables and pass around. The `use()` keyword lets them "capture" variables from the surrounding scope. They're used everywhere in Laravel: route callbacks, array transformations, middleware, event listeners, and job handlers.

**End goal:** You can write and use closures confidently, understand variable capture, recognize that `$this` can be bound to closures, and know when a closure is the right tool.

```php
<?php

$multiplier = 2;

$double = function($number) use ($multiplier) {
    return $number * $multiplier;
};

echo $double(5);  // 10

// Capture by reference to modify outer variable
$count = 0;
$increment = function() use (&$count) {
    $count++;
};

$increment();
$increment();
echo $count;  // 2
```

---

### ☐ Write a backed enum and use it in a conditional

Enums (PHP 8.1+) are typed sets of named values. A "backed" enum maps to a primitive value (string or int) stored in the database. They're type-safe alternatives to string/int constants and integrate deeply with Eloquent casting, making your code clearer and preventing invalid states.

**End goal:** You can define backed enums with meaningful names, use them in conditionals with type safety, cast them in Eloquent models, and understand why they're better than constants.

```php
<?php

enum PostStatus: string
{
    case Draft = 'draft';
    case Published = 'published';
    case Archived = 'archived';

    public function label(): string
    {
        return match ($this) {
            self::Draft => 'Draft',
            self::Published => 'Published',
            self::Archived => 'Archived',
        };
    }
}

// In Eloquent model:
class Post extends Model
{
    protected $casts = ['status' => PostStatus::class];
}

// Type-safe conditional
if ($post->status === PostStatus::Published) {
    echo $post->status->label();
}
```

---

> 📖 Reference: [PHP 8 New Features](https://www.php.net/releases/8.0/)

*Related: [[10-laravel-framework]] | [[11-databases-mysql]] | [[13-authentication-and-security]]*
