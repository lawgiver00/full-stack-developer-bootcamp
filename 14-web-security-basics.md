# 14 — Web Security Basics

> **Phase:** 4 — Security & Auth | **Before this:** [[13-authentication-and-security]] | **After this:** [[15-testing]]

---

## What It Is

Web security is the practice of defending your application from attackers who want to steal data, impersonate users, execute unauthorized code, or take down your service. You don't need to be a security expert, but you need to know the most common attacks and how to defend against them.

**The OWASP Top 10** is the industry standard list of the most critical web application security risks. The ones most relevant to LAMP developers:

**1. Injection (SQL Injection)**
An attacker inserts malicious SQL into an input field to manipulate your database query.
- **Fix:** Use parameterized queries or an ORM. Eloquent's query builder parameterizes all inputs automatically. Never interpolate user input directly into SQL.

**2. Cross-Site Scripting (XSS)**
An attacker injects malicious JavaScript into a page that gets executed by other users' browsers.
- **Fix:** Escape output. Blade's `{{ $var }}` escapes by default. `{!! $var !!}` renders raw HTML — only use it with trusted, sanitized content.

**3. Cross-Site Request Forgery (CSRF)**
An attacker tricks a logged-in user into submitting a form to your app from a malicious third-party site.
- **Fix:** CSRF tokens. Laravel adds CSRF middleware to all web routes automatically. Blade's `@csrf` directive inserts a hidden token in forms. Sanctum handles this for SPAs via cookie-based CSRF tokens.

**4. Broken Authentication**
Weak session management, predictable tokens, missing rate limiting on login attempts.
- **Fix:** Use Laravel's built-in auth system, rate-limit login routes, use HTTPS, and set proper cookie flags.

**5. Sensitive Data Exposure**
Storing or transmitting sensitive data (passwords, credit cards, PII) without proper encryption.
- **Fix:** Always use HTTPS. Hash passwords (never encrypt). Don't log sensitive data. Use `.env` for secrets — never hardcode them.

**Other important concepts:**
- **HTTPS / TLS** — encrypts data in transit; mandatory for any production app
- **CORS (Cross-Origin Resource Sharing)** — controls which domains can call your API from a browser; configured in Laravel with the `cors` middleware
- **Security headers** — `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`; set these in your server config or middleware
- **Environment variables** — secrets like `APP_KEY`, `DB_PASSWORD`, and API keys live in `.env` and are never committed to Git

---

## Why We Learn It

Security bugs in production mean real user data is at risk. A SQL injection in a poorly-written query can expose your entire database. An XSS vulnerability can let an attacker steal session tokens and impersonate every logged-in user. A committed `.env` file with your AWS credentials can result in a massive cloud bill from someone mining Bitcoin on your account.

Laravel protects you against many of these by default — but only if you know when you're opting out of those protections (like using `{!! !!}` or raw `DB::statement()`).

---

## Resources

### 1. OWASP Top 10 Explained (YouTube · Free)
[![YouTube — OWASP Top 10](images/yt-owasp-top10.png)](https://www.youtube.com/watch?v=8IFkdS4-oU0)
Simply Explained's 14-minute breakdown of the OWASP Top 10 in plain English. Watch this first, then read the actual OWASP documentation for each vulnerability relevant to your stack.

### 2. Web Security Academy — PortSwigger (YouTube + Free Labs)
[![YouTube — PortSwigger SQL Injection](images/yt-portswigger-sqli.png)](https://www.youtube.com/watch?v=1nJgupaUPEQ)
PortSwigger's free Web Security Academy has hands-on labs for SQL injection, XSS, CSRF, and auth flaws. The YouTube series walks through the labs. This is the best security education available for free.

### 3. Laravel From Scratch — Security sections (Laracasts · Subscription)
[![Laracasts — Laravel Security](images/lc-laravel-security.png)](https://laracasts.com/series/laravel-from-scratch-2026)
The From Scratch series covers CSRF protection in Blade, XSS escaping with `{{ }}`, middleware, HTTPS configuration, and `.env` management in a Laravel production context.

---

## Real-Life / Project Examples

1. **CSRF protection in a Laravel form** — you add `@csrf` inside every Blade form. Without it, submitting the form returns a 419 error because Laravel rejects requests without a valid CSRF token. This is the defense working as designed.

2. **Resisting XSS in a forum** — a user submits a reply containing `<script>alert('hacked')</script>`. Blade's `{{ $reply->body }}` escapes it to `&lt;script&gt;...` so it renders as visible text, not executable JS. The built-in protection working.

3. **CORS configuration for the Vue SPA** — your Vue app is served from `app.mysite.com` and calls `api.mysite.com`. Without CORS headers on the API, the browser blocks the request. Laravel's `config/cors.php` lists `app.mysite.com` as an allowed origin.

4. **`.env` secret management on AWS** — instead of hardcoding database credentials in `config/database.php`, you store them in AWS Secrets Manager or as EC2 environment variables, and your `.env` references them. The credentials are never in your Git history.

5. **Rate limiting login attempts** — `Route::middleware('throttle:5,1')->group(...)` limits login attempts to 5 per minute. After that, the user is blocked for a minute. This defeats brute-force password attacks without requiring a CAPTCHA.

**Skill check:** Review a Blade template that uses `{!! $post->body !!}` to render user-submitted content. What is the vulnerability? How would you fix it? What if the body genuinely needs to support some HTML formatting?

---

---

## ✅ Knowledge Checklist

### ☐ Name and explain 5 OWASP Top 10 vulnerabilities

The OWASP Top 10 lists the most critical web application security risks. Injection (SQL injection, command injection) executes malicious code in your database or system. XSS (Cross-Site Scripting) injects malicious JavaScript. CSRF tricks authenticated users into unwanted actions. Broken authentication allows attackers to impersonate users. Sensitive data exposure leaks passwords or payment info. Understanding these five categories protects against 80% of real attacks.

**End goal:** You can name and briefly describe each vulnerability, identify which one a code snippet is vulnerable to, and explain the fix.

```mermaid
graph TD
    A["OWASP Top 10 Vulnerabilities"]
    A --> B["1. Injection<br/>(SQL, Command, etc.)"]
    A --> C["2. Broken Authentication<br/>(Weak sessions, predictable tokens)"]
    A --> D["3. Sensitive Data Exposure<br/>(Unencrypted transmission, plaintext storage)"]
    A --> E["4. XML External Entities<br/>(XXE, mostly legacy)"]
    A --> F["5. Cross-Site Scripting XSS<br/>(Injected malicious JavaScript)"]
    A --> G["6. Broken Access Control<br/>(Missing authorization checks)"]
    A --> H["7. Security Misconfiguration<br/>(Debug mode on, outdated libraries)"]
    A --> I["8. Insecure Deserialization<br/>(Executing untrusted code)"]
    A --> J["9. Using Components with Known Vulnerabilities"]
    A --> K["10. Cross-Site Request Forgery CSRF<br/>(Forged form submissions)"]
```

---

### ☐ Explain SQL injection and show how Laravel's query builder prevents it

SQL injection happens when an attacker inserts malicious SQL syntax into an input field, and your code directly interpolates it into a query. If a user enters `5' OR '1'='1`, that becomes part of the SQL and changes the query's logic. Parameterized queries separate the SQL structure from the data: the database engine knows not to interpret data as SQL syntax. Laravel's query builder does this automatically.

**End goal:** You understand why string interpolation in raw SQL is dangerous, and you always use the query builder or parameterized queries.

```php
// ❌ VULNERABLE — SQL injection possible
$userId = request('id');
$posts = DB::select("SELECT * FROM posts WHERE user_id = " . $userId);
// If user enters: 5' OR '1'='1
// Query becomes: SELECT * FROM posts WHERE user_id = 5' OR '1'='1
// Returns ALL posts, not just user 5's posts

// ✅ SAFE — query builder parameterizes automatically
$userId = request('id');
$posts = Post::where('user_id', $userId)->get();
// Laravel converts to: SELECT * FROM posts WHERE user_id = ?
// The value is sent separately, never interpolated into SQL

// ✅ SAFE — raw query with bindings
$posts = DB::select('SELECT * FROM posts WHERE user_id = ?', [$userId]);
// The ? is a placeholder; $userId is never part of the SQL text
```

---

### ☐ Explain XSS and show the difference between `{{ $var }}` and `{!! $var !!}` in Blade

Cross-Site Scripting (XSS) occurs when an attacker injects malicious JavaScript into your page. If you render user input as raw HTML, a user can submit `<script>alert('hacked')</script>` and it executes on other users' browsers. Blade's `{{ $var }}` automatically HTML-escapes (turns `<script>` into `&lt;script&gt;`), rendering it as visible text. `{!! $var !!}` renders raw HTML, which is dangerous unless the content is trusted.

**End goal:** You use `{{ }}` for all user input, and you only use `{!! !!}` for trusted, sanitized content (or not at all).

```blade
{{-- ✅ SAFE — {{ }} auto-escapes HTML --}}
<p>{{ $post->title }}</p>
{{-- If $post->title is: <script>alert('XSS')</script> --}}
{{-- Renders as: &lt;script&gt;alert('XSS')&lt;/script&gt; --}}
{{-- Displays as: <script>alert('XSS')</script> (visible text) --}}

{{-- ❌ DANGEROUS — {!! !!} renders raw HTML --}}
<p>{!! $post->body !!}</p>
{{-- If $post->body is: <script>alert('XSS')</script> --}}
{{-- Executes immediately in the browser --}}

{{-- ✅ If you need HTML but it's user-generated, sanitize first --}}
<p>{!! strip_tags($post->body, '<p><b><i><a>') !!}</p>
{{-- Allows only specific safe tags; removes <script>, <img>, etc. --}}
```

---

### ☐ Explain CSRF and explain what `@csrf` does in a Blade form

Cross-Site Request Forgery (CSRF) tricks an authenticated user into unwittingly submitting a form on a malicious website that targets your app. If you visit `evil.com` while logged into your banking app, and `evil.com` contains a hidden form that transfers money, your browser auto-includes your bank's session cookie, and the request succeeds. CSRF tokens prevent this: you embed a unique, unguessable token in every form, and the server rejects requests without a matching token.

**End goal:** You add `@csrf` to every Blade form that modifies data, and you understand why it protects authenticated users.

```blade
{{-- ✅ SAFE — includes CSRF token --}}
<form method="POST" action="/posts">
    @csrf
    @method('POST')
    <input type="text" name="title">
    <button type="submit">Create Post</button>
</form>
{{-- @csrf generates: <input type="hidden" name="_token" value="abc123xyz..."> --}}

{{-- ❌ VULNERABLE — no CSRF token --}}
<form method="POST" action="/posts">
    <input type="text" name="title">
    <button type="submit">Create Post</button>
</form>
{{-- Without the token, Laravel returns 419 Unprocessable Entity --}}
```

```php
// Laravel middleware automatically validates the token
// routes/web.php (VerifyCsrfToken middleware applied by default)
Route::post('/posts', [PostController::class, 'store']);

// If request has no _token, or _token doesn't match session:
// Laravel throws TokenMismatchException → 419 error
```

---

### ☐ Explain the difference between hashing and encryption, and why passwords are hashed

Encryption is reversible: you encrypt data with a key, and decrypt it to get the original back. You can access the plaintext. Hashing is one-way: you hash data, and you can never recover the original. Passwords must be hashed (not encrypted) because you never need to recover them — you only need to verify that a submitted password hashes to the same value as the stored hash.

**End goal:** You understand that password databases must contain hashes, not encrypted passwords, and you can explain why "encrypted passwords" are actually a security anti-pattern.

```php
// ❌ WRONG — encryption (reversible)
// If someone steals your database and the encryption key, they recover plaintext passwords
$password = encrypt('secret123');  // Decrypt if key is compromised

// ✅ CORRECT — hashing (one-way)
$hashedPassword = Hash::make('secret123');  // bcrypt or Argon2
// Even if attacker steals the database, passwords are not recoverable
// To verify: Hash::check('secret123', $hashedPassword) → true

// Difference:
// Encryption: plaintext ←→ ciphertext (key unlocks both directions)
// Hashing: plaintext → hash (one-way only; no decryption possible)
```

---

### ☐ Explain what CORS is and configure it in `config/cors.php`

CORS (Cross-Origin Resource Sharing) is a browser security feature that blocks JavaScript running on one domain from making requests to another domain. If your Vue SPA is on `app.mysite.com` and your API is on `api.mysite.com`, the browser blocks the request unless the API responds with CORS headers allowing that origin. Configuring CORS in Laravel explicitly lists which domains can call your API.

**End goal:** You understand why CORS blocks cross-origin requests, and you can configure `config/cors.php` to allow your frontend domain.

```php
// config/cors.php
'allowed_origins' => [
    'app.mysite.com',
    'localhost:5173',  // Local Vue dev server
],
'allowed_methods' => ['*'],  // GET, POST, PUT, DELETE
'allowed_headers' => ['*'],  // Any header
'exposed_headers' => [],
'max_age' => 86400,  // Cache preflight for 24 hours

// Without this, a request from app.mysite.com to api.mysite.com gets:
// Response: "Access-Control-Allow-Origin: Not in the allowed list"
// Browser: "Cross-Origin Request Blocked"

// With this, the browser includes the header and allows the request
```

---

### ☐ Check your deployed app with securityheaders.com

`securityheaders.com` is a free tool that scans your production site and checks for security headers. It verifies that your app sends headers like `X-Frame-Options` (prevents clickjacking), `X-Content-Type-Options` (prevents MIME-type sniffing), `Content-Security-Policy` (prevents XSS), and others. Running this check regularly catches missing security configurations.

**End goal:** You can visit securityheaders.com, scan your production URL, understand the results, and add missing headers via middleware or server config.

```php
// Add security headers in Laravel via middleware:
// app/Http/Middleware/SecurityHeaders.php

public function handle($request, Closure $next)
{
    return $next($request)
        ->header('X-Frame-Options', 'DENY')  // Prevent clickjacking
        ->header('X-Content-Type-Options', 'nosniff')  // Prevent MIME sniffing
        ->header('X-XSS-Protection', '1; mode=block')  // XSS filter
        ->header('Strict-Transport-Security', 'max-age=31536000')  // Force HTTPS
        ->header('Content-Security-Policy', "default-src 'self'");  // Restrict scripts
}

// Or in nginx:
// add_header X-Frame-Options "DENY";
// add_header X-Content-Type-Options "nosniff";
```

---

### ☐ Ensure `.env` is in `.gitignore` and never committed

`.env` contains secrets like database passwords, API keys, AWS credentials, and encryption keys. If `.env` is committed to Git (especially a public repo), those secrets are exposed forever in the Git history. Even deleting the file later doesn't remove it from past commits. Configure `.gitignore` to exclude `.env`, and commit `.env.example` as a template instead.

**End goal:** You can verify that `.env` is in `.gitignore`, and you understand why committing it is a critical security failure.

```bash
# .gitignore
.env
.env.local
.env.*.local

# .env.example — commit this as a template
APP_NAME=MyApp
APP_KEY=  # Users generate their own
DB_PASSWORD=  # Users fill this in locally
AWS_SECRET_ACCESS_KEY=

# After cloning:
cp .env.example .env
# User fills in real values for their environment
```

```bash
# Check if .env is tracked (❌ if it shows .env):
git ls-files | grep .env

# Remove from Git history if accidentally committed:
git rm --cached .env
git commit -m "Remove .env from version control"
```

---

> 📖 Reference: [OWASP Top 10](https://owasp.org/www-project-top-ten/)

*Related: [[13-authentication-and-security]] | [[01-internet-fundamentals]] | [[18-aws-deployment]] | [[10-laravel-framework]]*
