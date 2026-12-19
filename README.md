<div align="center">

# Hi, I'm Shivam Rathore 👋

### Full-stack Software Engineer · React · TypeScript · Node.js · AI agents

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=21&duration=2800&pause=900&color=A3E635&center=true&vCenter=true&width=780&lines=I+build+full-stack+products%2C+end+to+end;React+%2B+TypeScript+on+the+front%2C+Node.js+%2B+MongoDB+%2B+Redis+behind;AI+agents+that+make+building+them+faster;Open+to+new+roles" alt="Animated introduction" />

[![Portfolio](https://img.shields.io/badge/3D%20Portfolio-Visit-A3E635?style=for-the-badge&logo=threedotjs&logoColor=111)](https://shivam9089.github.io/Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/shivamrathore-/)
[![Resume](https://img.shields.io/badge/Resume-PDF-8B5CF6?style=for-the-badge&logo=readdotcv&logoColor=white)](https://shivam9089.github.io/Portfolio/images/Shivam_Resume.pdf)
[![LeetCode](https://img.shields.io/badge/DSA-1500%2B%20solved-FFA116?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/shivam_rathore43/)

</div>

---

## 👨‍💻 About me

I build full-stack products — accessible React interfaces and the Node.js services behind them — and look for ways to make the engineering process itself more effective. At **SplashLearn** I shipped learning products used by hundreds of thousands of children, owning features end to end: from a product need through APIs, UI, accessibility, measurement and release.

- 🧱 **Full-stack:** React 19, TypeScript, Node.js, Express, MongoDB, PostgreSQL, Redis, BullMQ, Socket.IO
- 🤖 **GenAI:** AI agents, LangGraph, RAG with pgvector, LLM evals, MCP, Claude Code
- 📈 **Impact:** ~25% more engagement from a dashboard redesign, +20% completion from an adaptive algorithm, celebrations for 300K+ users
- 🌍 **Open source:** merged fix in [mozarkai/optics-framework](https://github.com/mozarkai/optics-framework/pull/916) (500+ ★)
- 🎓 B.Tech, Computer Science & Engineering · RKGIT · 2024 · 8.36 GPA

<details>
<summary><b>💼 Experience</b></summary>
<br>

**Software Engineer · SplashLearn (StudyPad India)** · Jan 2025 – Oct 2026
- Built user-facing web apps with React, TypeScript and Node.js, plus Express REST APIs behind frontend features.
- Redesigned the Magical Dashboard into interactive islands — **~25% more engagement**.
- Built AI agents and agentic workflows, including **SPLASH**, which generates frontend, game and backend projects from PRDs.
- Shipped an adaptive algorithm that skips similar content — **+20% completion** — with A/B tests and backward compatibility.
- Accessibility, lazy loading, asset compression and Mixpanel tracking across iPhone, iPad and desktop.

**SDE Intern · SplashLearn** · Jul 2024 – Jan 2025
- Frontend features and animations in Flutter, React and TypeScript; migrated a full screen from React to Flutter.
- Integrated REST and GraphQL APIs; CI/CD with Jenkins.

</details>

## 🚀 Featured builds

### [DeskFlow](https://github.com/shivam9089/deskflow) — multi-tenant helpdesk SaaS · [Live demo](https://deskflow-black.vercel.app)
Shared inbox for teams, a portal for customers and real-time updates for everyone, with SLA tracking, analytics and AI triage.
- Tenant isolation enforced by a Mongoose plugin, so a missing `orgId` filter fails in tests instead of leaking data
- Refresh-token rotation with reuse detection; BullMQ queues for email, AI and per-ticket SLA jobs
- Socket.IO with the Redis adapter for multi-instance real time; one set of Zod schemas for the API, forms and OpenAPI docs
- 92% API test coverage in CI

`React 19` `TypeScript` `Node.js` `Express 5` `MongoDB` `Redis` `BullMQ` `Socket.IO` `Zod` `Docker` `GitHub Actions`

### [Design-to-Code](https://github.com/shivam9089/design-to-code) — self-correcting AI agent · [Watch replays](https://shivam9089.github.io/design-to-code/)
Upload a UI screenshot. An agent writes React + Tailwind for it, renders it in a sandbox, compares it with the screenshot pixel by pixel and patches the differences in a loop.
- Visual score from SSIM, pixel match and LLM critique, with best-snapshot revert and cost budgets
- Claude, GPT and Gemini behind one interface with fallbacks; hybrid RAG with pgvector
- Generated code runs offline in a sandboxed iframe; every LLM call traced in Langfuse

`Python` `FastAPI` `LangGraph` `pgvector` `Postgres` `React 19` `SSE` `Playwright` `Langfuse`

### Orbit Board — real-time collaborative Kanban · [Open the live app](https://orbit-board-seven.vercel.app)
Workspaces, boards, drag and drop, comments, invites and live presence, secured in the database with Postgres row-level security.
- Realtime events invalidate React Query data, so clients never drift from the database
- Hashed, email-bound, single-use invites enforced in SQL

`React 19` `TypeScript` `Vite` `Supabase` `Postgres RLS` `Realtime` `TanStack Query`

> ✨ See all three as interactive case studies, with architecture diagrams, in my **[3D portfolio](https://shivam9089.github.io/Portfolio/)** — built with Three.js and custom shaders.

## 🛠️ Toolkit

<div align="center">

**Frontend**<br>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Backend & data**<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**GenAI & automation**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Claude](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![RAG](https://img.shields.io/badge/RAG%20%C2%B7%20pgvector-111827?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-111827?style=flat-square)

**Testing & delivery**<br>
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

<details>
<summary><b>📊 GitHub at a glance</b> · click to expand</summary>
<br>

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=shivam9089&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shivam9089&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />

[![GitHub Streak](https://streak-stats.demolab.com?user=shivam9089&hide_border=true&theme=transparent)](https://git.io/streak-stats)

</div>

</details>

---

<div align="center">

### Let's build something worth remembering ✨
*Always happy to talk about full-stack engineering, real-time systems and practical AI.*

[Portfolio](https://shivam9089.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/shivamrathore-/) · [Resume](https://shivam9089.github.io/Portfolio/images/Shivam_Resume.pdf)

</div>
