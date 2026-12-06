<h1 align="center">Hi, I'm building Zuryen 👋</h1>

<p align="center">
  Full-stack developer who ships small, well-tested products end to end:
  design, backend, frontend, infrastructure and operations.
</p>

<p align="center">
  <a href="https://zuryen.de"><img src="https://img.shields.io/badge/zuryen.de-5B3FD8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="zuryen.de"></a>
  <a href="https://scheduling.zuryen.de"><img src="https://img.shields.io/badge/Scheduling-live-1F8F5F?style=for-the-badge" alt="Scheduling live"></a>
  <a href="https://lumio.zuryen.de"><img src="https://img.shields.io/badge/Lumio-live-1F8F5F?style=for-the-badge" alt="Lumio live"></a>
  <a href="https://games.zuryen.de"><img src="https://img.shields.io/badge/Games-live-1F8F5F?style=for-the-badge" alt="Games live"></a>
</p>

## Featured projects

Everything below is live. The source is private, so each project has a public
**showcase** repository with screenshots, architecture diagrams and engineering notes.

| Project | What it is | Showcase | Live |
|---|---|---|---|
| **Scheduling by Zuryen** | Booking pages with time-zone-safe availability, reminders, calendar invites and an admin panel | [Read more](https://github.com/ahmedX999/scheduling-by-zuryen-showcase) | [scheduling.zuryen.de](https://scheduling.zuryen.de) |
| **Lumio** | Exam preparation on your own course material: cited answers, practice, flashcards, mock exams | [Read more](https://github.com/ahmedX999/lumio-showcase) | [lumio.zuryen.de](https://lumio.zuryen.de) |
| **Kalima** | A word game in English, French, Russian and Arabic that runs entirely in the browser | [Read more](https://github.com/ahmedX999/kalima-showcase) | [Play](https://games.zuryen.de/kalima/) |
| **Rasma** | Multiplayer draw-and-guess where every player uses their own language | [Read more](https://github.com/ahmedX999/rasma-showcase) | [Play](https://games.zuryen.de/rasma/) |
| **Zuryen Mail** | One email API for every Zuryen app: queueing, safe retries, delivery reports | [Read more](https://github.com/ahmedX999/zuryen-mail-showcase) | n/a (API) |

## Popular repositories

<table>
<tr><td><a href="https://github.com/ahmedX999/scheduling-by-zuryen-showcase"><img src="cards/scheduling-by-zuryen-showcase.svg" alt="scheduling-by-zuryen-showcase" width="420"></a></td><td><a href="https://github.com/ahmedX999/lumio-showcase"><img src="cards/lumio-showcase.svg" alt="lumio-showcase" width="420"></a></td></tr>
<tr><td><a href="https://github.com/ahmedX999/kalima-showcase"><img src="cards/kalima-showcase.svg" alt="kalima-showcase" width="420"></a></td><td><a href="https://github.com/ahmedX999/rasma-showcase"><img src="cards/rasma-showcase.svg" alt="rasma-showcase" width="420"></a></td></tr>
<tr><td colspan="2"><a href="https://github.com/ahmedX999/zuryen-mail-showcase"><img src="cards/zuryen-mail-showcase.svg" alt="zuryen-mail-showcase" width="420"></a></td></tr>
</table>

### How they fit together

```mermaid
flowchart LR
    Home["zuryen.de<br/>front page"] --> Scheduling
    Home --> Lumio
    Home --> Games["games.zuryen.de"]
    Games --> Kalima
    Games --> Rasma
    Scheduling["Scheduling by Zuryen"] --> Mail
    Lumio --> Mail["Zuryen Mail<br/>shared email API"]
```

## Tech stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**Backend and APIs**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=for-the-badge&logo=hono&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=for-the-badge&logo=svelte&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)

**Data and AI**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/Cloudflare_D1-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)
![RAG](https://img.shields.io/badge/RAG_and_embeddings-6E40C9?style=for-the-badge)

**Cloud and DevOps**

![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Quality and testing**

![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## How I work

- **Clean boundaries.** Business rules stay free of frameworks, with tests that fail the
  build if that layering is broken.
- **Tested hard.** Coverage gates of 95% on most projects, plus browser tests for
  accessibility, layout and security headers.
- **Typed end to end.** API contracts generate the frontend types, so a mismatch is a
  compile error.
- **Privacy first.** No tracking, personal data scrubbed from error reports, and deletion
  that really deletes.
- **Multilingual by default.** Right-to-left Arabic, French, English, Russian and German
  are first-class, not an afterthought.
- **Cost-aware operations.** Small, portable deployments with documented limits and a path
  to grow.

## Find my work

- Start with the [showcase repositories](https://github.com/ahmedX999?tab=repositories&q=showcase).
- Live products: [zuryen.de](https://zuryen.de).
