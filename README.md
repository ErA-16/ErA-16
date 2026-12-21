# Taiwo Oni

**Backend engineer. C# / .NET, PostgreSQL, and systems that hold up when something goes wrong.**

I build the parts of an application that are easy to get wrong and hard to fake: idempotent requests, state machines, transactions that stay correct under concurrency, and audit records that survive a failure. Most of my work is ASP.NET Core APIs on PostgreSQL, with tests that try to break them on purpose.

I started in Python and machine learning. That is where I learned to measure instead of assume — but the systems I build now are backend systems. The ML work is the foundation, not the headline.

Mathematics student in Lagos, going deeper into system design and distributed systems.

**Open to backend roles, internships, and freelance work.**

[LinkedIn](https://www.linkedin.com/in/taiwo-oni-80b24844b) · [X](https://x.com/era_ggy) · [Email](mailto:Onitaiwo1616@gmail.com)

---

## Selected work

### Pulse — hospital sample dispatch
Time-critical blood and lab samples need a deadline, a temperature range, and a chain of custody. Pulse models all three: one winning rider per offer, idempotent order creation, tenant isolation, and an append-only audit trail. The API was built before the UI, because the API is the part that has to survive a bad day.

`ASP.NET Core` `.NET 10` `PostgreSQL` `Auth0` `React 19`

[Live](https://pulse-web-eza.pages.dev/) · [Code](https://github.com/ErA-16/Pulse)

### EventTicketing — ticketing that cannot oversell
Stock is calculated, not stored, so the last ticket can't be sold twice. Reserving locks and counts in one transaction, payments are idempotent, holds expire on their own, and check-in is a single conditional update. In a load test, 20 buyers going for one ticket produced exactly one success.

`ASP.NET Core 10` `PostgreSQL` `Redis` `React 19` `k6`

[Live](https://eventticketing-65x.pages.dev/) · [Code](https://github.com/ErA-16/EventTicketing)

### ApexPay — payments with a ledger
A wallet and payments API built around not losing money. Every movement is double-entry, balances are updated in one atomic statement, and a retry returns the original result instead of charging twice. Around 51 integration tests run against a real PostgreSQL database.

`ASP.NET Core 10` `EF Core` `PostgreSQL` `JWT` `React 19`

[Live](https://apexpay-8ty.pages.dev) · [Code](https://github.com/ErA-16/ApexPay)

### Enterprise Expense Control Platform
A multi-stage expense workflow: employee submission, manager review, finance processing, payment, and a full audit history. Role-based access, background reminder jobs, and AI used as a supporting feature rather than the product.

`ASP.NET Core` `EF Core` `PostgreSQL` `SignalR` `React`

[Live](https://expense-control-frontend-aedl.onrender.com) · [Code](https://github.com/ErA-16/Enterprise-Expense-Control-Platform)

### SyncWatch — watch together, actually in sync
Two browsers, two video elements, no shared clock. The server is the only source of truth: every play, pause, and seek is a versioned request the server decides and broadcasts. The interesting problem was never the video player.

`ASP.NET Core 10` `SignalR` `PostgreSQL` `Cloudflare R2`

[Live](https://syncwatch-0bmz.onrender.com) · [Code](https://github.com/ErA-16/SyncWatch)

### OnPoint — desktop and web on one backend
A Python desktop app and a Next.js web app sharing the same Supabase accounts and data. Built to understand what changes when the same product has to work in two very different clients.

`Python` `Next.js` `Supabase` `PostgreSQL`

[Live](https://onpoint-web-navy.vercel.app) · [Code](https://github.com/ErA-16/onpoint-web)

---

## Stack

| | |
|---|---|
| Languages | C#, Python, TypeScript, JavaScript, SQL |
| Backend | ASP.NET Core, EF Core, FastAPI |
| Data | PostgreSQL, SQL Server, Redis |
| Identity | JWT, Auth0, ASP.NET Core Identity |
| Infra | Docker, Render, Cloudflare Pages / Workers / R2 |
| Testing | xUnit, Playwright, Vitest, k6 |

---

## Where I started

Before backend I worked in Python and machine learning: notebooks, scikit-learn, pandas, a little Streamlit and FastAPI. Those projects taught me to evaluate a result instead of assuming it, which is the same instinct that makes a good test suite.

I keep that work public because it is part of how I got here. It is not the work I want to be judged on now, but it explains a lot of how I build. The short list: [laptop price prediction](https://github.com/ErA-16/laptop-price-prediction), [customer retention analysis](https://github.com/ErA-16/customer_retention_intelligence), and a [customer purchase analytics API](https://github.com/ErA-16/customer-purchase-analytics-api).

---

## How I work

- Design the failure path before the happy path: what happens on a retry, a timeout, or two requests at once.
- Put the rule in the database when it has to be true: unique constraints, conditional updates, no negative balances.
- Write the test that tries to break it, then fix the design, not the test.
- Keep the UI until last. If the API can't survive a bad day, the screen is decoration.

---

## Contact

[Email](mailto:Onitaiwo1616@gmail.com) · [LinkedIn](https://www.linkedin.com/in/taiwo-oni-80b24844b) · [X](https://x.com/era_ggy)

Open to backend roles, internships, and freelance work. Based in Lagos.

<br/>

![Taiwo's GitHub stats](https://github-readme-stats.vercel.app/api?username=ErA-16&show_icons=true&hide_border=true&hide_title=true&count_private=true)
