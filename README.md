<a href="https://github.com/zarishnasir123/TrackPulse/blob/main/docs/high-level-design.md"><img src="assets/banner.svg" width="100%" alt="Zarish Nasir, Backend Developer: Python, Django, PostgreSQL, Apache Kafka and API development" /></a>

<p align="center">
  <a href="https://www.linkedin.com/in/zarish-nasir-43160a430"><img src="https://img.shields.io/badge/LinkedIn-1e293b?style=flat-square&logo=linkedin&logoColor=a5b4fc" alt="LinkedIn" /></a>
  <a href="mailto:zarishnasir12345@gmail.com"><img src="https://img.shields.io/badge/zarishnasir12345@gmail.com-1e293b?style=flat-square&logo=gmail&logoColor=a5b4fc" alt="Email" /></a>
  <a href="https://zarish-nasir12.alwaysdata.net/bugnova/"><img src="https://img.shields.io/badge/BugNova_live-1e293b?style=flat-square&logo=django&logoColor=a5b4fc" alt="BugNova live app" /></a>
  <a href="https://zarish-nasir12.alwaysdata.net/"><img src="https://img.shields.io/badge/BookMark_live-1e293b?style=flat-square&logo=django&logoColor=a5b4fc" alt="BookMark live app" /></a>
</p>

## About

I'm Zarish Nasir, a Software Engineering graduate (GIFT University, 2026) and Backend Developer focused on Python, Django and PostgreSQL.

I build secure APIs, relational data models and reliable business workflows, with a focus on authentication, data integrity, concurrency and query performance.

I recently learned Apache Kafka by building [TrackPulse](https://github.com/zarishnasir123/TrackPulse), a delivery tracking platform that runs on a local three-broker cluster. It is my first event-driven project.

I'm currently studying Django REST Framework (DRF).

**Open to Backend Engineer, Backend Developer, Python/Django Developer and Associate Software Engineer roles.**

## Core stack

![Python](https://img.shields.io/badge/Python-1e293b?style=for-the-badge&logo=python&logoColor=FFD43B)
![Django](https://img.shields.io/badge/Django-1e293b?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1e293b?style=for-the-badge&logo=postgresql&logoColor=6DA6E8)
![SQL](https://img.shields.io/badge/SQL-1e293b?style=for-the-badge&logo=postgresql&logoColor=a5b4fc)
![REST APIs](https://img.shields.io/badge/REST_APIs-1e293b?style=for-the-badge&logo=openapiinitiative&logoColor=86E35B)
![Git](https://img.shields.io/badge/Git-1e293b?style=for-the-badge&logo=git&logoColor=F05032)
![GitHub](https://img.shields.io/badge/GitHub-1e293b?style=for-the-badge&logo=github&logoColor=white)

**Recently learned, used in TrackPulse**<br/>
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-1e293b?style=flat-square&logo=apachekafka&logoColor=white)
![Django Channels](https://img.shields.io/badge/Django_Channels-1e293b?style=flat-square&logo=django&logoColor=white)

**Also used**<br/>
![JWT](https://img.shields.io/badge/JWT-1e293b?style=flat-square&logo=jsonwebtokens&logoColor=white)
![OpenAPI / Swagger](https://img.shields.io/badge/OpenAPI_%2F_Swagger-1e293b?style=flat-square&logo=swagger&logoColor=85EA2D)
![SQLite](https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=7DB9E8)
![MySQL](https://img.shields.io/badge/MySQL-1e293b?style=flat-square&logo=mysql&logoColor=5D9FD6)
![Redis](https://img.shields.io/badge/Redis-1e293b?style=flat-square&logo=redis&logoColor=FF6B6B)
![Node.js](https://img.shields.io/badge/Node.js-1e293b?style=flat-square&logo=nodedotjs&logoColor=6CC24A)
![Express](https://img.shields.io/badge/Express-1e293b?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-1e293b?style=flat-square&logo=mongodb&logoColor=47A248)
![WebSockets](https://img.shields.io/badge/WebSockets-1e293b?style=flat-square&logo=socketdotio&logoColor=white)

**Testing and tools:** Django test runner · pytest · Playwright · GitHub Actions · cURL · pgAdmin<br/>
**Deployment and platforms:** alwaysdata · PythonAnywhere · Gunicorn · WhiteNoise · Supabase

## Featured projects

### [TrackPulse](https://github.com/zarishnasir123/TrackPulse): real-time delivery and fleet tracking

My newest project, started in December 2026. A customer places an order, the system finds a nearby rider, and the customer follows the delivery live on a map. It runs locally and has no public demo, because the full stack needs about 4 GB of memory.

[High-level design](https://github.com/zarishnasir123/TrackPulse/blob/main/docs/high-level-design.md) · [Low-level design](https://github.com/zarishnasir123/TrackPulse/blob/main/docs/low-level-design.md) · [What I learned](https://github.com/zarishnasir123/TrackPulse/blob/main/docs/what-i-learned.md) · [Screenshots](https://github.com/zarishnasir123/TrackPulse/tree/main/docs/screenshots) · [Source](https://github.com/zarishnasir123/TrackPulse)<br/>
`Python` `Django` `PostgreSQL` `Kafka` `Redis` `Django Channels` `React + TypeScript`

- **Transactional outbox:** order and delivery events are saved in the same PostgreSQL transaction as the data, then a worker publishes them to Kafka, so they are not lost if Kafka is down
- **Duplicate-safe consumers:** each consumer group records handled business events in the same transaction as its work, so a repeated event is skipped
- **Failure handling:** failed events are retried, then moved to a dead-letter topic, where an admin can replay them
- **Live tracking:** rider positions go through Kafka and Redis to the customer's map over WebSockets
- **Safe rider assignment:** row locks and partial unique constraints stop a rider from being reserved for two orders at once
- **481 backend test cases**, including race tests with real threads

<img src="https://raw.githubusercontent.com/zarishnasir123/TrackPulse/main/docs/screenshots/01-hero-live-tracking.jpg" width="100%" alt="TrackPulse live tracking page with the rider's route on a map and the delivery steps" />

### [BugNova](https://github.com/zarishnasir123/bugnova): bug triage and release readiness

A Django and PostgreSQL backend for bug triage and independent QA. It blocks release approval until every selected bug has a successfully verified fix.

[Live demo](https://zarish-nasir12.alwaysdata.net/bugnova/) · [Swagger API](https://zarish-nasir12.alwaysdata.net/bugnova/api/docs/) · [Architecture](https://github.com/zarishnasir123/bugnova#architecture) · [Test suite](https://github.com/zarishnasir123/bugnova#tests) · [Benchmark report](https://github.com/zarishnasir123/bugnova/blob/main/backend/docs/analytics-performance.md) · [Source](https://github.com/zarishnasir123/bugnova)<br/>
`Python` `Django` `PostgreSQL` `JWT` `React + TypeScript`

- **Controlled workflow:** five role-checked bug states, an audit event for every change, and QA by someone other than the developer who submitted the fix
- **Concurrency-safe:** `select_for_update()` row locks inside transactions, and QA decisions about an outdated fix attempt are rejected with `409`
- **Token security:** rotating refresh tokens stored as digests, where reusing an old token revokes the session
- **Query optimization:** release analytics went from 53 SQL statements to 3 in a documented local benchmark (median request about 294 ms → 42 ms at 10,000 bugs)
- **185 backend test cases**, including concurrent-request tests

<img src="https://raw.githubusercontent.com/zarishnasir123/bugnova/main/docs/screenshots/project-overview.png" width="100%" alt="BugNova project overview with issue totals, open-issue trend and QA activity" />

### [BookMark Management System](https://github.com/zarishnasir123/bookmark-management-system): links, notes and a JSON API

A deployed Django app for saving, organizing and sharing links, with the same features in a browser UI and a JWT-authenticated JSON API.

[Live demo](https://zarish-nasir12.alwaysdata.net/) · [API reference](https://github.com/zarishnasir123/bookmark-management-system/blob/main/backend/API.md) · [Architecture](https://github.com/zarishnasir123/bookmark-management-system/blob/main/backend/ARCHITECTURE.md) · [Test suite](https://github.com/zarishnasir123/bookmark-management-system/blob/main/backend/TESTS.md) · [Source](https://github.com/zarishnasir123/bookmark-management-system)<br/>
`Python` `Django` `SQLite` `JWT`

- **One service layer for two entry points:** the HTML views and the API share validation and ownership rules
- **Data isolation:** private queries are scoped to their owner, so other users' items return `404`
- **Token safety:** single-use refresh tokens, a blacklist, and a token version that signs out every device after a password change
- **280 test cases** mapped to the requirements, including fixed query-count checks

<img src="https://raw.githubusercontent.com/zarishnasir123/bookmark-management-system/main/screenshots/dashboard.png" width="100%" alt="BookMark dashboard with totals, recent bookmarks and top categories" />

## Backend engineering in practice

| Area | What I applied | Where |
|---|---|---|
| Authentication | JWT, refresh token rotation, reuse protection | All three projects |
| Access control | Role-based access | TrackPulse, BugNova |
| Data and consistency | Relational modelling, database constraints, transactions | All three projects |
| Concurrency | Row locks, tests with simultaneous requests or threads | TrackPulse, BugNova |
| Event-driven messaging | Kafka, transactional outbox, idempotent consumers, dead-letter topics | TrackPulse |
| API quality | Input validation, consistent JSON errors, API documentation | All three projects |
| Testing | Automated backend test suites | All three projects |
| Deployment | Live public demos | BugNova, BookMark |

## More projects

- **[LawFlow](https://github.com/zarishnasir123/LawFlow):** final-year project. A court case platform with four roles, JWT with refresh cookies, WebSocket chat and payments (Node.js, Express, PostgreSQL).
- **[QR Studio](https://github.com/zarishnasir123/Django-QR-Code-Generator):** QR generation and OpenCV decoding, with a private per-browser history through a signed cookie (Django, OpenCV).
- **[Django Practice](https://github.com/zarishnasir123/Django-Practice):** 110 documented Django topics, from custom auth to ORM optimization ([18 → 2 queries](https://github.com/zarishnasir123/Django-Practice/tree/main/Ch100)) and request profiling.

## Additional technologies

JavaScript · TypeScript · React · React Native (Expo) · Tailwind CSS · HTML · CSS

Used in the [TrackPulse](https://github.com/zarishnasir123/TrackPulse) and [BugNova](https://github.com/zarishnasir123/bugnova) frontends, [LawFlow](https://github.com/zarishnasir123/LawFlow), [BurgerBliss](https://github.com/zarishnasir123/BurgerBliss-), [BurgaBliss Mobile](https://github.com/zarishnasir123/BurgaBliss-Mobile-App) and [Pokémon Explorer](https://github.com/zarishnasir123/pokemon-explorer).

## Currently learning

**Studying now:** `Django REST Framework (DRF)`<br/>
**Also exploring:** `Docker` · `Redis caching and Celery` · `System design`
