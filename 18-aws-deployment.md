# 18 — AWS Deployment

> **Phase:** 6 — Infrastructure & Deployment | **Before this:** [[17-redis]] | **After this:** [[19-ci-cd]]
> **Roadmap services:** EC2, VPC, Route53, SES, S3 — exactly as listed on roadmap.sh/full-stack

---

## What It Is

AWS (Amazon Web Services) is the cloud platform we deploy to. Rather than renting a physical server in a data center, you provision virtual resources on AWS and pay only for what you use.

**The core services for our LAMP stack:**

**EC2 (Elastic Compute Cloud)**
Virtual servers that run your application. You choose the OS (Ubuntu), size (t3.small, t3.medium), and region. EC2 instances are where PHP/Nginx/Laravel actually runs.

**VPC (Virtual Private Cloud)**
Your private network in AWS. Everything you create lives inside a VPC. You control subnets (public vs private), routing tables, and internet gateways. Your EC2 instances go in public subnets (internet-accessible). Your RDS database goes in a private subnet (not directly accessible from the internet).

**RDS (Relational Database Service)**
Managed MySQL. AWS handles backups, failover, patching, and scaling. You just connect to the endpoint. This is where our MySQL database lives in production instead of on the EC2 instance itself.

**S3 (Simple Storage Service)**
Object storage for files — profile photos, user uploads, backups, build artifacts. Infinite storage, pay per GB. Laravel's `Storage::disk('s3')` abstraction makes it trivial to use.

**Route53**
AWS's DNS service. You register (or transfer) your domain, create A records pointing to your EC2 IP (or CloudFront distribution), and handle subdomain routing.

**SES (Simple Email Service)**
AWS's email sending service. Cheap, reliable, high deliverability. Configure Laravel's mail driver to use SES instead of a third-party SMTP service. Critically: you must verify domain identity in SES before sending.

**CloudFront**
AWS's CDN (Content Delivery Network). Sits in front of S3 or EC2, caches content at edge locations globally, adds HTTPS termination with free SSL certificates (via ACM — AWS Certificate Manager).

**ACM (AWS Certificate Manager)**
Free SSL/TLS certificates for your domains. Used with CloudFront and load balancers. Never manually manage SSL certs for AWS-hosted apps.

---

## Why We Learn It

This is where code becomes a real product. The whole stack runs on AWS: EC2 serves the app, RDS stores the data, S3 holds uploads, Route53 points your domain at it, SES sends emails, CloudFront delivers assets fast globally. Understanding these services means you can debug production problems, estimate costs, and make architectural decisions — not just wait for someone else to set things up.

AWS is also the most in-demand cloud platform in job postings. It's the skill that moves you from "developer" to "full-stack engineer."

---

## Resources

### 1. Ultimate AWS Certified Cloud Practitioner 2024 (Udemy · Subscription)
[![Udemy — AWS Cloud Practitioner](images/ud-aws-practitioner.png)](https://www.udemy.com/course/aws-certified-cloud-practitioner-new/)
Stephane Maarek's 15-hour AWS overview. Even without taking the exam, this course gives the best structured introduction to EC2, VPC, S3, RDS, Route53, IAM, CloudFront, and SES. The service-by-service breakdown maps directly to our deployment stack.

### 2. Server Management with Laravel Forge (Laracasts · Subscription)
[![Laracasts — Server Management](images/lc-server-management.png)](https://laracasts.com/series/server-management-with-forge)
Jeffrey Way deploys a Laravel application to AWS via Forge. Forge automates the Nginx, PHP-FPM, and SSL setup, but the series shows the underlying concepts — server provisioning, deployment hooks, queue workers, and SSL certificates.

### 3. AWS S3 and EC2 Crash Course (YouTube · Free)
[![Traversy — AWS Crash Course](images/yt-traversy-aws.png)](https://www.youtube.com/watch?v=IT1X42D1KeA)
Traversy Media's 50-minute hands-on AWS session. Launches an EC2 instance, creates an S3 bucket, and configures IAM roles. A practical first exposure to the AWS console before studying for the Cloud Practitioner.

---

## Real-Life / Project Examples

**The full LAMP deployment pipeline:**

1. **Provisioning EC2 + Nginx + PHP** — launch a t3.small Ubuntu instance, SSH in, run:
   ```bash
   apt install nginx php8.3-fpm php8.3-mysql composer
   ```
   Configure Nginx to serve your Laravel app from `/var/www/app/public`. Set up the PHP-FPM socket. This is the M and P in LAMP deployed manually.

2. **RDS MySQL setup** — create a MySQL 8.0 RDS instance in a private subnet. Update your Laravel `.env` with the RDS endpoint as `DB_HOST`. Your EC2 security group allows outbound on port 3306. The RDS security group allows inbound only from your EC2 security group. Database is never publicly accessible.

3. **S3 for file uploads** — in `config/filesystems.php`, set `FILESYSTEM_DISK=s3`. User uploads go to S3. CloudFront serves the files with a CDN URL. `Storage::url($path)` returns the CloudFront URL automatically if configured correctly.

4. **Route53 + ACM + CloudFront for HTTPS** — register domain in Route53 (or transfer). Request a cert in ACM (free). Create a CloudFront distribution pointing to your EC2 instance or S3 bucket. Add the CloudFront domain as a CNAME in Route53. Result: `https://myapp.com` with a valid SSL cert.

5. **SES for transactional email** — verify your domain in SES (`TXT` record in Route53). Set `MAIL_MAILER=ses` in `.env` along with AWS credentials (or better: use an EC2 IAM role so credentials aren't stored in `.env`). Laravel's `Mail::to($user)->send(new WelcomeMail)` now routes through SES.

**Skill check (roadmap.sh Deployment Checkpoint):** Deploy a basic Laravel app to AWS from scratch. No Forge, no Envoyer — manual setup. EC2 + Nginx + PHP-FPM + MySQL (either local or RDS). App accessible via public IP. Document every command you ran.

---

---

## ✅ Knowledge Checklist

### ☐ Launch an EC2 instance and SSH into it with a `.pem` key

EC2 instances are your virtual servers on AWS — the core of your LAMP stack. When you launch one, AWS provides a `.pem` private key file that you use to authenticate over SSH. This is how you remotely access your server from your local machine.

**End goal:** You can launch a t3.small Ubuntu instance and SSH in within 5 minutes, knowing which security group settings to apply.

```bash
# After downloading your key from AWS
chmod 600 ~/.ssh/myapp.pem
ssh -i ~/.ssh/myapp.pem ubuntu@<ec2-public-ip>
```

---

### ☐ Install Nginx, PHP 8.3-FPM, Composer on Ubuntu via `apt`

Once SSH'd into your EC2 instance, you need to install the stack components. Nginx serves HTTP requests, PHP-FPM processes PHP code, and Composer manages PHP dependencies. These three pieces are essential for running Laravel.

**End goal:** You can run `apt update && apt install` commands and have a working Nginx + PHP-FPM + Composer setup on a fresh Ubuntu instance.

```bash
sudo apt update
sudo apt install -y nginx php8.3-fpm php8.3-mysql php8.3-bcmath \
  php8.3-ctype php8.3-fileinfo php8.3-json php8.3-mbstring \
  php8.3-pdo php8.3-tokenizer composer
sudo systemctl start nginx php8.3-fpm
sudo systemctl enable nginx php8.3-fpm
```

---

### ☐ Configure an Nginx server block for a Laravel app

A server block (Nginx's term for virtual host) tells Nginx how to route requests to your Laravel app. You configure the document root, PHP-FPM socket, security headers, and route rewriting rules. This is where your app's HTTP requests are actually handled.

**End goal:** You can create and enable a server block that routes all requests to Laravel's `index.php` with the correct PHP-FPM socket and security headers.

```nginx
# /etc/nginx/sites-available/myapp
server {
    listen 80;
    server_name myapp.com www.myapp.com;
    root /var/www/app/public;
    index index.php;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;  # Block access to hidden files (.env, .git, etc.)
    }
}
```

---

### ☐ Create an RDS MySQL instance in a private subnet and connect to it from EC2

Instead of running MySQL on the EC2 instance itself, AWS's RDS (Relational Database Service) is a managed database. It sits in a private subnet (not accessible from the internet) and your EC2 instance connects to it via security groups. RDS handles backups, patches, and failover automatically.

**End goal:** You can create an RDS instance, configure security groups to allow your EC2 to connect, and connect from your app using the RDS endpoint in `.env`.

```bash
# From your EC2 instance, test the connection (mysql-client installed)
mysql -h myapp.xxxxxx.us-east-1.rds.amazonaws.com \
      -u dbadmin -p myapp_production
```

```bash
# In your Laravel .env
DB_CONNECTION=mysql
DB_HOST=myapp.xxxxxx.us-east-1.rds.amazonaws.com
DB_PORT=3306
DB_DATABASE=myapp_production
DB_USERNAME=dbadmin
DB_PASSWORD=<from AWS Secrets Manager, not hardcoded>
```

---

### ☐ Create an S3 bucket and upload a file via the Laravel Storage facade

S3 is AWS's object storage service. Instead of storing file uploads on your EC2 instance (limited disk space, no backup), you upload to S3. Laravel's `Storage` facade makes it transparent — `Storage::disk('s3')->put()` handles the AWS SDK calls.

**End goal:** You can create an S3 bucket, configure CORS and bucket policies, and use `Storage::disk('s3')` in your Laravel code to upload and retrieve files.

```bash
# Create bucket via AWS CLI
aws s3 mb s3://myapp-uploads --region us-east-1

# Or in code: Laravel's Storage facade handles all SDK details
Storage::disk('s3')->put('avatars/user-123.jpg', $fileContent);
$url = Storage::disk('s3')->url('avatars/user-123.jpg');
```

---

### ☐ Register a domain in Route53 and create an A record pointing to your server

Route53 is AWS's DNS service. You can register a domain with AWS or transfer your existing domain. Once registered, you create DNS records — an A record points your domain to your EC2's public IP, and CNAMEs can point subdomains elsewhere (e.g., to a CloudFront distribution).

**End goal:** You can register a domain in Route53 (or transfer an existing one) and create an A record that makes `myapp.com` point to your server's IP.

---

### ☐ Request an SSL certificate in ACM and attach it to a CloudFront distribution

ACM (AWS Certificate Manager) provides free SSL/TLS certificates. Instead of terminating HTTPS on your EC2, you create a CloudFront distribution in front of your app. CloudFront uses your ACM certificate, caches static assets globally, and forwards requests to your EC2. Your users connect to CloudFront (HTTPS), and CloudFront talks to your EC2.

**End goal:** You can request a free SSL certificate in ACM, create a CloudFront distribution pointing to your EC2 or S3, and update your Route53 A record to point to the CloudFront domain.

---

### ☐ Configure SES and verify a domain for sending email

SES (Simple Email Service) is AWS's email sending service. Instead of third-party SMTP providers, you configure Laravel's mail driver to use SES. First, you verify your domain in SES by adding a TXT record in Route53. Then, Laravel's `Mail::to()` routes through SES.

**End goal:** You can verify a domain in SES, set `MAIL_MAILER=ses` in `.env`, and send an email from your Laravel app through SES.

```bash
# In your Laravel .env
MAIL_MAILER=ses
AWS_SES_REGION=us-east-1
# AWS credentials come from EC2 IAM role, not .env
```

---

### ☐ Explain what an IAM role is and why EC2 instances should use them instead of hardcoded keys

IAM roles allow your EC2 instance to assume temporary AWS credentials automatically. Instead of storing `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `.env` (a security risk if the instance is compromised), you attach an IAM role to the EC2 instance. The instance fetches temporary credentials from the metadata service — they rotate automatically, and you can audit who accessed what.

**End goal:** You understand that hardcoded keys in `.env` are a security anti-pattern, and you can create and attach an IAM role to your EC2 instance so it can access S3, SES, RDS, and CloudWatch without storing credentials.

> 📖 Reference: [AWS Free Tier](https://aws.amazon.com/free/)

*Related: [[16-linux-and-cli]] | [[11-databases-mysql]] | [[19-ci-cd]] | [[20-monitoring]] | [[10-laravel-framework]]*
