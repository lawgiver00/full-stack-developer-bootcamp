# 12 — RESTful APIs

> **Phase:** 3 — Backend Development | **Before this:** [[11-databases-mysql]] | **After this:** [[13-authentication-and-security]]

---

## What It Is

An API (Application Programming Interface) is a contract between two pieces of software — one says "here are the requests I'll accept," the other sends those requests and gets structured data back.

**REST (Representational State Transfer)** is the most common architecture style for web APIs. A RESTful API uses:
- **HTTP methods** to indicate intent: `GET` (read), `POST` (create), `PUT/PATCH` (update), `DELETE` (remove)
- **URLs as resource identifiers**: `/api/posts`, `/api/posts/42`, `/api/posts/42/comments`
- **HTTP status codes** to communicate outcomes: `200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `422 Unprocessable Entity`, `500 Server Error`
- **JSON as the data format** for both requests and responses

**REST naming conventions:**
```
GET    /api/posts          → list all posts
POST   /api/posts          → create a post
GET    /api/posts/{id}     → get one post
PUT    /api/posts/{id}     → replace a post
PATCH  /api/posts/{id}     → partially update a post
DELETE /api/posts/{id}     → delete a post
```

**Laravel API tools:**
- `routes/api.php` — all API routes (automatically prefixed `/api`)
- `Route::apiResource('posts', PostController::class)` — generates all 5 resourceful routes at once
- `JsonResource` — transforms Eloquent models into consistent JSON shapes
- `ResourceCollection` — for paginated lists of resources
- `FormRequest` — validates and authorizes incoming API requests

---

## Why We Learn It

This is the bridge between your Vue frontend and your Laravel backend. The Vue SPA calls your API. Mobile apps call your API. Third-party services call your API. Every modern web application has one. Understanding REST conventions means every API you build (or consume) makes intuitive sense — you know what `PATCH /api/users/5` does before you open the code.

It's also where you learn the difference between `401 Unauthorized` (not logged in) and `403 Forbidden` (logged in but not allowed) — a distinction that matters for both UX and security.

---

## Resources

### 1. Laravel, Vue and SPAs — REST API (Laracasts · Subscription)
[![Laracasts — Laravel Vue SPAs API](images/lc-vue-spas-api.png)](https://laracasts.com/series/laravel-vue-and-spas)
Jeffrey Way builds the full REST API layer consumed by the Vue SPA: `apiResource` routes, `JsonResource` response shaping, Sanctum auth, and pagination. The most directly applicable REST API resource for this stack.

### 2. RESTful API with Laravel (Udemy · Subscription)
[![Udemy — Laravel REST API](images/ud-laravel-api.png)](https://www.udemy.com/course/restful-api-with-laravel-php-homestead-passport-hateoas/)
A dedicated Laravel API course covering resources, collections, API versioning, Passport/Sanctum authentication, and response shaping patterns.

### 3. Build a REST API (YouTube · Free)
[![Traversy — REST API](images/yt-traversy-rest-api.png)](https://www.youtube.com/watch?v=-MTSQjw5DrM)
Brad Traversy's 1h 40m walkthrough of REST principles and conventions. Language-agnostic, so the HTTP verb and URL design patterns are the focus — exactly what you need to understand before writing routes.

---

## Real-Life / Project Examples

1. **Vue → Axios → Laravel API flow** — [Laracasts SPA series](https://laracasts.com/series/laravel-vue-and-spas) shows the full cycle: component mounts, `axios.get('/api/assets')`, `PostController@index` returns a `JsonResource`, Vue renders. Real code, real project.

2. **`apiResource` routes in Laravel** — [Laravel Docs — Resource Controllers](https://laravel.com/docs/controllers#resource-controllers). One line generates all 5 REST routes. `php artisan route:list` shows the URL, method, and handler for every endpoint.

3. **JsonResource response shaping** — [Laravel Docs — API Resources](https://laravel.com/docs/eloquent-resources). The `toArray()` method controls exactly what JSON the client receives. Different responses for list vs detail endpoints.

4. **Testing your API with Hoppscotch** — [hoppscotch.io](https://hoppscotch.io/) — free browser-based API client. Set the `Authorization: Bearer {token}` header, hit your endpoints, read the JSON responses. Use this constantly while building.

5. **Rate limiting** — [Laravel Docs — Rate Limiting](https://laravel.com/docs/routing#rate-limiting). `throttle:60,1` middleware with Redis backing. Returns `429 Too Many Requests` with a `Retry-After` header.

**Skill check:** Design the URL structure and HTTP methods for a REST API managing a library's books, authors, and loans. Write it as a routes table. Then implement `routes/api.php` using `apiResource` for each.

---

---

## ✅ Knowledge Checklist

### ☐ Name the 5 REST HTTP methods and what each is used for

REST is built on HTTP verbs that describe intent. GET reads data, POST creates, PUT/PATCH modifies, and DELETE removes. Each method has semantics: GET is idempotent and cacheable, POST is not. Understanding which verb to use for which operation is fundamental to API design.

**End goal:** You can explain what `PATCH /api/posts/5` does without opening the code, and you understand why using `GET` to delete something is wrong.

```bash
# These HTTP verbs form the complete CRUD vocabulary for REST APIs
GET    /api/posts          # Read all
POST   /api/posts          # Create one
GET    /api/posts/5        # Read specific
PUT    /api/posts/5        # Replace (entire resource)
PATCH  /api/posts/5        # Update (specific fields)
DELETE /api/posts/5        # Delete one
```

---

### ☐ Design a URL structure for a nested resource (e.g. posts and comments)

Nested URLs represent parent-child relationships in your data model. `/api/posts/5/comments` means "all comments on post 5", while `/api/posts/5/comments/12` means "comment 12 on post 5". This structure mirrors your data hierarchy and makes the API intuitive.

**End goal:** You can design a nested URL scheme for any two-level relationship (users and posts, articles and comments, etc.) and explain why the structure matches your data model.

```php
// routes/api.php — resource nesting
Route::apiResource('posts', PostController::class);
Route::apiResource('posts.comments', CommentController::class);  // Nests comments under posts

// This generates:
// GET    /api/posts/5/comments
// POST   /api/posts/5/comments
// GET    /api/posts/5/comments/12
// PUT    /api/posts/5/comments/12
// DELETE /api/posts/5/comments/12
```

---

### ☐ Explain the difference between 401 and 403

401 Unauthorized means "you didn't prove who you are" — typically a missing or invalid token. 403 Forbidden means "I know who you are, but you're not allowed to do this" — authorization failed. Both return errors, but for different reasons. This distinction is critical for frontend UX: a 401 usually means redirect to login, while a 403 means "access denied."

**End goal:** You can look at an error response and immediately know whether to direct the user to log in again (401) or tell them they lack permission (403).

```php
// In a policy or controller:
public function update(User $user, Post $post)
{
    // 401 if $user is null (not authenticated)
    // 403 if $user exists but doesn't own the post (not authorized)
    return $user->id === $post->user_id;
}
```

---

### ☐ Explain what idempotency means and which HTTP methods are idempotent

An idempotent operation produces the same result no matter how many times you repeat it. GET, PUT, and DELETE are idempotent: fetching a post twice gives the same post, replacing it twice results in the same final state. POST is not idempotent: submitting a form twice creates two resources. This matters for retries and reliability.

**End goal:** You understand why it's safe to retry a GET or PUT but risky to retry a POST without additional safeguards.

```bash
# Idempotent: can replay safely
GET    /api/posts/5       → same data, always
PUT    /api/posts/5       → same final state, always
DELETE /api/posts/5       → same result (deleted), always

# NOT idempotent: multiple calls = multiple effects
POST   /api/posts         → creates a NEW resource each time
```

---

### ☐ Use `Route::apiResource()` and explain what routes it generates

`Route::apiResource('posts', PostController::class)` generates all five RESTful routes in one line: index, store, show, update, destroy. It's a convention-based shortcut that maps HTTP verbs and URLs to controller methods automatically. This saves boilerplate and enforces consistency across your API.

**End goal:** You can use `apiResource` to declare a resource, check what routes it generates with `php artisan route:list`, and implement the correct controller methods.

```php
// routes/api.php
Route::apiResource('posts', PostController::class);

// Equivalent to:
Route::get('/posts', 'PostController@index');
Route::post('/posts', 'PostController@store');
Route::get('/posts/{post}', 'PostController@show');
Route::put('/posts/{post}', 'PostController@update');
Route::delete('/posts/{post}', 'PostController@destroy');
```

---

### ☐ Shape a JSON response with `JsonResource` including conditional fields

`JsonResource` is a transformer layer that converts Eloquent models to consistent JSON. It lets you include or exclude fields, add relationships, and conditionally show sensitive data (e.g., only the owner sees their email). This keeps your API contracts clean and decoupled from your database schema.

**End goal:** You can write a `JsonResource` class that transforms a Post model into a specific JSON shape, including relationships conditionally.

```php
// app/Http/Resources/PostResource.php
class PostResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id'       => $this->id,
            'title'    => $this->title,
            'body'     => $this->body,
            'author'   => new UserResource($this->whenLoaded('user')),
            'email'    => $this->when($request->user()?->is($this->user), $this->user->email),
            'comments' => CommentResource::collection($this->whenLoaded('comments')),
        ];
    }
}
```

---

### ☐ Return a paginated collection using `ResourceCollection`

`ResourceCollection` wraps paginated Eloquent results (from `->paginate()`) and transforms each item through a `JsonResource`. The response includes metadata (current_page, last_page, total) so the frontend knows how to render pagination. This is the standard pattern for list endpoints.

**End goal:** You can fetch a paginated list of resources, return them through a `ResourceCollection`, and the frontend receives both data and pagination metadata.

```php
// In PostController@index
public function index(): AnonymousResourceCollection
{
    $posts = Post::latest()->paginate(15);
    return PostResource::collection($posts);
    // Returns: { data: [...], meta: { current_page, last_page, total, ... } }
}

// Vue consumes it:
const { data } = await axios.get('/api/posts?page=2')
// data.data    → array of posts
// data.meta    → pagination metadata
```

---

### ☐ Write a rate-limited route group with `throttle` middleware

Rate limiting prevents abuse by restricting how many requests a user or IP can make in a time window. `throttle:60,1` means "60 requests per 1 minute". When exceeded, the user receives a 429 Too Many Requests response. This protects login endpoints, expensive operations, and public APIs from brute-force attacks and DoS.

**End goal:** You can wrap sensitive routes (login, password reset, file uploads) in a throttle middleware and understand how it rejects excess requests.

```php
// routes/api.php
Route::middleware('throttle:60,1')->group(function () {
    Route::apiResource('posts', PostController::class);
});

// Or per-route for login:
Route::post('/login', LoginController::class)->middleware('throttle:5,1');  // 5 per minute

// Response headers on throttle:
// X-RateLimit-Limit: 60
// X-RateLimit-Remaining: 45
// X-RateLimit-Reset: 1712345678 (unix timestamp)
// When exceeded: 429 Too Many Requests + Retry-After header
```

---

> 📖 Reference: [Laravel Docs — API Resources](https://laravel.com/docs/eloquent-resources)

*Related: [[10-laravel-framework]] | [[13-authentication-and-security]] | [[07-vue-js]] | [[22-vue-spas-and-inertia]]*
