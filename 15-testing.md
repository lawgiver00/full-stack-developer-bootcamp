# 15 — Testing

> **Phase:** 5 — Testing | **Before this:** [[14-web-security-basics]] | **After this:** [[16-linux-and-cli]]

---

## What It Is

Testing is writing code that verifies your application code works correctly. Automated tests run every time you make changes, catching regressions before they reach production.

**Types of tests:**

- **Unit tests** — test a single function or class in isolation, with dependencies mocked. Fast, narrow scope.
- **Feature (integration) tests** — test a complete HTTP request/response cycle including the database. Slower, wider scope. Most valuable in Laravel.
- **Browser / end-to-end tests** — simulate a real user in a browser, clicking through the UI. Slowest, most realistic.

**Laravel's testing stack:**

- **PHPUnit** — the underlying test runner Laravel is built on
- **Pest PHP** — a modern, expressive testing framework layered on PHPUnit; Laravel's current recommendation
- **`RefreshDatabase` trait** — wraps each test in a transaction that rolls back; your test database starts clean every test
- **Factories** — generate model data for tests: `User::factory()->create()`, `Post::factory()->count(5)->create()`
- **HTTP testing** — `$this->post('/api/posts', [...])` makes a real HTTP request through your Laravel app
- **Assertions** — `assertStatus(201)`, `assertJson([...])`, `assertDatabaseHas('posts', [...])`

**Example Pest feature test:**
```php
it('allows authenticated users to create posts', function () {
    $user = User::factory()->create();

    $this->actingAs($user)
        ->postJson('/api/posts', [
            'title' => 'Test Post',
            'body'  => 'Content here',
        ])
        ->assertStatus(201)
        ->assertJsonPath('data.title', 'Test Post');

    $this->assertDatabaseHas('posts', ['title' => 'Test Post']);
});
```

---

## Why We Learn It

Tests are how you know your code works without manually clicking through the app every time you make a change. In a team, they're how you know your change didn't break someone else's feature. In a CI/CD pipeline (which we use on AWS), tests run automatically on every push — if they fail, the deploy doesn't happen.

The Laracasts forum project is tested. The "from scratch" series introduces testing. Real Laravel jobs at real companies require you to write tests. More importantly: once you have a test suite, refactoring is safe. You can confidently improve code knowing the tests will catch any breakage.

---

## Resources

### 1. Pest From Scratch (Laracasts · Subscription)
[![Laracasts — Pest From Scratch](images/lc-pest-from-scratch.png)](https://laracasts.com/series/pest-from-scratch)
Jeffrey Way's dedicated Pest PHP series. Covers the full testing API: `it()`, `test()`, `expect()`, datasets, lifecycle hooks, and mocking. The canonical Pest resource for Laravel developers.

### 2. Build a Forum With Laravel — Test-Driven sections (Laracasts · Subscription)
[![Laracasts — Forum Testing](images/lc-forum-testing.png)](https://laracasts.com/series/build-a-forum-with-laravel)
The forum project is partially test-driven. Watching Jeffrey Way write real feature tests for auth, post creation, replies, and authorization is the best way to see testing applied to production code.

### 3. Pest PHP — A Beginner's Guide (YouTube · Free)
[![YouTube — Pest PHP](images/yt-pestphp-crash.png)](https://www.youtube.com/watch?v=yzxBP-DcTBU)
A 30-minute introduction to Pest PHP covering syntax, feature tests, database assertions, and factories — a good orientation before the Laracasts series.

---

## Real-Life / Project Examples

1. **Testing the post API** — you write a feature test: create a user with Factory, authenticate as that user, `POST /api/posts` with valid data, assert `201` status, assert the response JSON contains the new post's ID, assert the `posts` table has the record. All in 10 lines of Pest.

2. **Testing authorization** — you write two tests: one where a regular user tries to delete another user's post (expects `403`) and one where the post owner deletes it (expects `204`). These tests document and enforce your authorization rules.

3. **Catching a regression with tests** — you refactor the `PostController` and accidentally break the pagination logic. The CI pipeline runs, 3 tests fail, the deploy is blocked. Without tests, this would have shipped to users.

4. **Mocking external services** — your `SendWelcomeEmail` job calls a third-party email API. In tests, you mock the API call with `Http::fake()` so tests don't actually send emails and don't fail when the service is down. Test the behavior, not the third party.

5. **CI/CD integration** — your GitHub Actions workflow runs `php artisan test --parallel` on every PR. Red tests block the merge. This is standard practice on any professional team.

**Skill check:** Write three Pest feature tests for the blog API from the [[10-laravel-framework]] skill check: one for successful post creation, one that verifies unauthenticated users get a 401, and one that verifies validation errors return a 422 with the right error structure.

---

---

## ✅ Knowledge Checklist

### ☐ Write a Pest feature test that makes an HTTP request and asserts a status code

Feature tests simulate real HTTP requests to your application. Unlike unit tests that mock everything, feature tests go through the full request lifecycle: routing, middleware, controller, and database. You make requests with `postJson()`, `getJson()`, etc., and assert the status code and response shape.

**End goal:** You can write a Pest test that POSTs to an endpoint, gets back a 201 response, and verify the response JSON contains expected fields.

```php
it('allows authenticated users to create a post', function () {
    $user = User::factory()->create();

    $response = $this->actingAs($user)
        ->postJson('/api/v1/posts', [
            'title'  => 'My Test Post',
            'body'   => 'This is a long enough body for the validation to pass.',
            'status' => 'draft',
        ]);

    $response->assertStatus(201)
             ->assertJsonPath('data.title', 'My Test Post')
             ->assertJsonPath('data.author.id', $user->id);
});
```

---

### ☐ Use `RefreshDatabase` and explain what it does

`RefreshDatabase` is a trait that wraps every test in a database transaction. The transaction rolls back after the test completes, leaving the test database clean for the next test. This means your tests don't interfere with each other and you never need to manually delete test data. It's one of the most important traits in Laravel testing.

**End goal:** You understand that `RefreshDatabase` keeps your test database pristine without manual cleanup, making it safe to create factories and assertions knowing each test starts fresh.

```php
use Illuminate\Foundation\Testing\RefreshDatabase;

class PostTest extends TestCase
{
    use RefreshDatabase;

    it('creates a post', function () {
        $user = User::factory()->create();
        // Database starts clean; transaction will roll back after test
        $this->assertTrue($user->exists);
    });
}
```

---

### ☐ Create a model with a Factory and use it in a test

Factories are classes that generate model instances with fake data. Instead of manually building model objects in tests, you call `User::factory()->create()` to generate a user with realistic defaults. You can also create multiple instances with `->count(5)` and customize attributes.

**End goal:** You can generate test data with factories, customize them with specific values, and use them throughout your tests without writing repetitive array declarations.

```php
// Generate a user with defaults
$user = User::factory()->create();

// Generate with custom attributes
$user = User::factory()->create([
    'email' => 'custom@example.com'
]);

// Generate multiple
$users = User::factory()->count(5)->create();

// Use relationships
$post = Post::factory()->for($user)->create();
```

---

### ☐ Use `actingAs()` to test authenticated endpoints

`actingAs()` tells the test to authenticate as a specific user for the duration of that request. It's how you simulate a logged-in user without actually logging in through the UI. Combine it with HTTP request methods like `postJson()` to test endpoints that require authentication.

**End goal:** You can test protected endpoints by acting as an authenticated user and verify that unauthenticated requests get 401 responses.

```php
it('returns 401 for unauthenticated requests', function () {
    $this->postJson('/api/v1/posts', ['title' => 'Test'])
         ->assertStatus(401);
});

it('allows authenticated users to post', function () {
    $user = User::factory()->create();

    $this->actingAs($user)
         ->postJson('/api/v1/posts', ['title' => 'Test Post'])
         ->assertStatus(201);
});
```

---

### ☐ Assert JSON response structure with `assertJsonPath()` and `assertJsonMissing()`

`assertJsonPath()` lets you drill into nested JSON and verify specific fields exist and have expected values. `assertJsonMissing()` verifies fields that should NOT be in the response (like password fields). These assertions make your tests precise and documentation-like.

**End goal:** You can write assertions that verify the exact shape and content of API responses, catching accidental leaks or missing fields.

```php
$response->assertJsonPath('data.title', 'My Test Post')
         ->assertJsonPath('data.author.id', $user->id)
         ->assertJsonMissing(['password'])
         ->assertJsonMissing(['created_at']); // sensitive fields excluded
```

---

### ☐ Use `Http::fake()` to mock an external HTTP call

`Http::fake()` intercepts outgoing HTTP requests in tests so they don't actually call external services. You can configure what response the fake HTTP call should return. This keeps tests fast, avoids hitting third-party rate limits, and removes external dependencies.

**End goal:** You can write tests that call external APIs without actually calling them, making tests deterministic and free from external service failures.

```php
it('sends a welcome email on registration', function () {
    Http::fake([
        'https://mail.example.com/send' => Http::response(['id' => '123'], 200),
    ]);

    $this->postJson('/api/register', [
        'name'  => 'John Doe',
        'email' => 'john@example.com',
    ]);

    Http::assertSent(function ($request) {
        return $request->url() === 'https://mail.example.com/send';
    });
});
```

---

### ☐ Test that an unauthorized user gets a 403 response

Authorization testing verifies that users can only access resources they own. A 403 means "you're authenticated but not permitted." This is different from 401 (not authenticated). Test both paths: user tries to delete another user's post (403) and the owner deletes it (204).

**End goal:** You understand the difference between 401 (auth missing) and 403 (auth present but no permission), and you can write tests for authorization rules.

```php
it('returns 403 when a user tries to delete another users post', function () {
    $owner  = User::factory()->create();
    $other  = User::factory()->create();
    $post   = Post::factory()->for($owner)->create();

    $this->actingAs($other)
         ->deleteJson("/api/v1/posts/{$post->id}")
         ->assertStatus(403);
});

it('allows the owner to delete their post', function () {
    $user = User::factory()->create();
    $post = Post::factory()->for($user)->create();

    $this->actingAs($user)
         ->deleteJson("/api/v1/posts/{$post->id}")
         ->assertStatus(204);
});
```

---

### ☐ Run tests in parallel with `php artisan test --parallel`

Parallel test execution runs multiple test files at the same time, reducing total test duration. Each parallel process gets its own test database. As your test suite grows, parallel execution scales it from minutes to seconds. Modern Pest and PHPUnit handle this automatically.

**End goal:** You can run your entire test suite in parallel and understand that it speeds up your feedback loop without requiring any test code changes.

```bash
# Run all tests in parallel (detects CPU cores automatically)
php artisan test --parallel

# Run with a specific number of processes
php artisan test --parallel --processes=4

# Observe tests running simultaneously
# Test output aggregates at the end
```

---

### ☐ Explain the difference between unit tests and feature tests

Unit tests verify a single class or function in isolation with all dependencies mocked. They're fast and narrow. Feature tests make real HTTP requests through your app, hitting middleware and the database. They're slower but more realistic and catch integration problems unit tests miss. Most of your Laravel tests should be feature tests.

**End goal:** You can explain when to write a unit test (testing a single utility function) versus a feature test (testing an endpoint), and understand the tradeoff between speed and coverage.

```php
// Unit test — isolated, mocked
it('calculates discount correctly', function () {
    $calculator = new DiscountCalculator();
    $result = $calculator->apply(100, 0.1); // 10% off
    expect($result)->toBe(90);
});

// Feature test — full HTTP cycle
it('applies discount to order', function () {
    $user = User::factory()->create();
    $this->actingAs($user)
         ->postJson('/api/orders', ['total' => 100])
         ->assertJsonPath('total_after_discount', 90);
});
```

---

> 📖 Reference: [Pest PHP Docs](https://pestphp.com/docs/)

*Related: [[10-laravel-framework]] | [[19-ci-cd]] | [[09-php-fundamentals]] | [[12-restful-apis]]*
