<!-- A custom, self-contained profile. All artwork lives in assets/. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img width="100%" alt="Mohamed Habib Allah Bibani, software architect, AI engineer and SaaS founder" src="assets/header-dark.svg">
</picture>

<p align="center">
  <a href="https://habib-bibani.vercel.app"><img src="assets/portfolio.svg" height="34" alt="Portfolio"></a>
  <a href="https://tn.linkedin.com/in/habib-bibani"><img src="assets/linkedin.svg" height="34" alt="LinkedIn"></a>
  <a href="mailto:bibani.medhabiballah@gmail.com"><img src="assets/email.svg" height="34" alt="Email"></a>
</p>

I’m an **AI engineer, software architect, and SaaS founder**. I build AI systems end to end, from LLM workflows, embeddings, and background jobs to the APIs and interfaces where people review the results.

## Products in progress

<table width="100%">
<tr>
<td width="50%" valign="top">
<a href="https://avyloai.com/"><img src="assets/avylo-architecture.webp" width="100%" alt="Avylo AI architecture map with components, dependencies, and an inspector in the sample FleetOps project"></a>
<h3><a href="https://avyloai.com/">Avylo AI</a></h3>
<p><strong>AI architecture intelligence for software teams and coding agents.</strong></p>
<p>When requirements shift, architecture diagrams and decision notes drift apart. I’m building Avylo to connect them in one versioned model. Its AI proposes decisions against product context, while engineers approve every change. Coding agents can read that approved context over <strong>MCP</strong>.</p>
<p><strong>Engineering:</strong> Next.js architecture canvas · NestJS domain API · PostgreSQL revisioned model · Redis workflows · Python AI services · MCP agent access</p>
</td>
<td width="50%" valign="top">
<a href="https://peaxis.com/hire?lang=en"><img src="assets/peaxis-hiring-workspace.webp" width="100%" alt="Peaxis Hire dashboard with demo jobs, candidates, hiring stages, and AI insights"></a>
<h3><a href="https://peaxis.com/hire?lang=en">Peaxis</a></h3>
<p><strong>AI-assisted hiring with evidence recruiters can inspect.</strong></p>
<p>Recruiters need to understand what an AI assessment is based on. Peaxis extracts evidence from CVs, links assessments back to their sources, and keeps the hiring decision with the recruiter. Long-running AI work runs outside the request path so document processing does not hold up the workspace.</p>
<p><strong>Engineering:</strong> Next.js hiring workspace · NestJS tenant-aware API · FastAPI extraction service · BullMQ and Redis job queue · PostgreSQL and pgvector evidence search</p>
</td>
</tr>
</table>

## Engineering across teams

<table width="100%">
<tr>
<td width="50%" valign="top"><h3>Hackini</h3><p><strong>Technical Lead & Software Engineer</strong></p><p>Led the platform engineering behind hackathon operations, from project submissions and evaluation to event administration. NestJS and PostgreSQL model the workflows; Redis and Socket.IO carry live scoring updates.</p><code>NestJS</code> <code>PostgreSQL</code> <code>Redis</code> <code>Socket.IO</code></td>

</tr>
<tr>
<td colspan="2" valign="top"><h3>Personal OS</h3><p><strong>Personal engineering project</strong></p><p>Designed a multi-tenant operating workspace for independent founders and consultants. Next.js handles the work surface, Fastify exposes the API, BullMQ and Redis process background tasks, and PostgreSQL keeps operational records together.</p><code>Next.js</code> <code>Fastify</code> <code>BullMQ</code> <code>Redis</code> <code>PostgreSQL</code></td>
</tr>
</table>

## IEEE Tunisia · New Initiatives Coordinator

I contributed to software across IEEE Tunisia’s finance, events, talent, and partner operations.

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3>Units Accounting Platform</h3>
<p>Financial operations shaped around IEEE units. Role- and unit-scoped access supports expense workflows, balances, and reporting.</p>
<p><code>Next.js</code> <code>NestJS</code> <code>PostgreSQL</code> <code>Prisma</code></p>
</td>
<td width="50%" valign="top">
<h3>TalentHub</h3>
<p>Connects projects, teams, and deliverables with GitHub activity that project owners can review and verify.</p>
<p><code>Next.js</code> <code>NestJS</code> <code>PostgreSQL</code> <code>GitHub OAuth</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Event Intelligence</h3>
<p>Event validation, classification, analytics, and scheduled reporting for IEEE activities.</p>
<p><code>Validation</code> <code>Analytics</code> <code>Reporting</code></p>
</td>
<td width="50%" valign="top">
<h3>Invoice Validation</h3>
<p>AI-assisted document analysis and structured invoice review.</p>
<p><code>Document analysis</code> <code>AI</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>Partnership Hub</h3>
<p>A shared platform for IEEE partnership records and coordination workflows.</p>
<p><code>Partner operations</code></p>
</td>
<td width="50%" valign="top">
<h3>TAC Website &amp; CMS</h3>
<p>Modular page editing and publishing for the Technical Activities Committee.</p>
<p><code>Payload</code> <code>Next.js</code></p>
</td>
</tr>
</table>

## Open source & tools

<table width="100%">
<tr>
<td width="50%" valign="top"><h3><a href="https://github.com/GitHackerz/omarchy-developer-workspace">Omarchy Developer Workspace ↗</a></h3><p>I built a native Omarchy control panel for the daily development loop: find a project, open its editor or terminal, launch Codex or Claude in the correct folder, then inspect its containers and listening ports. QML and Quickshell drive the interface; Python connects it to local Linux services.</p><code>QML</code> <code>Quickshell</code> <code>Python</code> <code>Docker</code></td>
<td width="50%" valign="top"><h3><a href="https://github.com/GitHackerz/UsagePilot">UsagePilot ↗</a></h3><p>Built a cross-platform desktop tracker that records application and window usage locally. Rust handles native tracking, Tauri provides the desktop shell, and SQLite stores history on-device.</p><code>Rust</code> <code>Tauri</code> <code>SQLite</code></td>
</tr>
<tr>
<td valign="top"><h3><a href="https://github.com/GitHackerz/iastam-checkin">IASTAM Check-in ↗</a></h3><p>Built a complete conference check-in flow: staff scan participant QR codes in Flutter, an Express API validates session check-ins, and a Next.js admin dashboard manages attendance records backed by MongoDB.</p><code>Flutter</code> <code>Next.js</code> <code>Express</code> <code>MongoDB</code></td>
<td valign="top"><h3><a href="https://github.com/GitHackerz/MissionLab">MissionLab ↗</a></h3><p>Owned the interactive 3D workstream for our team’s Mars simulator. React Three Fiber and Three.js render habitat modules, terrain, storm effects, and equipment status directly from the simulation state.</p><code>Three.js</code> <code>React Three Fiber</code> <code>TypeScript</code></td>
</tr>
</table>

[Explore all repositories →](https://github.com/GitHackerz?tab=repositories)

## Technologies I work with

<p><strong>AI &amp; data</strong><br><code>Python</code> <code>LLMs</code> <code>Embeddings</code> <code>RAG</code> <code>Agents</code> <code>FastAPI</code> <code>pgvector</code></p>
<p><strong>Application engineering</strong><br><code>TypeScript</code> <code>Next.js</code> <code>React</code> <code>NestJS</code> <code>Fastify</code> <code>Prisma</code></p>
<p><strong>Systems &amp; delivery</strong><br><code>PostgreSQL</code> <code>Redis</code> <code>BullMQ</code> <code>Docker</code> <code>Azure</code> <code>Linux</code> <code>GitHub Actions</code></p>

## GitHub

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=GitHackerz&amp;theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=GitHackerz&amp;theme=github" alt="GitHub contribution summary and activity over the last year" width="700" style="display:block;max-width:100%;height:auto;margin:0 auto">
  </picture>
  <br>
  <img src="https://img.shields.io/github/followers/GitHackerz?style=flat&amp;label=followers" alt="Live count of GitHub followers">
  <img src="https://komarev.com/ghpvc/?username=GitHackerz&amp;style=flat&amp;label=profile%20views" alt="GitHub profile view counter">
</div>
---

<p align="center"><strong>Open to engineering, AI product and technical leadership opportunities.</strong><br><a href="mailto:bibani.medhabiballah@gmail.com">Get in touch</a></p>
