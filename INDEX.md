# LAMP Dev Learning Path — Index

> **How to use this wiki:** Work through the topics roughly in order. Each file has four sections: What It Is, Why We Learn It, Resources, and Real-Life Examples. Use the checkboxes to track your progress. Add notes and links to `raw/` as you find them.

Reference roadmap: [roadmap.sh/full-stack](https://roadmap.sh/full-stack) (PDF in `raw/`)
Checkpoints: [[00-roadmap-checkpoints]] — project milestones that match the official roadmap

> **Stack substitutions vs roadmap.sh defaults:** roadmap.sh recommends Node.js (we use PHP/Laravel), PostgreSQL (we use MySQL), and React (we use Vue). Same concepts, same checkpoint structure — different tools.

---

## 🗺️ Recommended Learning Order

### Phase 1 — Foundations (Start Here)
| # | Topic | One-Line Summary | Roadmap Checkpoint |
|---|-------|-----------------|-------------------|
| 01 | [[01-internet-fundamentals]] | How the web actually works — HTTP, DNS, browsers, servers | — |
| 02 | [[02-html-and-css]] | Structure and styling — the building blocks of every UI | ✅ Static Webpages |
| 03 | [[03-javascript-fundamentals]] | The only language that runs in the browser | ✅ Interactivity |
| 04 | [[04-version-control-git]] | How professional developers track and share code | ✅ Collaborative Work |

### Phase 2 — Frontend Development
| # | Topic | One-Line Summary | Roadmap Checkpoint |
|---|-------|-----------------|-------------------|
| 05 | [[05-package-managers-npm]] | Managing libraries so you don't reinvent the wheel | ✅ External Packages |
| 06 | [[06-build-tools-and-vite]] | Bundlers, hot reload, and why your dev server is fast | — |
| 07 | [[07-vue-js]] | The frontend framework we use — reactive, composable, practical | ✅ Frontend Apps |
| 08 | [[08-css-frameworks-tailwind]] | Utility-first CSS — stop writing custom stylesheets | — |

### Phase 3 — Backend Development
| # | Topic | One-Line Summary | Roadmap Checkpoint |
|---|-------|-----------------|-------------------|
| 09 | [[09-php-fundamentals]] | The server-side language powering Laravel | ✅ CLI Apps |
| 10 | [[10-laravel-framework]] | The PHP framework we live in — routing, Eloquent, queues, more | ✅ Simple CRUD Apps |
| 11 | [[11-databases-mysql]] | Relational data — the backbone of every real app | — |
| 12 | [[12-restful-apis]] | How frontend and backend talk to each other | — |

### Phase 4 — Security & Auth
| # | Topic | One-Line Summary | Roadmap Checkpoint |
|---|-------|-----------------|-------------------|
| 13 | [[13-authentication-and-security]] | Sessions, tokens, OAuth, and keeping users safe | — |
| 14 | [[14-web-security-basics]] | HTTPS, CORS, CSRF, and OWASP Top 10 | ✅ Complete App |

### Phase 5 — Testing
| # | Topic | One-Line Summary | Roadmap Checkpoint |
|---|-------|-----------------|-------------------|
| 15 | [[15-testing]] | Unit, feature, and browser tests — how you know it works | — |

### Phase 6 — Infrastructure & Deployment
| # | Topic | One-Line Summary | Roadmap Checkpoint |
|---|-------|-----------------|-------------------|
| 16 | [[16-linux-and-cli]] | The terminal — where servers actually live (DevOps starts here) | — |
| 17 | [[17-redis]] | Caching, queues, sessions — the speed layer | — |
| 18 | [[18-aws-deployment]] | EC2, VPC, RDS, S3, Route53, SES, CloudFront | ✅ Deployment |
| 19 | [[19-ci-cd]] | GitHub Actions — automated testing and deployment pipelines | ✅ CI/CD |
| 20 | [[20-monitoring]] | Monit, Telescope, Sentry, CloudWatch | ✅ Monitoring |

### Phase 7 — Advanced Topics
| # | Topic | One-Line Summary | Roadmap Checkpoint |
|---|-------|-----------------|-------------------|
| 21 | [[21-advanced-laravel]] | Queues, Horizon, Reverb, Prism, AI integration | — |
| 22 | [[22-vue-spas-and-inertia]] | Single-page apps, Vue Router, Inertia.js | — |
| 23 | [[23-ai-assisted-development]] | Using Claude/Cursor the right way — modules, not magic | — |

---

## 📌 Mentor Notes
- You will feel lost. That's normal. Keep going.
- Build things. Break things. Fix things. Reading without building = 0 retained.
- AI tools are multipliers on skills you already have — they don't replace the skills.
- "Build MODULES, not apps" — know what problem each file/class solves before asking AI to write it.
- The goal is to read someone else's code and understand it. AI can help you get there faster.
