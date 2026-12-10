<img src="assets/banner.svg" width="100%" alt="Zarish Nasir, Backend Developer: Python, Django, PostgreSQL and API development" />

<p align="center">
  <a href="https://www.linkedin.com/in/zarish-nasir-43160a430"><img src="https://img.shields.io/badge/LinkedIn-1e293b?style=flat-square&logo=linkedin&logoColor=a5b4fc" alt="LinkedIn" /></a>
  <a href="mailto:zarishnasir12345@gmail.com"><img src="https://img.shields.io/badge/zarishnasir12345@gmail.com-1e293b?style=flat-square&logo=gmail&logoColor=a5b4fc" alt="Email" /></a>
  <a href="https://zarish-nasir12.alwaysdata.net/bugnova/"><img src="https://img.shields.io/badge/BugNova_live-1e293b?style=flat-square&logo=django&logoColor=a5b4fc" alt="BugNova live app" /></a>
  <a href="https://zarish-nasir12.alwaysdata.net/"><img src="https://img.shields.io/badge/BookMark_live-1e293b?style=flat-square&logo=django&logoColor=a5b4fc" alt="BookMark live app" /></a>
</p>

## About

I'm a Software Engineering graduate (GIFT University, 2026) focused on backend development with Python, Django and PostgreSQL. I design relational schemas, build JSON APIs with authentication and project-level permissions, and write business workflows that stay correct when two requests arrive at once.

I started out building React and Node.js applications, so I know what a frontend needs from an API. I've since moved my focus to the backend, and I'm going deeper into database performance, testing and system design.

**Open to junior Backend, Python or Django roles and internships.**

---

## Featured backend projects

### [BugNova](https://github.com/zarishnasir123/bugnova): bug triage and release readiness system

A Django and PostgreSQL backend that moves bugs through triage, development and independent QA, and only lets a release ship when every bug in it has a verified fix.

[Live app](https://zarish-nasir12.alwaysdata.net/bugnova/) · [Swagger API docs](https://zarish-nasir12.alwaysdata.net/bugnova/api/docs/) · [Source](https://github.com/zarishnasir123/bugnova)

![Python](https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=FFD43B)
![Django](https://img.shields.io/badge/Django-1e293b?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1e293b?style=flat-square&logo=postgresql&logoColor=6DA6E8)
![JWT](https://img.shields.io/badge/JWT-1e293b?style=flat-square&logo=jsonwebtokens&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-1e293b?style=flat-square&logo=openapiinitiative&logoColor=86E35B)
![React](https://img.shields.io/badge/React_+_TypeScript-1e293b?style=flat-square&logo=react&logoColor=61DAFB)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zarishnasir123/bugnova"><img src="https://raw.githubusercontent.com/zarishnasir123/bugnova/main/docs/screenshots/project-overview.png" alt="BugNova project overview with issue totals and trend charts" /></a>
</td>
<td width="50%" valign="top">
<ul>
<li><b>Controlled workflow:</b> five bug states, role-checked transitions and an audit event for every change</li>
<li><b>Concurrency-safe:</b> <code>select_for_update()</code> row locks inside transactions, with stale QA decisions rejected by <code>409</code></li>
<li><b>Release gate:</b> one aggregate query returns readiness and a coded list of blockers</li>
<li><b>Secure auth:</b> 15-minute access tokens, rotating refresh tokens stored as digests, session revoked on replay</li>
<li><b>Measured analytics:</b> release stats cut from 53 SQL statements to 3 in a local 10,000-bug benchmark</li>
<li><b>185 backend test cases</b>, including race-condition tests</li>
</ul>
</td>
</tr>
</table>

### [BookMark Management System](https://github.com/zarishnasir123/bookmark-management-system): links with notes, tags and a JSON API

A Django app where users save, organize and share links, with the same features available through a browser UI and a JWT-authenticated JSON API.

[Live demo](https://zarish-nasir12.alwaysdata.net/) · [API reference](https://github.com/zarishnasir123/bookmark-management-system/blob/main/backend/API.md) · [Source](https://github.com/zarishnasir123/bookmark-management-system)

![Python](https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=FFD43B)
![Django](https://img.shields.io/badge/Django-1e293b?style=flat-square&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=7DB9E8)
![JWT](https://img.shields.io/badge/JWT-1e293b?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_%28rate_limits%29-1e293b?style=flat-square&logo=redis&logoColor=FF6B6B)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zarishnasir123/bookmark-management-system"><img src="https://raw.githubusercontent.com/zarishnasir123/bookmark-management-system/main/screenshots/dashboard.png" alt="BookMark dashboard with totals, recent bookmarks and top categories" /></a>
</td>
<td width="50%" valign="top">
<ul>
<li><b>One service layer, two entry points:</b> the HTML views and the API share validation and ownership rules</li>
<li><b>Data isolation:</b> every private query is scoped to its owner, and other users' items return <code>404</code></li>
<li><b>Token safety:</b> single-use refresh tokens, a blacklist, and a token version that logs out every device after a password change</li>
<li><b>Fixed query counts:</b> tests assert lists load in a constant number of queries, whatever their size</li>
<li><b>280 test cases</b>, mapped to the project's requirements</li>
</ul>
</td>
</tr>
</table>

### More projects

| Project | What it shows | Stack |
|---|---|---|
| [QR Studio](https://github.com/zarishnasir123/Django-QR-Code-Generator) | QR generation and OpenCV decoding, a private per-browser history through a signed cookie without accounts | Django · OpenCV · Pillow |
| [LawFlow](https://github.com/zarishnasir123/LawFlow) | Final-year project: court case platform with four roles, JWT with refresh cookies, WebSocket chat, payments and CI | Node.js · Express · PostgreSQL · React · TypeScript |
| [Django Practice](https://github.com/zarishnasir123/Django-Practice) | 110 documented chapters, from custom auth and class-based views to ORM optimization ([18 → 2 queries](https://github.com/zarishnasir123/Django-Practice/tree/main/Ch100)) and Django Silk | Django |
| [Jarvis](https://github.com/zarishnasir123/Python_Project1_JARVIS) | A Python voice assistant that calls external AI and data APIs | Python |

---

## Backend engineering in practice

| Capability | How I've implemented it |
|---|---|
| Token lifecycle | Short-lived access tokens, rotating refresh tokens, replay detection and per-session logout ([BugNova](https://github.com/zarishnasir123/bugnova/blob/main/backend/accounts/refresh_tokens.py)) |
| Project-level authorization | Lead, Developer and QA roles per project, read from the database on every request |
| Transactional workflows | Service functions that lock rows, re-check permissions and write audit events in one transaction |
| Concurrency | Row-level locking, stale-request rejection, and tests that run competing requests |
| Relational modeling | Check and unique constraints that keep invalid states out of the database |
| Query performance | `select_related`, conditional aggregation, composite indexes and query-count tests |
| API design and docs | Plain Django JSON APIs with one error format, request IDs, OpenAPI and Swagger UI |
| Hardening | Rate limits, request size limits, secure production settings and redacted logs |

---

## Tech stack

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=FFD43B)
![SQL](https://img.shields.io/badge/SQL-1e293b?style=flat-square&logo=postgresql&logoColor=6DA6E8)
![JavaScript](https://img.shields.io/badge/JavaScript-1e293b?style=flat-square&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-1e293b?style=flat-square&logo=typescript&logoColor=6FA8DC)

**Backend**<br/>
![Django](https://img.shields.io/badge/Django-1e293b?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-1e293b?style=flat-square&logo=nodedotjs&logoColor=6CC24A)
![Express](https://img.shields.io/badge/Express-1e293b?style=flat-square&logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-1e293b?style=flat-square&logo=jsonwebtokens&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI_/_Swagger-1e293b?style=flat-square&logo=swagger&logoColor=85EA2D)
![WebSockets](https://img.shields.io/badge/WebSockets-1e293b?style=flat-square&logo=socketdotio&logoColor=white)

**Databases**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1e293b?style=flat-square&logo=postgresql&logoColor=6DA6E8)
![SQLite](https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=7DB9E8)
![MySQL](https://img.shields.io/badge/MySQL-1e293b?style=flat-square&logo=mysql&logoColor=5D9FD6)
![MongoDB](https://img.shields.io/badge/MongoDB-1e293b?style=flat-square&logo=mongodb&logoColor=47A248)
![Supabase](https://img.shields.io/badge/Supabase-1e293b?style=flat-square&logo=supabase&logoColor=3ECF8E)

**Testing**<br/>
![Django tests](https://img.shields.io/badge/Django_test_runner-1e293b?style=flat-square&logo=django&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-1e293b?style=flat-square&logo=pytest&logoColor=0A9EDC)
![Playwright](https://img.shields.io/badge/Playwright-1e293b?style=flat-square&logo=playwright&logoColor=2EAD33)
![Vitest](https://img.shields.io/badge/Vitest-1e293b?style=flat-square&logo=vitest&logoColor=FCC72B)

**Frontend (complementary)**<br/>
![React](https://img.shields.io/badge/React-1e293b?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native_%28Expo%29-1e293b?style=flat-square&logo=expo&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1e293b?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![HTML5](https://img.shields.io/badge/HTML5-1e293b?style=flat-square&logo=html5&logoColor=F16529)
![CSS3](https://img.shields.io/badge/CSS3-1e293b?style=flat-square&logo=css&logoColor=6FA8DC)

**Tools and deployment**<br/>
![Git](https://img.shields.io/badge/Git-1e293b?style=flat-square&logo=git&logoColor=F05032)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1e293b?style=flat-square&logo=githubactions&logoColor=5FA9F2)
![Postman](https://img.shields.io/badge/Postman-1e293b?style=flat-square&logo=postman&logoColor=FF6C37)
![pgAdmin](https://img.shields.io/badge/pgAdmin-1e293b?style=flat-square&logo=postgresql&logoColor=6DA6E8)
![VS Code](https://img.shields.io/badge/VS_Code-1e293b?style=flat-square&logo=visualstudiocode&logoColor=3FA9F5)
![alwaysdata](https://img.shields.io/badge/alwaysdata-1e293b?style=flat-square)
![PythonAnywhere](https://img.shields.io/badge/PythonAnywhere-1e293b?style=flat-square&logo=pythonanywhere&logoColor=a5b4fc)
![Gunicorn](https://img.shields.io/badge/Gunicorn-1e293b?style=flat-square&logo=gunicorn&logoColor=3DBA8A)

---

## Frontend and full-stack background

Before focusing on the backend, I built frontend and full-stack apps. That experience helps me design APIs that are easy to consume, think through client-server flows end to end, and ship complete applications.

| Project | Stack |
|---|---|
| [LawFlow](https://github.com/zarishnasir123/LawFlow): React dashboards for clients, lawyers and admins | React 19 · TypeScript · TanStack Query |
| [BurgerBliss](https://github.com/zarishnasir123/BurgerBliss-): restaurant ordering web app | React · Express · MongoDB |
| [BurgaBliss Mobile](https://github.com/zarishnasir123/BurgaBliss-Mobile-App): mobile ordering app | React Native · Expo · Firebase |
| [Pokémon Explorer](https://github.com/zarishnasir123/pokemon-explorer): browse stats from a public API | React |

---

## Learning next

These are on my roadmap. I haven't used them in a project yet.

`Django REST Framework` · `Docker` · `CI/CD pipelines` · `Cloud deployment` · `Redis caching` · `Celery` · `RabbitMQ` · `Elasticsearch` · `Kafka` · `Event-driven architecture` · `System design` · `Observability`

---

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile/stats-dark.svg" />
  <img src="profile/stats-light.svg" alt="GitHub activity: total commits, pull requests and merged pull requests" />
</picture>

---

<p align="center">
  <a href="https://github.com/zarishnasir123">GitHub</a> ·
  <a href="https://www.linkedin.com/in/zarish-nasir-43160a430">LinkedIn</a> ·
  <a href="mailto:zarishnasir12345@gmail.com">zarishnasir12345@gmail.com</a>
</p>
