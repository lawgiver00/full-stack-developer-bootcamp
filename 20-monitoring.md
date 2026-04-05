# 20 — Monitoring

> **Phase:** 6 — Infrastructure & Deployment | **Before this:** [[19-ci-cd]] | **After this:** [[21-advanced-laravel]]
> **Roadmap node:** Monit → Checkpoint — Monitoring

---

## What It Is

Monitoring is how you know your application is working correctly in production — and how you find out it's not before your users do.

**Layers of monitoring:**

**Process/Server monitoring (Monit)**
Monit is a lightweight process supervision daemon. It watches services (Nginx, PHP-FPM, MySQL) and can automatically restart them if they crash, alert you if CPU/memory spikes, and send email notifications. It's the "keep the lights on" layer.

```bash
# Example Monit config for PHP-FPM
check process php-fpm with pidfile /run/php/php8.3-fpm.pid
  start program = "/bin/systemctl start php8.3-fpm"
  stop program  = "/bin/systemctl stop php8.3-fpm"
  if failed host localhost port 9000 then restart
  if 5 restarts within 5 cycles then alert
```

**Application monitoring (Laravel Telescope)**
Telescope is a debug assistant for Laravel. It records requests, exceptions, database queries, queue jobs, mail, notifications, cache operations, and more. Invaluable in development and staging. Be careful with it in production (it stores a lot of data).

**Error tracking (Sentry / Flare)**
External services that capture exceptions from your application, group them, track frequency, and alert you by email or Slack. Flare is built specifically for Laravel. When a production 500 error happens, Sentry shows you the full stack trace, request data, and user context — not just "something went wrong."

**Uptime monitoring**
Services like UptimeRobot (free tier available) ping your URL every 5 minutes and notify you if it stops responding. Basic but essential.

**AWS CloudWatch**
AWS's built-in monitoring for EC2 CPU, RDS connections, S3 storage, and more. You can set alarms that trigger when metrics exceed thresholds (e.g., EC2 CPU above 80% for 5 minutes).

---

## Why We Learn It

"It works on my machine" is not a monitoring strategy. Production fails in ways you never anticipated — a queue worker silently dies and jobs pile up, a database connection pool gets exhausted, a third-party API starts timing out. Without monitoring, you find out when users complain. With monitoring, you find out first.

Monit is specifically listed on the roadmap.sh/full-stack chart as a key topic because process supervision is foundational — if Nginx dies and Monit restarts it in 2 seconds, users experience a blip; without Monit, the site is down until someone notices.

---

## Resources

### 1. Laravel Queues in Action — Horizon monitoring (Laracasts · Subscription)
[![Laracasts — Queues Monitoring](images/lc-queues-monitoring.png)](https://laracasts.com/series/laravel-queues-in-action)
The Horizon chapters of this series show the full monitoring dashboard: queue throughput, failed jobs, worker status, and job retry patterns. The most practical monitoring resource for the Laravel ecosystem.

### 2. Laravel Telescope — Complete Guide (YouTube · Free)
[![YouTube — Laravel Telescope](images/yt-laravel-telescope.png)](https://www.youtube.com/watch?v=SR-Z3qCmRcg)
Laravel Daily's 30-minute walkthrough of Telescope setup, configuration, and use. Covers requests, exceptions, queries, jobs, and cache operations panels. Essential for debugging in development and staging.

### 3. AWS CloudWatch Tutorial for Beginners (YouTube · Free)
[![YouTube — AWS CloudWatch](images/yt-aws-cloudwatch.png)](https://www.youtube.com/watch?v=a4dhoTQCyRA)
TechWorld with Nana's 20-minute introduction to CloudWatch. Covers alarms, dashboards, EC2 metrics, and log groups — exactly what you configure alongside [[18-aws-deployment]].

---

## Real-Life / Project Examples

1. **Monit auto-restarting PHP-FPM** — your EC2 instance encounters a spike of traffic, PHP-FPM crashes due to an OOM error. Without Monit, the site serves 502 errors until you SSH in manually. With Monit checking every 30 seconds, PHP-FPM is restarted automatically — the site recovers in under a minute with no manual intervention.

2. **Telescope revealing an N+1 query** — you deploy a new feature and Telescope shows the detail page is making 47 database queries instead of the expected 3. You trace it to a missing `with('comments.user')` eager load. Fixed before users notice the slowness.

3. **Sentry catching a silent exception** — a background queue job fails with a division-by-zero error when processing certain data. The job is silently swallowed by the queue (you have `$this->tries = 3`). Sentry captures every failed attempt, groups them, and emails you. Without Sentry, this error would never have been seen.

4. **CloudWatch alarm for RDS CPU** — you set an alarm: if RDS CPU exceeds 70% for 10 minutes, trigger an SNS notification to your email. This happens after a code deployment adds an unindexed query to a high-traffic page. The alarm fires before users see slowness.

5. **Laravel Pulse dashboard** — Pulse (new in Laravel 10+) shows a real-time dashboard of slow requests, slow queries, slow jobs, exceptions, and server stats. It's like Telescope but designed for production visibility.

**Skill check (roadmap.sh Monitoring Checkpoint):** Install Monit on your EC2 instance and configure it to monitor Nginx and PHP-FPM. Manually stop Nginx and verify Monit restarts it. Set up UptimeRobot monitoring on your app's URL.

---

---

## ✅ Knowledge Checklist

### ☐ Install Telescope and read a slow query in the Queries panel

Telescope is Laravel's debug assistant. Once installed, it captures every request, database query, exception, queue job, and cache operation. In development or staging, you visit `/telescope` to explore these details. The Queries panel shows all SQL queries for a request, their duration, and whether they could be optimized via eager loading.

**End goal:** You can install Telescope via Composer, access the web interface, and identify N+1 query problems by reading the Queries panel.

```bash
composer require laravel/telescope
php artisan telescope:install
php artisan migrate
```

---

### ☐ Install Laravel Pulse and identify the slowest endpoint on your app

Laravel Pulse (new in Laravel 10+) is a modern monitoring dashboard designed for production. It shows real-time metrics: slowest requests, slowest database queries, slowest jobs, exceptions, and server stats. Unlike Telescope (which stores too much data for production), Pulse is lightweight and production-safe.

**End goal:** You can install Pulse, configure it to store data, and read the dashboard to identify which endpoints or queries are slowing down your app.

```bash
composer require laravel/pulse
php artisan pulse:install
php artisan migrate
```

---

### ☐ Set up Flare and trigger a test exception to verify it appears

Flare is a Laravel-specific error tracking service (similar to Sentry but designed specifically for Laravel). When an exception occurs in your app, Flare captures it, groups by error type, and notifies you. You can send a test exception from the Flare dashboard to verify the integration is working.

**End goal:** You can install Flare in your Laravel app, trigger a test exception, and verify it appears in the Flare dashboard with full stack trace and request context.

---

### ☐ Configure Monit to watch Nginx and PHP-FPM and verify auto-restart

Monit is a lightweight process supervision daemon. You configure it to monitor your critical processes (Nginx, PHP-FPM) and automatically restart them if they crash or become unresponsive. This is the "keep the lights on" layer — if a process fails, Monit restarts it within seconds instead of waiting for manual intervention.

**End goal:** You can create Monit configuration files for Nginx and PHP-FPM, verify it works by manually stopping Nginx and watching Monit restart it automatically.

```bash
# /etc/monit/conf.d/laravel-app

# Monitor Nginx
check process nginx with pidfile /var/run/nginx.pid
  start program = "/bin/systemctl start nginx"
  stop program  = "/bin/systemctl stop nginx"
  if failed host localhost port 80 protocol http
    request "/" status 200
    for 2 cycles then restart
  if 5 restarts within 5 cycles then alert

# Monitor PHP-FPM
check process php-fpm with pidfile /run/php/php8.3-fpm.pid
  start program = "/bin/systemctl start php8.3-fpm"
  stop program  = "/bin/systemctl stop php8.3-fpm"
  if failed unixsocket /run/php/php8.3-fpm.sock then restart
  if 5 restarts within 5 cycles then alert

# Alert when disk is nearly full
check filesystem rootfs with path /
  if space usage > 85% then alert
  if space usage > 95% then exec "/usr/local/bin/emergency-cleanup.sh"
```

---

### ☐ Set up an UptimeRobot monitor for your production URL

UptimeRobot is a simple uptime monitoring service (free tier available). It pings your app's URL every 5 minutes and alerts you via email if it stops responding. This catches catastrophic failures — your site is completely down but you haven't noticed yet.

**End goal:** You can create a UptimeRobot monitor, configure it to check your production URL every 5 minutes, and set up email alerts.

---

### ☐ Create a CloudWatch alarm for EC2 CPU > 80% for 5 minutes

AWS CloudWatch collects metrics from your EC2 instances (CPU, memory, disk, network). You create alarms that trigger when a metric exceeds a threshold for a sustained period. For example, "alert me if EC2 CPU is above 80% for 2 consecutive 5-minute periods" warns you of performance problems before users complain.

**End goal:** You can create a CloudWatch alarm via the AWS Console or CLI that triggers when EC2 CPU exceeds 80% for 10 minutes, and routes notifications to an SNS topic (email or SMS).

```bash
# Create an alarm: alert if EC2 CPU > 80% for 2 consecutive 5-minute periods
aws cloudwatch put-metric-alarm \
  --alarm-name "ec2-high-cpu" \
  --alarm-description "EC2 CPU above 80% for 10 minutes" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=InstanceId,Value=i-xxxxxxxxxxxx \
  --alarm-actions arn:aws:sns:us-east-1:xxxx:alert-topic \
  --region us-east-1
```

---

### ☐ Set up a CloudWatch log group for Nginx access logs

Instead of SSHing into your EC2 to tail logs, you can stream Nginx access and error logs to CloudWatch. A CloudWatch log group aggregates logs from your instance, searchable and alertable. You can query logs to find patterns (e.g., "how many 5xx errors in the last hour?").

**End goal:** You can configure Nginx to stream logs to CloudWatch and create a log group to search and filter request patterns.

---

### ☐ Configure Horizon's dashboard to require authentication

Horizon is Laravel's queue monitoring dashboard. By default, `/horizon` is accessible to authenticated users. You configure Horizon's authorization gate to require specific roles (e.g., only admins can view queue status). This prevents unauthorized users from seeing job details, failures, and performance metrics.

**End goal:** You can configure Horizon's `@can('viewHorizon')` gate in your AuthServiceProvider so only authorized users can access the dashboard.

```php
// app/Providers/AuthServiceProvider.php
Gate::define('viewHorizon', function ($user) {
    return $user->role === 'admin';
});
```

---

### ☐ Explain the difference between proactive monitoring and reactive debugging

Reactive debugging is what you do when something breaks — you SSH in, read logs, discover the problem, and fix it. Proactive monitoring watches your app continuously and alerts you to problems before users notice. Monit auto-restarts processes, CloudWatch alarms warn of resource spikes, Flare groups exceptions by type so you see patterns, and Telescope reveals slow queries before they cause timeout errors. Proactive monitoring is about preventing incidents, not reacting to them.

**End goal:** You understand that monitoring should catch problems before users do, and you can justify why investing time in monitoring setup saves time later.

> 📖 Reference: [Laravel Telescope Docs](https://laravel.com/docs/telescope)

*Related: [[18-aws-deployment]] | [[19-ci-cd]] | [[16-linux-and-cli]] | [[21-advanced-laravel]]*
