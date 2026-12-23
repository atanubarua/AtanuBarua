# Atanu Barua

**Full-Stack Engineer · Laravel & TypeScript · Chittagong, Bangladesh**

**Portfolio: [atanubarua.pages.dev](https://atanubarua.pages.dev)**

Five years building production web applications end to end: Laravel APIs and data models on the backend, React and TypeScript interfaces on the frontend. I'm drawn to the problems where being almost right is the same as being wrong — payment flows, ledgers, booking races, anything where two people hitting the same button in the same millisecond has to end well — and to interfaces that make that complexity feel simple to the person using it.

---


### Selected work

| Project | What it is |
|---|---|
| **[Shop Assistant](https://atanubarua.pages.dev/shop-assistant/)** (case study) | An AI sales assistant for Facebook clothing shops in Bangladesh, on Laravel 13 + React 19 + PostgreSQL. It answers in Bangla, Banglish or English, recognises products from photos, takes orders and hands the chat to the seller when unsure. Code, not the AI, calculates every total, and a reply with an amount that doesn't match the shop's data is held for the seller. Row locks and idempotent message handling prevent duplicate orders and overselling. 162 test chats compare AI models on accuracy and cost, and 495 automated tests run on every pull request. |
| **[tuition-media](https://github.com/atanubarua/tuition-media)** | A tuition marketplace for Bangladesh — three role-based portals on Laravel 13 + React 19 + TypeScript. SQL-side feed ranking with tunable weights, an explainable applicant scorer that returns a per-factor breakdown, phone-number auth normalised across every local format, bilingual English/বাংলা, commission lifecycle tracking, web push, PWA. An AI assistant on the Gemini API: a streamed chat that finds tutors with RAG (SQL filters, then embedding similarity — a relevant tutor in the top 3 for 93% of test queries vs 13% before) and turns a one-line request into a tuition post through function calling. CI runs Pint, ESLint, Prettier and Pest across a PHP 8.3/8.4 matrix. |
| **[hotel-booking](https://github.com/atanubarua/hotel-booking)** | Multi-role booking platform on Laravel 12 + React 19. Stripe payments through a custom gateway, pessimistic locking to kill double-booking races, idempotent webhook processing, and a dynamic pricing engine with stackable date and day-of-week rules. |
| **[ServiceHub](https://github.com/atanubarua/ServiceHub)** | Multi-role REST API connecting service vendors with customers. Passport OAuth2, role-based access control, and an event-driven queued notification pipeline covering the vendor approval lifecycle. |

---

### Stack

| | |
|---|---|
| **Backend** | PHP 8 · Laravel · TypeScript · REST APIs · OAuth2 |
| **Frontend** | React · Vue · Inertia.js · TypeScript · Tailwind |
| **Data** | MySQL · PostgreSQL · Redis |
| **Infra** | AWS (EC2, S3) · Docker · GitHub Actions · Sentry |
| **AI** | Gemini API · function calling · embeddings / RAG · streaming (SSE) · LLM evals |

---

### Background

I currently work in edtech at PEN Global, building a multi-portal student-recruitment platform: application workflows, role-based data access, reporting, and security and performance work across five portals.

Before this I worked on payment gateway integrations for Turkish PSPs and fintech reconciliation — which is where the interest in ledgers and correctness came from. BSc in Computer Science & Engineering, Premier University Chittagong.

---

### Elsewhere

[atanubarua.pages.dev](https://atanubarua.pages.dev) · [atanu.barua.niloy@gmail.com](mailto:atanu.barua.niloy@gmail.com)
