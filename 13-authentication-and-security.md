# 13 — Authentication & Security

> **Phase:** 4 — Security & Auth | **Before this:** [[12-restful-apis]] | **After this:** [[14-web-security-basics]]

---

## What It Is

**Authentication** answers: *who are you?* (proving identity)
**Authorization** answers: *what are you allowed to do?* (enforcing permissions)

These are two distinct concerns that beginners often conflate.

**Authentication approaches:**

- **Session-based auth** — server creates a session after login, stores session ID in a cookie; traditional web app approach; what Laravel's default `Auth` system uses
- **Token-based auth (JWT / Sanctum)** — server issues a token on login, client sends it with every request in an `Authorization: Bearer <token>` header; standard for SPAs and mobile apps
- **OAuth 2.0** — delegated authorization ("Login with Google"); you don't handle the password, you trust a third party to verify identity and issue tokens
- **Sanctum** — Laravel's own lightweight auth for SPAs and simple API tokens
- **Passport** — Laravel's full OAuth 2.0 server implementation

**Authorization in Laravel:**
- **Gates** — simple closure-based authorization checks: `Gate::allows('update-post', $post)`
- **Policies** — dedicated classes that group authorization logic for a model: `PostPolicy@update`
- **Roles and permissions** — often implemented with the `spatie/laravel-permission` package

**Password security concepts:**
- Hashing vs encryption — passwords must be hashed (bcrypt, Argon2), never encrypted and stored
- `Hash::make()` and `Hash::check()` — Laravel's API for bcrypt/Argon2
- Never store plaintext passwords — ever

---

## Why We Learn It

Every app that has users has authentication. Every app with users has things those users should and shouldn't be able to do. Getting this wrong isn't just a bug — it's a security breach. A user who can access another user's private data, or an admin action exposed without permission checks, are real vulnerabilities that destroy user trust and can have legal consequences.

For the Vue SPA pattern, understanding how Sanctum issues tokens (vs session cookies for web routes) determines how you configure both your Laravel backend and your Vue Axios instance.

---

## Resources

### 1. Laravel, Vue and SPAs — Sanctum Auth (Laracasts · Subscription)
[![Laracasts — Vue SPAs Auth](images/lc-vue-spas-auth.png)](https://laracasts.com/series/laravel-vue-and-spas)
Jeffrey Way implements Sanctum token authentication end-to-end: login endpoint, token issuance, Vue storing the token, Axios sending it on every request, and protecting routes with `auth:sanctum` middleware.

### 2. Laravel Sanctum Authentication Tutorial (YouTube · Free)
[![YouTube — Sanctum Tutorial](images/yt-laravelsanctum.png)](https://www.youtube.com/watch?v=TzAJfjCn7Ks)
Traversy Media's 1h 20m walkthrough of Sanctum SPA auth with Postman testing. Covers the full flow from installation to protected endpoint.

### 3. Laravel & Vue JS — Auth & Security (Udemy · Subscription)
[![Udemy — Laravel Vue Security](images/ud-laravel-security.png)](https://www.udemy.com/course/laravel-vue-fullstack/)
The auth and security chapters of the full-stack course cover JWT vs Sanctum tokens, OAuth patterns, and role-based access control in a production context.

---

## Real-Life / Project Examples

1. **Vue SPA + Sanctum authentication** — user logs in via `POST /api/login`. Laravel issues a Sanctum API token. Vue stores the token (in memory or a secure cookie), then sends it with every request via `Authorization: Bearer` header. Protected routes return `401` if the token is missing or invalid. This is the pattern in the Laracasts SPA series.

2. **Policies on the forum** — in the forum project, only the thread's author can delete it. `ThreadPolicy@delete` checks `$user->id === $thread->user_id`. The controller calls `$this->authorize('delete', $thread)`. If the policy fails, Laravel automatically returns a 403 with no additional controller code.

3. **Role-based admin panel** — using `spatie/laravel-permission`, users are assigned roles like `admin` or `moderator`. Middleware like `role:admin` protects admin routes. The Blade template shows or hides UI elements based on `@can('manage-users')`.

4. **Password reset flow** — Laravel's built-in password reset uses signed URLs, time-limited tokens stored in the database, and bcrypt hashing. Understanding this flow (Breeze generates it) teaches you how to design secure token-based workflows yourself.

5. **OAuth with Google (Socialite)** — user clicks "Login with Google". `laravel/socialite` redirects to Google's OAuth endpoint, Google redirects back with a code, Socialite exchanges it for the user's profile, you find or create the user in your DB and log them in. No password involved.

**Skill check:** Describe (in plain English) the full login-to-protected-endpoint flow for a Vue SPA using Sanctum API tokens. What does each HTTP request contain? What does Laravel check at each step?

---

---

## ✅ Knowledge Checklist

### ☐ Explain the difference between authentication and authorization

Authentication answers "who are you?" — you prove your identity with a password, token, or third-party verification. Authorization answers "what are you allowed to do?" — once we know who you are, we check if you have permission for that action. Many breaches happen because developers confuse these two, allowing authenticated users to access resources they shouldn't.

**End goal:** You understand that a user can be authenticated (we know who they are) but not authorized (they can't edit that post), and you can describe why both are essential.

```mermaid
sequenceDiagram
    participant User
    participant Backend

    User->>Backend: POST /login (email + password)
    Backend-->>User: 200 OK + token (Authentication successful)

    User->>Backend: GET /posts/5 (with token)
    Backend-->>User: 200 OK (You're authenticated, authorized to read)

    User->>Backend: DELETE /posts/5 (with token)
    Backend-->>User: 403 Forbidden (You're authenticated, but not authorized)
```

---

### ☐ Explain the difference between session-based auth and token-based auth

Session-based auth stores state on the server: after login, the server creates a session and sends a session ID in a cookie. The browser automatically includes this cookie on every request. Token-based auth (JWT, Sanctum) sends a token instead: the server doesn't store it, the client includes it in every request header. SPAs and mobile apps use tokens because cookies don't work cross-domain, but traditional server-rendered apps use sessions.

**End goal:** You understand why a Vue SPA uses Sanctum tokens instead of session cookies, and what the cookie header vs Authorization header means.

```php
// Session-based (traditional web apps):
// Server: create session, send Set-Cookie header
// Browser: auto-includes Cookie header on every request
// Server: looks up session data in memory/database

// Token-based (SPAs, APIs):
// Server: issue token (no storage needed)
// Client: store token (memory, localStorage, secure cookie)
// Client: send "Authorization: Bearer <token>" header
// Server: validate token signature, extract claims

// Sanctum in a Vue SPA:
// POST /api/login → receive token
// Store in Pinia: this.token = data.token
// Set header: axios.defaults.headers.common['Authorization'] = `Bearer ${token}`
// Every request includes the token automatically
```

---

### ☐ Configure Sanctum for SPA token authentication

Sanctum is Laravel's lightweight authentication for SPAs and simple APIs. It validates tokens (which are database records), not JWT signatures. Configuration is minimal: install the package, add `HasApiTokens` trait to User, and protect routes with `auth:sanctum` middleware. The login endpoint issues a token via `createToken()`, and the Vue app stores and sends it.

**End goal:** You can set up a fresh Laravel app with Sanctum, write a login endpoint that issues tokens, and protect routes with `auth:sanctum` middleware.

```php
// app/Models/User.php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens;
}

// routes/api.php — login endpoint
Route::post('/login', function (Request $request) {
    $user = User::where('email', $request->email)->first();
    if (! $user || ! Hash::check($request->password, $user->password)) {
        return response()->json(['message' => 'Invalid credentials'], 401);
    }

    $token = $user->createToken('api-token')->plainTextToken;
    return response()->json(['token' => $token, 'user' => $user]);
});

// Protected routes
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('posts', PostController::class);
});
```

---

### ☐ Write a Gate and a Policy for a model

Gates and Policies are two ways to define authorization rules. Gates are simple closures (good for global checks like "is admin?"). Policies are classes tied to models (good for resource-level checks like "does this user own this post?"). Policies are cleaner and more organized, especially for complex rules.

**End goal:** You can write both a Gate (for checking a role) and a Policy (for checking ownership of a resource), and use them in controllers with `$this->authorize()`.

```php
// app/Providers/AuthServiceProvider.php — Gate (global authorization)
Gate::define('is-moderator', function (User $user) {
    return $user->role === 'moderator';
});

// app/Policies/PostPolicy.php — Policy (resource-level authorization)
class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;  // Only owner can update
    }
}

// In a controller:
$this->authorize('update', $post);  // Calls PostPolicy@update
if (Gate::allows('is-moderator')) { ... }  // Calls the Gate closure
```

---

### ☐ Use `$this->authorize()` in a controller and explain what it does on failure

`$this->authorize('action', $model)` checks if the authenticated user is allowed to perform that action on the model. If the policy method returns false, Laravel throws `AuthorizationException`, which returns a 403 Forbidden response. If the user is not authenticated, it returns 401. This single line replaces manual `if` checks.

**End goal:** You can call `$this->authorize()` in any controller method and trust that it will throw a 403 if the user isn't allowed.

```php
// PostController@update
public function update(Request $request, Post $post)
{
    $this->authorize('update', $post);  // Throws 403 if user doesn't own post

    $post->update($request->validated());
    return new PostResource($post);
}

// Behind the scenes:
// 1. Calls PostPolicy@update($authenticatedUser, $post)
// 2. If it returns false, throws AuthorizationException
// 3. Laravel catches it and returns HTTP 403 Forbidden
// 4. If authorized, continues normally
```

---

### ☐ Implement role-based access using `spatie/laravel-permission`

`spatie/laravel-permission` attaches roles and permissions to users. A user can have role "admin", which grants permissions like "manage-users" or "delete-posts". This is cleaner than hardcoding role checks in policies. You define the relationships once in a seeder, then check permissions anywhere with `$user->can('manage-users')` or `@can('manage-users')` in Blade.

**End goal:** You can create roles and permissions in a seeder, assign them to users, and check them in controllers and Blade templates.

```php
// database/seeders/RoleAndPermissionSeeder.php
use Spatie\Permission\Models\Role, Permission;

$adminRole = Role::create(['name' => 'admin']);
$moderatorRole = Role::create(['name' => 'moderator']);

$manageUsersPermission = Permission::create(['name' => 'manage-users']);
$deletePostsPermission = Permission::create(['name' => 'delete-posts']);

$adminRole->givePermissionTo([$manageUsersPermission, $deletePostsPermission]);
$moderatorRole->givePermissionTo($deletePostsPermission);

// Assign to user:
$user->assignRole('admin');

// Check in controller:
if ($user->can('manage-users')) { ... }

// Check in Blade:
@can('manage-users')
    <a href="/admin/users">Manage Users</a>
@endcan
```

---

### ☐ Explain how `bcrypt` works and why you can't "decrypt" a password

Bcrypt is a one-way hashing algorithm: you put a password in, you get a hash back. You can never reverse the hash to get the original password. To verify a login, you hash the submitted password and compare it to the stored hash — if they match, the password was correct. This means even if someone steals your database, they can't recover the original passwords.

**End goal:** You understand that password hashes are one-way, and you use `Hash::check()` to verify logins instead of comparing plaintext.

```php
// Storing a password:
$user->password = Hash::make('secret123');  // Generates a unique hash every time
// $user->password might be: $2y$10$abc...xyz (60 characters, always different)

// Verifying a password:
if (Hash::check('secret123', $user->password)) {
    // Password is correct
}

// Why bcrypt is secure:
// 1. One-way: no "decrypt" function exists
// 2. Salted: each hash is unique (even for same password)
// 3. Slow: intentionally takes 100ms+ to compute (defeats brute-force)
// 4. Adaptive: can increase cost factor as computers get faster
```

---

### ☐ Protect a route group with `auth:sanctum` middleware

`auth:sanctum` middleware checks that every request includes a valid Sanctum token. If the token is missing or invalid, Laravel returns a 401 Unauthorized response with JSON. This is the gatekeeper for all protected API endpoints. Any route without this middleware is public.

**End goal:** You can wrap any set of routes with `auth:sanctum` middleware and know they're protected from unauthenticated access.

```php
// routes/api.php
Route::post('/login', LoginController::class);  // Public

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('posts', PostController::class);  // Protected
    Route::post('/logout', LogoutController::class);     // Protected
    Route::delete('/account', DestroyAccountController::class);  // Protected
});

// Unprotected request:
GET /api/login → 200 OK (always allowed)

// Protected request WITHOUT token:
GET /api/posts → 401 Unauthorized

// Protected request WITH valid token:
GET /api/posts (Authorization: Bearer token123) → 200 OK
```

---

> 📖 Reference: [Laravel Docs — Authorization](https://laravel.com/docs/authorization)

*Related: [[12-restful-apis]] | [[14-web-security-basics]] | [[10-laravel-framework]] | [[22-vue-spas-and-inertia]]*
