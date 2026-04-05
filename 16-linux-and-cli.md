# 16 — Linux & CLI

> **Phase:** 6 — Infrastructure & Deployment | **Before this:** [[15-testing]] | **After this:** [[17-redis]]
> **Roadmap checkpoint:** This is the "DevOps starts here" node on roadmap.sh/full-stack

---

## What It Is

Linux is the operating system that runs on virtually every web server in the world — including every EC2 instance on AWS. The CLI (Command Line Interface) is how you interact with it. There is no GUI on a production server.

**Essential CLI skills:**

Navigation and file management:
- `ls`, `ls -la` — list directory contents
- `cd`, `pwd` — change and print working directory
- `mkdir`, `rm`, `cp`, `mv` — create, remove, copy, move
- `cat`, `less`, `head`, `tail` — read file contents
- `find` and `grep` — find files and search file contents

File permissions:
- `chmod` — change file permissions (`chmod 755 script.sh`)
- `chown` — change file owner (`chown www-data:www-data /var/www/app`)
- Understanding `rwx` and octal notation

Process management:
- `ps aux` — list running processes
- `kill` — send signals to processes
- `top` / `htop` — live process monitor
- `systemctl` — manage services (`systemctl restart nginx`)

Networking:
- `curl` — make HTTP requests from the terminal
- `wget` — download files
- `ssh` — connect to remote servers
- `scp` — copy files to/from remote servers
- `netstat` / `ss` — check open ports and connections

Package management (Ubuntu/Debian — what EC2 uses by default):
- `apt update && apt upgrade` — update package list and upgrade packages
- `apt install nginx` — install a package

Text editing on the server:
- `nano` — beginner-friendly editor; use this until you learn Vim
- `vim` — powerful modal editor; learn `:q!` first (how to quit without saving)

Shell scripting basics:
- Variables, conditionals, loops in bash
- Writing `.sh` scripts for automation
- `cron` — scheduled tasks (cronjobs)

---

## Why We Learn It

Every time you deploy to AWS, you SSH into an EC2 instance and run commands. When your application crashes at 2am, you SSH in and read the logs. When Nginx isn't serving traffic, you `systemctl status nginx` and read the error output. When you need to set up a new server, you run a sequence of CLI commands to install PHP, Nginx, Composer, and configure the environment.

The CLI is not optional for a backend developer. It's the only interface you have on a production server.

---

## Resources

### 1. The Linux Command Line Bootcamp (Udemy · Subscription)
[![Udemy — Linux Bootcamp](images/ud-linux-bootcamp.png)](https://www.udemy.com/course/the-linux-command-line-bootcamp/)
Colt Steele's 36-hour course. Covers navigation, file permissions, processes, networking, bash scripting, and cron. The permissions and process management sections are directly applicable to managing EC2 instances.

### 2. Linux Command Line Tutorial For Beginners (YouTube · Free)
[![YouTube — Linux CLI Tutorial](images/yt-linux-crash.png)](https://www.youtube.com/watch?v=YHFzr-akOas)
Amigoscode's 3-hour free Linux CLI course. Covers navigation, file operations, permissions, and SSH. A good free alternative or supplement to the Udemy course.

### 3. Linux in 100 Seconds (YouTube · Free)
[![Fireship — Linux 100s](images/yt-fireship-linux.png)](https://www.youtube.com/watch?v=rrB13utjYV4)
Fireship's 2-minute Linux overview. Explains why Linux matters for developers and the basics of the shell environment. Watch first as a mental model builder.

---

## Real-Life / Project Examples

1. **SSHing into your EC2 instance** — `ssh -i ~/.ssh/mykey.pem ubuntu@ec2-xx-xx-xx-xx.compute-1.amazonaws.com`. You're now on the server. Everything from here is CLI.

2. **Reading Laravel logs** — `tail -f /var/www/app/storage/logs/laravel.log` follows the log file in real time. When a 500 error hits production, this is how you find out why.

3. **Restarting services after a config change** — you edited `nginx.conf`. Run `nginx -t` to test the config (it won't reload if the config is invalid), then `systemctl reload nginx` to apply the change without dropping connections.

4. **Setting up a cronjob for Laravel Scheduler** — the Laravel docs say to add `* * * * * php /var/www/app/artisan schedule:run >> /dev/null 2>&1` to the server's crontab. You run `crontab -e` to edit it. If you've never used cron, this makes no sense without Linux basics.

5. **File permissions for uploaded files** — Laravel writes files to `storage/`. If the web server user (`www-data`) doesn't have write permission, uploads fail with a cryptic error. `chown -R www-data:www-data storage/ bootstrap/cache/` is the fix.

**Skill check (roadmap.sh checkpoint):** Set up a Linux VM (use WSL on Windows, UTM on Mac, or an EC2 t2.micro on AWS free tier). Without a GUI: create a directory, write a text file using `nano`, read it with `cat`, find all `.log` files, and check which process is listening on port 80.

---

---

## ✅ Knowledge Checklist

### ☐ Navigate a Linux filesystem with `cd`, `ls -la`, `pwd`, `find`

The filesystem is hierarchical, starting from `/` (root). `cd` changes your current directory, `pwd` prints where you are, and `ls -la` lists all files including hidden ones (starting with `.`). `find` searches for files by name or pattern recursively. These four commands are how you orient yourself and locate files on any server.

**End goal:** You can move around a Linux filesystem confidently, list directory contents with full permissions, and find a specific file by name or extension.

```bash
pwd                                    # Print current directory: /var/www/app
cd /var/www                           # Change to /var/www
cd ~                                  # Go to home directory (/home/ubuntu)
cd -                                  # Go to previous directory
ls -la                                # List all files with permissions and details
find /var/www -name "*.log"           # Find all .log files in /var/www
find . -type f -name "*.php"          # Find all .php files in current directory
```

---

### ☐ Read a log file in real time with `tail -f`

`tail` shows the last 10 lines of a file by default. `tail -f` enters "follow mode" — it stays open and prints new lines as they're appended. This is how you debug production issues: when your app crashes at 2am, you SSH in and run `tail -f storage/logs/laravel.log` to watch errors in real time.

**End goal:** You can tail a production log file and watch errors appearing as your application processes requests.

```bash
tail /var/www/app/storage/logs/laravel.log          # Last 10 lines
tail -n 50 /var/www/app/storage/logs/laravel.log    # Last 50 lines
tail -f /var/www/app/storage/logs/laravel.log       # Follow in real time
tail -f /var/log/nginx/error.log | grep 500         # Follow and grep for errors
```

---

### ☐ SSH into a remote server with a `.pem` key file

SSH (Secure Shell) connects you to a remote server over an encrypted connection. You provide a private key file (`.pem`) instead of a password. The key is stored locally and never transmitted. On AWS, you generate a `.pem` file during EC2 setup and use it to connect to your instances.

**End goal:** You can connect to an EC2 instance and execute commands on it as if you were sitting at the terminal.

```bash
# Basic SSH connection
ssh -i ~/.ssh/my-key.pem ubuntu@ec2-xx-xx-xx-xx.compute-1.amazonaws.com

# Shorter with shorter key names
ssh -i ~/key.pem ubuntu@10.0.1.5

# Execute a command without staying connected
ssh -i ~/key.pem ubuntu@10.0.1.5 "systemctl status nginx"

# Copy files from server to local (SCP)
scp -i ~/key.pem ubuntu@10.0.1.5:/var/www/app/storage/app/file.txt ~/Downloads/
```

---

### ☐ Change file permissions with `chmod` and ownership with `chown`

Every file on Linux has permissions: read (r=4), write (w=2), execute (x=1) for owner, group, and others. `chmod` changes permissions using octal notation (755 = rwx r-x r-x). `chown` changes the owner and group. PHP-FPM and Nginx must own the `storage/` directory so they can write to it.

**End goal:** You can set correct permissions on directories and files so your web server can write to Laravel's storage folder without errors.

```bash
# Permission basics: chmod [octal] [path]
# 755 = rwx (owner) r-x (group) r-x (others)
# 644 = rw- (owner) r-- (group) r-- (others)

chmod 755 /var/www/app/storage            # Directories
chmod 644 /var/www/app/storage/.gitkeep   # Files

# Change ownership: www-data is Nginx/PHP-FPM user on Ubuntu
chown www-data:www-data /var/www/app/storage
chown -R www-data:www-data /var/www/app/bootstrap/cache   # Recursive

# Verify
ls -la /var/www/app/storage  # Check ownership and permissions
```

---

### ☐ Check which processes are running and kill one by PID

`ps aux` lists all running processes with their PID (process ID). You can grep for a specific process or look for high CPU/memory usage. `kill -9 [PID]` forcefully terminates a process. `top` and `htop` show live process monitoring.

**End goal:** You can identify a misbehaving process and stop it without rebooting the server.

```bash
ps aux | grep php                    # Find PHP processes
ps aux | grep nginx                  # Find Nginx processes
top                                  # Live process monitor (press 'q' to quit)
htop                                 # Prettier version of top

kill -15 1234                        # Graceful termination (SIGTERM)
kill -9 1234                         # Forceful kill (SIGKILL)

# Find and kill all PHP processes
pkill -f "php artisan"               # Kill by process name
```

---

### ☐ Start, stop, and check the status of a service with `systemctl`

`systemctl` manages system services on Ubuntu (Nginx, PHP-FPM, Redis, MySQL, etc.). It can start, stop, restart, reload, and show status. `systemctl reload` gracefully reloads (no downtime), while `systemctl restart` stops and starts (brief downtime). Always use `reload` for config changes when available.

**End goal:** You can manage web server and application services, check if they're running, and reload them after config changes.

```bash
systemctl status nginx               # Check if Nginx is running
systemctl start nginx                # Start the service
systemctl stop nginx                 # Stop the service
systemctl restart nginx              # Stop and start (brief downtime)
systemctl reload nginx               # Reload config without stopping (no downtime)

# Enable/disable on boot
systemctl enable nginx               # Start automatically on server reboot
systemctl disable nginx              # Don't start on reboot

# Check all services
systemctl list-units --type=service --all
```

---

### ☐ Edit a file on a server with `nano`

`nano` is a beginner-friendly text editor. You can create or edit files without leaving the terminal. Type your content, press `Ctrl+X` to exit, `Y` to save. Learn `vim` later; start with `nano`.

**End goal:** You can create and edit configuration files on a server without needing a GUI.

```bash
nano /etc/nginx/nginx.conf           # Edit Nginx config
nano .env                            # Edit environment file

# In nano:
# Ctrl+X to exit
# Y to save, N to discard
# Enter to confirm filename
```

---

### ☐ Add a cronjob with `crontab -e`

Cron runs commands on a schedule. The crontab file specifies the schedule in a five-field format: `minute hour day month weekday`. For Laravel, you typically add one entry that runs `php artisan schedule:run` every minute, which then delegates to Laravel's scheduler. `crontab -e` opens your crontab in an editor.

**End goal:** You can create a cronjob that runs your Laravel scheduler every minute so scheduled tasks (cleanup, reports, notifications) execute automatically.

```bash
crontab -e                           # Edit your crontab
crontab -l                           # List your cronjobs

# Add this line (runs every minute):
# * * * * * cd /var/www/app && php artisan schedule:run >> /dev/null 2>&1

# Cron format: minute hour day month weekday
# 0 9 * * *     = 9am every day
# 0 2 * * 0     = 2am on Sundays (day 0)
# */5 * * * *   = Every 5 minutes
```

---

### ☐ Explain what `2>&1` does in a shell command

In Unix/Linux, file descriptors 0, 1, 2 are stdin, stdout, stderr. `2>&1` redirects stderr (file descriptor 2) to stdout (file descriptor 1). In the context of a cronjob sending output to `/dev/null`, it means "discard both regular output and errors so cron doesn't email you logs".

**End goal:** You understand output redirection and can read shell commands like `command >> /dev/null 2>&1` without confusion.

```bash
# Redirect stdout only
command > /dev/null

# Redirect stderr only
command 2> /dev/null

# Redirect both stdout and stderr
command > /dev/null 2>&1
command &> /dev/null                 # Shorthand

# In a cronjob: don't send output via email
* * * * * cd /app && php artisan schedule:run >> /dev/null 2>&1

# Capture logs instead of discarding
* * * * * cd /app && php artisan schedule:run >> storage/logs/cron.log 2>&1
```

---

> 📖 Reference: [Explain Shell](https://explainshell.com/)

*Related: [[18-aws-deployment]] | [[17-redis]] | [[19-ci-cd]] | [[10-laravel-framework]]*
