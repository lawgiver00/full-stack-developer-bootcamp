# 01 — Internet Fundamentals

> **Phase:** 1 — Foundations | **Before this:** Nothing | **After this:** [[02-html-and-css]]

---

## What It Is

The internet is a global network of computers that communicate using standardized protocols. As a developer, you don't need to understand every layer of networking — but you need a solid mental model of how a request travels from a browser to a server and back. The key concepts are:

- **HTTP / HTTPS** — the protocol for transferring web data; HTTPS is the encrypted version
- **DNS (Domain Name System)** — the phonebook that translates `myapp.com` into an IP address
- **IP Addresses & Ports** — how computers find each other on a network
- **Request / Response cycle** — how a browser asks for a page and a server replies
- **Browsers** — how they parse HTML, run JavaScript, and render pages
- **Hosting** — where servers actually live (VPS, shared hosting, cloud)
- **Domain names** — how you register and point them at your server

---

## Why We Learn It

Every single thing you build lives on top of this. When a form doesn't submit, when an API call fails, when an image won't load — your first debugging step is always the network. Understanding HTTP status codes (`200 OK`, `301 Redirect`, `404 Not Found`, `500 Server Error`) alone will save you hours. When we deploy to AWS later, you'll configure DNS in Route 53, set up HTTPS certificates in ACM, and route traffic through CloudFront — none of that makes sense without this foundation.

---

## Resources

### 1. PHP for Beginners — How the Web Works (Laracasts · Free)
[![Laracasts — PHP for Beginners](images/lc-how-web-works.png)](https://laracasts.com/series/php-for-beginners-2023-edition)
Jeffrey Way opens the PHP for Beginners series with a clear walkthrough of the request/response cycle, HTTP methods, and how a browser talks to a server. Start here before writing a single line of PHP.

### 2. CS50 Web — HTTP, DNS, and How the Internet Works (YouTube · Free)
[![CS50 Web Programming](images/yt-cs50-web.png)](https://www.youtube.com/watch?v=EOLPUc6oo-w)
Harvard's CS50W lecture is where this material clicks for most people. David Malan explains HTTP, DNS, HTML, and browser rendering in sequence. Dense but worth every minute.

### 3. How the Internet Works in 5 Minutes (YouTube · Free)
[![How the Internet Works](images/yt-how-internet-works.png)](https://www.youtube.com/watch?v=7_LPdttKXPc)
A tight 5-minute visual explainer. Watch this first to get the mental model, then go deeper with the Laracasts and CS50 resources above.

---

## Real-Life / Project Examples

1. **Debugging an API call with DevTools** — open the browser Network tab, see a `422 Unprocessable Entity`. Knowing HTTP status codes means you immediately look at the response body for validation errors, not at the network. Watch: [Chrome DevTools Network Panel walkthrough](https://www.youtube.com/watch?v=e1gAyQuIFQo)

2. **Setting up AWS Route53 + CloudFront + ACM** — this is every internet fundamental working at once: DNS A record pointing to CloudFront, SSL cert from ACM, HTTPS termination. Reference: [Laravel Forge + AWS deployment walkthrough](https://laracasts.com/series/server-management-with-forge)

3. **CORS error when Vue calls a Laravel API** — the browser blocks a cross-origin request. You fix it in `config/cors.php`. Without knowing what CORS is, this error looks like magic. Read: [Cloudflare — What is CORS?](https://www.cloudflare.com/learning/access-management/what-is-cors/)

4. **HTTP status codes in Laravel** — `redirect()` returns 302, `redirect()->permanent()` returns 301. The choice affects Google's crawler. See how Laravel uses these: [Laravel Docs — HTTP Responses](https://laravel.com/docs/responses)

**Skill check:** Can you explain — step by step — what happens when you type `https://myapp.com` in a browser and press Enter?

---

---

## ✅ Knowledge Checklist

### ☐ Explain what happens step-by-step when you type `https://myapp.com` and press Enter

This is the single most important mental model in web development. Every request your app handles follows this exact path. When something breaks — a 502, a timeout, an SSL error — knowing the full sequence tells you exactly where to look. Interviewers ask this question; teams expect you to know it.

**End goal:** You can narrate the full sequence (DNS → TCP → TLS → HTTP → server → response → browser render) from memory, explain what could go wrong at each stage, and map each step to the AWS services we use (Route53, CloudFront/ACM, EC2/Nginx, PHP-FPM, RDS).

```mermaid
sequenceDiagram
    participant B as Browser
    participant DNS as Route53 (DNS)
    participant CF as CloudFront + ACM
    participant EC2 as EC2 / Nginx
    participant PHP as PHP-FPM / Laravel
    participant DB as MySQL (RDS)

    B->>DNS: Resolve "myapp.com"
    DNS-->>B: IP: 12.34.56.78 (CloudFront edge)

    B->>CF: GET https://myapp.com/posts
    Note over CF: TLS handshake (free ACM cert)

    CF->>EC2: Forward request (cache miss)
    EC2->>PHP: FastCGI pass to PHP-FPM

    PHP->>DB: SELECT * FROM posts WHERE published=1
    DB-->>PHP: Result rows

    PHP-->>EC2: 200 OK + HTML/JSON body
    EC2-->>CF: Response
    CF-->>B: 200 OK (cached at edge for next user)

    Note over B: Parse HTML → request linked assets
    B->>CF: GET /build/app.js
    CF-->>B: 200 OK (edge cache HIT — no origin hit)
```

---

### ☐ Describe the difference between HTTP and HTTPS

HTTP sends all data in plain text — anyone between your browser and the server can read it. HTTPS wraps HTTP in TLS (Transport Layer Security), encrypting the data so only the client and server can read it. HTTPS also verifies you're talking to the real server, not an impersonator. In 2026, every site uses HTTPS. We get free TLS certificates from AWS ACM for any domain in Route53.

**End goal:** You can explain what TLS provides (encryption + identity verification), what happens during the TLS handshake, why HTTP is unacceptable for any site that handles user data, and how ACM + CloudFront give us HTTPS for free.

```
HTTP:  Browser ——→ [GET /login?user=matt&pass=secret123] ——→ Server
                   ↑ Anyone on the network can read this

HTTPS: Browser ——→ [TLS handshake] ——→ [🔐 encrypted payload] ——→ Server
                                         ↑ Unreadable to network observers

The TLS handshake (simplified):
1. Browser: "I want to talk securely"
2. Server:  "Here's my SSL certificate (issued by ACM / Let's Encrypt)"
3. Browser: "Certificate valid ✓ — here's a session key"
4. Both:    All subsequent data encrypted with that session key
```

---

### ☐ Explain what DNS does and what an A record is

DNS (Domain Name System) translates human-readable domain names into IP addresses. Without it, you'd need to type `12.34.56.78` instead of `myapp.com`. An A record is the simplest DNS record: it maps a domain name directly to an IPv4 address. In our AWS stack, we create A records in Route53 that point `myapp.com` to our CloudFront distribution or EC2 instance.

**End goal:** You can create a hosted zone in Route53, add an A record pointing a domain to an IP or CloudFront, explain propagation delay, and know the difference between A records (IPv4), AAAA records (IPv6), CNAME records (alias to another domain), and TXT records (verification strings).

```
DNS Lookup chain for "myapp.com":
  Browser cache → OS cache → ISP resolver → Root nameservers
  → .com TLD nameservers → Route53 nameservers → Answer

Route53 records we create:
  myapp.com     A record  →  d1234abcd.cloudfront.net (Alias)
  www.myapp.com CNAME     →  myapp.com
  _verify.myapp TXT       →  "amazonses:abcd1234..."  (SES verification)
  mail.myapp    MX        →  inbound-smtp.us-east-1.amazonaws.com
```

---

### ☐ Name 5 HTTP status codes and what each means

HTTP status codes are how servers communicate what happened to a request. They're the language of debugging. When an API call fails, the status code is your first signal — it tells you whether to look at authentication, validation, server logs, or the client code. You'll see these codes dozens of times per day.

**End goal:** You see a status code and immediately know where to look. `401`? Check the token. `403`? Check the policy. `422`? Check the form validation. `500`? Check the server logs. `200`? It worked.

```mermaid
graph TD
    Request[Incoming API Request] --> Auth{Authenticated?}
    Auth -->|No / bad token| R401[401 Unauthorized]
    Auth -->|Yes| Authz{Authorized?}
    Authz -->|No / wrong role| R403[403 Forbidden]
    Authz -->|Yes| Validate{Valid data?}
    Validate -->|No| R422[422 Unprocessable Entity]
    Validate -->|Yes| Action{What action?}
    Action -->|Read| R200[200 OK + data]
    Action -->|Create| R201[201 Created]
    Action -->|Delete| R204[204 No Content]
    Action -->|Server crash| R500[500 Internal Server Error]
    Action -->|Redirect| R301[301 Moved Permanently]

    style R401 fill:#fca5a5
    style R403 fill:#fca5a5
    style R422 fill:#fcd34d
    style R200 fill:#86efac
    style R201 fill:#86efac
    style R204 fill:#86efac
    style R500 fill:#f87171
    style R301 fill:#93c5fd
```

---

### ☐ Explain the difference between GET, POST, PUT, PATCH, and DELETE

HTTP methods describe the *intent* of a request. GET retrieves data and should never change anything. POST creates a new resource. PUT replaces an entire resource. PATCH updates part of it. DELETE removes it. Laravel's `Route::apiResource()` maps all five to controller methods automatically. Getting this right is the foundation of a well-designed REST API.

**End goal:** You design API routes using the correct method for each operation without thinking about it. You know which methods are idempotent (calling them multiple times produces the same result) and why that matters.

```
Method    Idempotent?  Laravel Route               Action
GET       ✓            Route::get('/posts')         index / show
POST      ✗            Route::post('/posts')        store (create)
PUT       ✓            Route::put('/posts/{id}')    update (replace all fields)
PATCH     ✓            Route::patch('/posts/{id}')  update (partial)
DELETE    ✓            Route::delete('/posts/{id}') destroy

Idempotent = calling it 10 times = same result as calling it once
POST is NOT idempotent — 10 calls = 10 new records created
```

---

### ☐ Describe what a browser does after it receives an HTML response

Receiving the HTML is just the beginning. The browser parses it into a DOM tree, discovers linked resources (CSS, JS, images), fires additional requests for each, builds the CSSOM from stylesheets, executes JavaScript, and finally renders pixels on screen. This is the "critical rendering path." Understanding it tells you why a 100KB CSS file can block rendering, why you put `<script>` tags at the bottom of `<body>`, and why Vue components mount *after* the initial HTML render.

**End goal:** You understand why page performance matters, what "blocking resources" are, and why Vite's asset hashing + CloudFront caching means your JS/CSS loads from an edge server near the user in milliseconds on every subsequent visit.

```
HTML arrives → Browser starts parsing
  ↓
Encounters <link rel="stylesheet" href="/build/app.css">
  → Fires request for app.css (blocks rendering until received)
  ↓
Encounters <script src="/build/app.js">
  → Fires request for app.js (if no defer/async, blocks HTML parsing)
  ↓
HTML fully parsed → DOM tree complete
  ↓
CSS applied → CSSOM built → Combined into Render Tree
  ↓
Layout (calculate positions) → Paint (draw pixels) → Composite
  ↓
JavaScript runs → Vue mounts → Components render → App interactive

With Vite + CloudFront:
  app.css?v=abc123 → CloudFront edge cache HIT → < 10ms
  app.js?v=abc123  → CloudFront edge cache HIT → < 10ms
```

---

### ☐ Explain what CORS is and when the browser enforces it

CORS (Cross-Origin Resource Sharing) is a browser security policy. When your Vue SPA (running on `myapp.com`) makes an Axios request to your Laravel API (running on `api.myapp.com` or `localhost:8000`), the browser first sends a preflight OPTIONS request asking the API: "do you allow requests from myapp.com?" If the API doesn't respond with the right CORS headers, the browser blocks the response — even if the API returned 200 OK. This is the most confusing error beginners hit when building SPAs.

**End goal:** When you see a CORS error in the browser console, you immediately know to check `config/cors.php` in Laravel (or the `Cors` middleware config), not the JavaScript. You understand that CORS is enforced by the browser, not the server.

```
CORS error scenario:
  Vue app at: http://localhost:5173
  API at:     http://localhost:8000/api/posts

  Browser: OPTIONS http://localhost:8000/api/posts
           Origin: http://localhost:5173

  API responds without CORS headers → Browser blocks the response
  ❌ Console: "Access-Control-Allow-Origin header missing"

Fix in Laravel (config/cors.php):
  'allowed_origins' => ['http://localhost:5173', 'https://myapp.com'],
  'allowed_methods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  'allowed_headers' => ['Content-Type', 'Authorization', 'X-Requested-With'],
```

---

### ☐ Describe what a CDN does and why we use CloudFront in front of S3

A CDN (Content Delivery Network) is a globally distributed network of servers that cache your static files (JS, CSS, images) close to your users. Without a CDN, every user's browser downloads your assets from your single origin server (EC2 or S3), regardless of how far away they are. CloudFront has 400+ edge locations worldwide — a user in Tokyo gets assets from Tokyo, not from your EC2 in us-east-1.

**End goal:** You understand why we put CloudFront in front of both our EC2 instance (for the app) and S3 (for user uploads), how cache invalidation works, and why Vite's content-hashed filenames (`app.abc123.js`) let CloudFront cache assets forever without serving stale files.

```
Without CDN:
  User in Tokyo → Atlantic Ocean → EC2 in us-east-1 → 250ms latency
  User in London → EC2 in us-east-1 → 120ms latency

With CloudFront:
  User in Tokyo  → CloudFront Tokyo edge  → cache HIT  → 8ms
  User in London → CloudFront London edge → cache HIT  → 5ms
  First request  → CloudFront → origin EC2 → cache MISS → 250ms (once)

Cache invalidation:
  Old: /build/app.js (cached at edge for 1 year)
  Deploy: /build/app.abc123.js (new hash = new URL = no stale cache)
  → Vite handles this automatically with content hashing
```

> 📖 Reference: [MDN — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
