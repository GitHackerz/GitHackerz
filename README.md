<div align="center">

# Mohamed Habib Allah Bibani

### Software Engineer · AI SaaS Builder · Systems Architect

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=18&duration=3000&pause=1500&color=A78BFA&center=true&vCenter=true&width=580&lines=I+build+AI-powered+SaaS+systems+that+ship+to+production;From+architecture+to+deployment+%E2%80%94+end+to+end;LLMs+%C2%B7+Distributed+Systems+%C2%B7+Cloud+Infrastructure" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=flat-square)](https://linkedin.com/in/mohamed-habib-allah-bibani)
[![Email](https://img.shields.io/badge/Email-EA4335?logo=gmail&logoColor=white&style=flat-square)](mailto:bibani.medhabiballah@gmail.com)
[![Profile Views](https://komarev.com/ghpvc/?username=GitHackerz&color=A78BFA&style=flat-square&label=views)](https://github.com/GitHackerz)

</div>

<br/>

---

<br/>

## What I Build

I design and ship production-grade AI SaaS platforms — handling everything from domain modeling and distributed system architecture to LLM integration, cloud infrastructure, and CI/CD pipelines.

Not prototypes. Not side projects. **Working systems used by real people at scale.**

Currently:
- **Engineering Lead at [Hackini](https://www.linkedin.com/company/hackini)** — building the infrastructure layer for AI-powered hackathon and innovation platforms
- **Software Engineer at [Prospecter](https://www.linkedin.com/company/prospecterai)** — building AI prospecting pipelines that automate lead discovery and enrichment

**Scope of ownership:** System architecture · API design · AI pipeline engineering · Cloud infrastructure · Team leadership · Product delivery

<br/>

---

<br/>

## Current Focus

- Scaling **Hackini** to support concurrent multi-event programs with isolated tenant environments
- Building **AI evaluation agents** that replace manual hackathon judging with structured LLM-powered scoring
- Exploring **agentic workflows** using tool-calling and multi-step reasoning for automation
- Hardening **DevSecOps** practices: automated security scanning, dependency auditing, secrets rotation

<br/>

---

<br/>

## Engineering Philosophy

**Complexity is a liability.** I favor systems that are easy to reason about over systems that are impressive to describe. Every abstraction needs to earn its place.

**My approach in practice:**

| Principle | How I apply it |
|-----------|----------------|
| Design for the read path | Schema, API contracts, and data access patterns are defined before any code is written |
| Fail fast, recover predictably | Explicit error boundaries, dead-letter queues, structured logging from day one |
| Treat security as a constraint, not a feature | RBAC, secret isolation, and input validation are baked into the architecture, not bolted on |
| Optimize for the 80% path | Profile before optimizing. Most bottlenecks aren't where you expect them |
| Own the deployment | If you can't deploy and monitor it, you don't fully understand it |

<br/>

---

<br/>

## System Design Approach

I design systems around **domain boundaries**, not technical layers. Each service owns its data, exposes well-defined contracts, and fails independently.

**Patterns I apply consistently:**

```
Domain-Driven Design
  └─ Bounded contexts per business domain
  └─ Aggregate roots to enforce invariants
  └─ Domain events for cross-context communication

API Design
  └─ Contract-first (OpenAPI / typed SDKs)
  └─ Versioned endpoints, backward-compatible by default
  └─ Rate limiting + request tracing at the gateway

Async & Real-Time
  └─ Event queues for workloads that can tolerate latency
  └─ WebSockets for live collaboration and real-time scoring
  └─ Idempotent consumers to survive duplicate delivery

Data Architecture
  └─ Read/write separation where query complexity demands it
  └─ Optimistic locking for concurrent writes
  └─ Structured audit logs for every state-changing operation

Security
  └─ Multi-tenant data isolation at the query level
  └─ JWT + OAuth2 with scoped claims
  └─ Secrets managed via Azure Key Vault, never in env files
```

<br/>

---

<br/>

## AI Engineering

I integrate AI as a **production system component**, not a demo feature. That means reliability, cost awareness, and fallback handling — not just calling an API.

**How I build AI systems:**

```
LLM Integration
  └─ OpenAI GPT-4 / Gemini for structured generation and evaluation
  └─ Function calling / tool-use for agentic task execution
  └─ Prompt versioning and regression testing on outputs

Retrieval & Search
  └─ Embedding pipelines (text-embedding-3-small / ada-002)
  └─ Vector similarity search for semantic retrieval (RAG)
  └─ Hybrid search: BM25 + dense vectors for recall/precision balance

Pipeline Architecture
  └─ Async AI jobs via worker queues (decoupled from request cycle)
  └─ Streaming responses for real-time UX
  └─ Output validation and structured parsing (Zod / JSON schema)

Reliability & Cost
  └─ Token budget enforcement per pipeline stage
  └─ Response caching for high-frequency identical queries
  └─ Graceful degradation when LLM APIs are unavailable
  └─ Latency monitoring and SLA alerting per AI endpoint
```

<br/>

---

<br/>

## Flagship — Hackini

> **AI-powered platform for hackathons, innovation challenges, and startup programs.**
> Built from scratch. Architected for multi-tenancy, real-time scale, and AI-native evaluation.

### The Problem

Hackathon infrastructure is a patchwork of spreadsheets, Google Forms, Discord servers, and manual judging. Organizers spend 70% of their time on logistics. Participants get zero structured feedback. Sponsors see no data.

### The Solution

A full-stack SaaS platform that owns the entire hackathon lifecycle — registration, team formation, project submission, AI evaluation, live leaderboards, and organizer analytics — in one system.

### Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                         Client Layer                           │
│           Next.js 14 (App Router, SSR) · TailwindCSS           │
│           Real-time updates via WebSocket subscriptions        │
├────────────────────────────────────────────────────────────────┤
│                         API Gateway                            │
│          NestJS · REST + WebSocket · OpenAPI-documented        │
│          JWT auth · Rate limiting · Request tracing            │
├────────────────┬───────────────────┬───────────────────────────┤
│  Identity &    │   AI Evaluation   │   Event Engine            │
│  Access (RBAC) │   Pipeline        │   (submissions, scoring,  │
│  Scoped JWT    │   LLM + Embeddings│    timelines, webhooks)   │
├────────────────┴───────────────────┴───────────────────────────┤
│                        Worker Layer                            │
│   Async job queues · AI scoring jobs · Email/notification      │
│   Dead-letter handling · Retry with exponential backoff        │
├────────────────────────────────────────────────────────────────┤
│                         Data Layer                             │
│   PostgreSQL (primary) · Redis (cache + pub/sub)               │
│   Azure Blob Storage (file uploads) · Audit log table          │
├────────────────────────────────────────────────────────────────┤
│                      Infrastructure                            │
│   Azure App Service · Docker multi-stage · GitHub Actions      │
│   Azure Key Vault · Environment isolation per tenant           │
└────────────────────────────────────────────────────────────────┘
```

### Engineering Highlights

- **Multi-tenant isolation** — each organization operates in a scoped data context; no cross-tenant data leakage by design
- **AI scoring engine** — LLM-powered project evaluation structured against custom rubrics, with output validated via JSON schema before storage
- **Real-time leaderboards** — WebSocket-driven live score updates across thousands of concurrent participants
- **Async job workers** — AI evaluation jobs decoupled from the HTTP cycle with queue-based retry and DLQ handling

### Impact

- Reduces hackathon logistics overhead by **~60%** through automated workflows
- AI evaluation delivers structured feedback in **seconds vs. hours** of manual review
- Organizer dashboards surface insights that previously required post-event data exports

**Stack:** `Next.js 14` · `NestJS` · `PostgreSQL` · `Redis` · `Azure` · `Docker` · `GitHub Actions` · `OpenAI API`

<br/>

---

<br/>

## Other Projects

<table>
<tr>
<td width="50%">

### Prospecter
**AI prospecting & lead intelligence**

**Problem:** B2B sales teams waste hours on manual lead research that produces inconsistent, low-quality data.

**Solution:** AI-driven pipeline that discovers, enriches, and scores leads automatically — delivering structured prospect profiles ready for outreach.

**Highlights:** LLM-powered enrichment · semantic similarity scoring · async processing pipeline

`Next.js` · `NestJS` · `PostgreSQL` · `LLM APIs` · `Azure` · `Docker`

</td>
<td width="50%">

### Speechy
**AI + VR public speaking trainer**

**Problem:** Public speaking anxiety is the #1 professional fear, yet there's no scalable, personalized practice environment.

**Solution:** Immersive VR environments combined with real-time AI speech analysis — feedback on pacing, filler words, confidence markers.

**Highlights:** real-time audio analysis · VR scene rendering · cross-platform (web + mobile)

`React` · `Flutter` · `Unity` · `AI Speech APIs`

</td>
</tr>
<tr>
<td width="50%">

### Agro AI
**AR + AI plant diagnostics**

**Problem:** Farmers and gardeners lack accessible tools to diagnose plant diseases, often acting too late.

**Solution:** Point your camera, get an instant diagnosis. On-device ML for offline-capable detection — native on both Android and iOS.

**Highlights:** on-device ML inference · AR overlay · cross-platform native (Compose + SwiftUI)

`Jetpack Compose` · `SwiftUI` · `NestJS` · `TFLite`

</td>
<td width="50%">

### IEEE Accounting Platform
**Multi-entity financial management**

**Problem:** IEEE student branches manage budgets across dozens of committees with no unified system — leading to audit gaps and reconciliation errors.

**Solution:** Centralized multi-tenant accounting with role-based access, automated reporting, and full audit trail.

**Highlights:** multi-entity ledger · role-scoped access · automated financial reports · containerized deployment

`Next.js` · `NestJS` · `PostgreSQL` · `Docker` · `Azure`

</td>
</tr>
</table>

<br/>

---

<br/>

## Tech Stack

<table>
<tr>
<td><strong>Core</strong></td>
<td>

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![Next.js](https://img.shields.io/badge/Next.js-000?logo=next.js&logoColor=white&style=flat-square)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white&style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white&style=flat-square)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black&style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white&style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white&style=flat-square)

</td>
</tr>
<tr>
<td><strong>AI & Data</strong></td>
<td>

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white&style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white&style=flat-square)

</td>
</tr>
<tr>
<td><strong>Mobile</strong></td>
<td>

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white&style=flat-square)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?logo=react&logoColor=black&style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white&style=flat-square)
![SwiftUI](https://img.shields.io/badge/SwiftUI-FA7343?logo=swift&logoColor=white&style=flat-square)

</td>
</tr>
<tr>
<td><strong>Infrastructure</strong></td>
<td>

![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white&style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white&style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white&style=flat-square)

</td>
</tr>
</table>

<br/>

---

<br/>

## GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=GitHackerz&show_icons=true&theme=transparent&hide_border=true&title_color=A78BFA&icon_color=A78BFA&text_color=9CA3AF" alt="GitHub Stats" height="160"/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=GitHackerz&theme=transparent&hide_border=true&ring=A78BFA&fire=A78BFA&currStreakLabel=A78BFA&sideLabels=9CA3AF&dates=6B7280" alt="GitHub Streak" height="160"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=GitHackerz&theme=react-dark&hide_border=true&bg_color=00000000&color=A78BFA&line=A78BFA&point=FFFFFF" alt="Contribution Graph" width="95%"/>
</p>

<br/>

---

<br/>

<div align="center">

## Open to the Right Collaboration

I build systems that matter — and I'm selective about what I work on.

If you're building something ambitious at the intersection of **AI, SaaS infrastructure, or developer tooling** and need someone who can own architecture end-to-end, I want to hear about it.

**Startup founder with a hard technical problem** · **CTO looking for a senior engineering partner** · **Team building something that needs to scale** — let's talk.

<br/>

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge)](https://linkedin.com/in/mohamed-habib-allah-bibani)
[![Email](https://img.shields.io/badge/Send_an_Email-EA4335?logo=gmail&logoColor=white&style=for-the-badge)](mailto:bibani.medhabiballah@gmail.com)

</div>
