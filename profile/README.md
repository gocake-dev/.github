<div align="center">

# GoCake

**Batteries-included, convention-over-configuration full-stack web & JSON API framework for Go.**  
Modeled on CakePHP 5 — built for both humans and AI coding agents: less boilerplate, a tested agent guide in every new API app, single static Go binary, zero Node/npm build step.

[![Release](https://img.shields.io/github/v/release/gocake-dev/gocake?label=release&color=00ADD8)](https://github.com/gocake-dev/gocake/releases/tag/v0.5.1)
[![CI](https://img.shields.io/github/actions/workflow/status/gocake-dev/gocake/ci.yml?branch=main&label=CI)](https://github.com/gocake-dev/gocake/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-gocake--dev.github.io-2563EB)](https://gocake-dev.github.io/gocake/)
[![Go 1.27+](https://img.shields.io/badge/Go-1.27%2B-00ADD8?logo=go&logoColor=white)](https://pkg.go.dev/github.com/gocake-dev/gocake)
[![License: MIT](https://img.shields.io/badge/license-MIT-16A34A)](https://github.com/gocake-dev/gocake/blob/main/LICENSE)

[Documentation](https://gocake-dev.github.io/gocake/) · [Agent Skill](https://gocake-dev.github.io/gocake/SKILL.md) · [`llms.txt`](https://gocake-dev.github.io/gocake/llms.txt) · [`gocake`](https://github.com/gocake-dev/gocake) · [`gocake-saas`](https://github.com/gocake-dev/gocake-saas) · [`gophercrm`](https://github.com/gocake-dev/gophercrm) · [Study 1](https://gocake-dev.github.io/gocake/case-study-gophercrm-history/) · [Study 2](https://gocake-dev.github.io/gocake/case-study-controlled-benchmark/)

</div>

---

## Ecosystem Architecture

GoCake keeps core framework primitives strictly separated from product verticals. The core framework stays lean and domain-agnostic; multi-tenant kits and real-world applications live downstream as clean consumers.

```text
+-----------------------------------------------------------------------------+
|                         Downstream Apps & Verticals                         |
|  github.com/gocake-dev/gocake-saas (v0.2.0)  — Zero-Node HTMX SaaS kit      |
|  github.com/gocake-dev/gophercrm (v2.0.0-alpha.1) — Headless API + SPA CRM  |
+--------------------------------------+--------------------------------------+
                                       | imports github.com/gocake-dev/gocake
                                       v
+-----------------------------------------------------------------------------+
|                    github.com/gocake-dev/gocake (v0.5.1)                    |
|  Lean, domain-agnostic full-stack web & JSON REST API framework for Go      |
|  - *orm.Table[E] & migrations  | *scaffold.Scaffold[E] | bake & gocake CLI  |
|  - authentication & AuthZ      | jobs & cron Scheduler | mailer transports  |
|  - realtime SSE & WebSockets   | cakehttp hardening    | deploy preflight   |
+-----------------------------------------------------------------------------+
```

| Repository | Role | Highlights |
|---|---|---|
| [**`gocake`**](https://github.com/gocake-dev/gocake) | Core Framework (`v0.5.1`) | Generic ORM (`*orm.Table[E]`, `WriteZero`, snapshot `Original`), declarative HTML & headless JSON `*scaffold.Scaffold[E]`, `gocake new --api`, Web+Bearer/JWT auth & OAuth2+PKCE, RBAC scaffold binding, pure-Go DB-backed `jobs` & cron, `mailer` HTTP transports, `realtime` SSE & WebSockets, `client.NewSafeHTTPClient`, `cake inspect --json`, `cake capabilities`, `cake dev`. Scaffolds are read-only until you allow writes. [Study 2](https://gocake-dev.github.io/gocake/case-study-controlled-benchmark/) measures its coding-agent token use against plain Go. Tested across SQLite, PostgreSQL, and MariaDB with `-race`. |
| [**`gocake-saas`**](https://github.com/gocake-dev/gocake-saas) | Official SaaS Template (`v0.2.0`) | Multi-tenant SaaS starter template & extractable `core.Plugin` reference architecture (`auth`, `tenancy`, `billing`, `activity`, `admin`) using GoCake + vendored HTMX (zero Node/npm build pipeline, strict CSP nonces, single static Go binary). |
| [**`gophercrm`**](https://github.com/gocake-dev/gophercrm) | Headless API + SPA CRM (`v2.0.0-alpha.1`) | Real-world CRM monorepo built on GoCake `v0.4.0` (`scaffold.NewAPI`, JWT + RBAC, webhooks, forms, automations, AEO visibility) + React/Vite UI, 3-DB verified, hardened production defaults, and [Case Study 1](https://gocake-dev.github.io/gocake/case-study-gophercrm-history/) comparing it against the hand-assembled [`florinel-chis/GopherCRM`](https://github.com/florinel-chis/GopherCRM) v1.4.x codebase. |

---

## 60-Second Quick Start

Requires **Go 1.27+** (SQLite works out of the box in pure Go; PostgreSQL and MySQL/MariaDB are supported via `DATABASE_URL`).

```bash
go run github.com/gocake-dev/gocake/cmd/gocake new myapp
cd myapp
go mod tidy
go run ./cmd/cake migrations migrate
go run ./cmd/cake inspect --summary
go run ./cmd/cake dev
```

`cake dev` watches `.go`, `.html`, `.tmpl`, `.css`, and `.js` files for hot reload, selects a free port starting at `8765` (`tmp/dev-server.json`), and isolates SQLite databases, dev salts, and cookies per worktree. To run a complete scaffolded inventory demo right away, try [`examples/depot`](https://github.com/gocake-dev/gocake/tree/main/examples/depot).

---

## Built for AI Coding Agents

GoCake ships deterministic CLI topology inspection and compiled-sample-backed, topic-sliced documentation so coding agents use canonical primitives instead of guessing or burning context tokens:

1. **Discover app topology in one command** instead of grepping files:
   ```bash
   go run ./cmd/cake inspect --json       # Plugins, hooks, routes, collisions, scaffolds & migrations
   go run ./cmd/cake inspect --summary    # Compact human/agent overview (<1,500 tokens)
   go run ./cmd/cake routes check /path   # Verify route matching and collisions
   ```
2. **Load only the relevant feed** starting from [`llms.txt`](https://gocake-dev.github.io/gocake/llms.txt) and [`SKILL.md`](https://gocake-dev.github.io/gocake/SKILL.md):

| Feed | Purpose | Link |
|---|---|---|
| **Agent Skill** | Anti-reinvention rules, topology-first workflow & canonical primitive map | [`SKILL.md`](https://gocake-dev.github.io/gocake/SKILL.md) |
| **Root Index** | Compact index (<1,500 tokens) linking all topic slices and core guides | [`llms.txt`](https://gocake-dev.github.io/gocake/llms.txt) |
| **Scaffolding & Views** | `gocake new`, `*scaffold.Scaffold[E]`, `cake bake`, routing, forms, validation | [`llms-scaffold.txt`](https://gocake-dev.github.io/gocake/llms-scaffold.txt) |
| **ORM & Migrations** | `*orm.Table[E]`, `*orm.Query[E]`, associations, behaviors, rules, migrations | [`llms-orm.txt`](https://gocake-dev.github.io/gocake/llms-orm.txt) |
| **Auth & Security** | `NewPrefixRouterProvider`, OAuth2+PKCE, `TokenStore`, `FlowService`, policies, CSRF | [`llms-auth.txt`](https://gocake-dev.github.io/gocake/llms-auth.txt) |
| **Jobs, Cron & Mailer** | Pure-Go DB `jobs.Queue`, cron `Scheduler`, `RunEmbedded`, HTTP mailers & `DeliverLater` | [`llms-jobs.txt`](https://gocake-dev.github.io/gocake/llms-jobs.txt) |
| **Realtime SSE & WS** | `realtime.Hub`, Memory/Postgres/DBPoll brokers, SSE replay, hardened `coder/websocket` | [`llms-realtime.txt`](https://gocake-dev.github.io/gocake/llms-realtime.txt) |
| **Deploy & Operations** | `cake deploy check/init/run`, Docker/Fly/Railway/Render/systemd, `/healthz`, `TrustedProxies` | [`llms-deploy.txt`](https://gocake-dev.github.io/gocake/llms-deploy.txt) |

---

## Core Batteries at a Glance

| Capability | Key Packages | What Is Included |
|---|---|---|
| **ORM & Scaffold** | `orm`, `database`, `migrations`, `scaffold`, `bake` | Generic `*orm.Table[E]` & `*orm.Query[E]` across SQLite/PostgreSQL/MariaDB, auto dirty tracking, associations (`BelongsTo`/`HasOne`/`HasMany`/`BelongsToMany`), `Timestamp`/`CounterCache`/`Tree`/`Translate` behaviors, reversible SQL migrations, declarative HTML+JSON `*scaffold.Scaffold[E]`, schema-driven `bake` |
| **Auth & Security** | `authentication`, `authorization`, `cakehttp`, `cakehttp/ratelimit` | `NewPrefixRouterProvider` (`NewWebProvider` + `NewBearerProvider` / JWT), `NewPrimaryKeySessionAuthenticator`, OAuth2+PKCE (`S256`), hashed `TokenStore` & `FlowService` verify/reset flows, typed policies, `__Host-` CSRF, `CrossOriginProtection`, CSP nonces, rate limiting |
| **Jobs & Cron** | `jobs` | Pure-Go DB-backed `Queue` and `Worker` across SQLite/PostgreSQL/MariaDB, distributed cron `Scheduler` (`gocake_cron_locks`), single-binary `RunEmbedded`, deterministic `RunAllPending` test drain |
| **Mailer** | `mailer` | RFC 2822/MIME messages, HTML+text views, HTTP transports (`Resend`, `SendGrid`, `Postmark`, `Memory` assertions), transactional `DeliverLaterTx` via `jobs` |
| **Realtime SSE/WS** | `realtime`, `cakehttp` | `realtime.Hub` (`MemoryBroker`, `PostgresBroker` LISTEN/NOTIFY, cross-DB `DBPollBroker`), SSE replay, hardened `coder/websocket` with CSWSH `Origin` validation |
| **Deploy & DX** | `deploy`, `console`, `command`, `cmd/gocake` | `gocake new`, hot-reloading `cake dev`, `cake inspect --json`, `/healthz` & `/readyz`, `ParseTrustedProxies`, `cake deploy check --strict`, zero-lock-in `deploy init` (Docker, Fly.io, Railway, Render, systemd) |

---

## Community & Security

- **Issues & Proposals**: Open an issue in [`gocake` Issues](https://github.com/gocake-dev/gocake/issues) or [`gocake-saas` Issues](https://github.com/gocake-dev/gocake-saas/issues) (GitHub Discussions are not currently enabled; use repository issues for bug reports, proposals, and questions).
- **Security Policy**: See [`SECURITY.md`](https://github.com/gocake-dev/.github/blob/main/SECURITY.md) or visit [`gocake` Security](https://github.com/gocake-dev/gocake/security) / [`gocake-saas` Security](https://github.com/gocake-dev/gocake-saas/security) — please never report vulnerabilities in public issues.
- **Contributing**: Read [`CONTRIBUTING.md`](https://github.com/gocake-dev/.github/blob/main/CONTRIBUTING.md) for the issue-first PR workflow, verification gates, and two-repo boundary rules.
- **Code of Conduct**: All participation is governed by [`CODE_OF_CONDUCT.md`](https://github.com/gocake-dev/.github/blob/main/CODE_OF_CONDUCT.md).
- **License**: Released under the [MIT License](https://github.com/gocake-dev/gocake/blob/main/LICENSE).
