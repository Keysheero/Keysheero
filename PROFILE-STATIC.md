<!-- Generated from README.md. Edit the source, then run scripts/build-static-profile.cjs. -->
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/hero-mobile-light-static.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-mobile-static.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light-static.svg">
  <img src="assets/hero-static.svg" width="100%" alt="Kirill Belyakov / Keysheero — Python backend developer. Almaty, Kazakhstan.">
</picture>

I write Python backends and Telegram apps. My main project is **SchoolPro**, an exam-prep platform I've been building and maintaining since May 2025.

[Email](mailto:kbelakov88@gmail.com) · [Telegram](https://t.me/keysheero) · [Projects](#projects) · [Stack](#stack) · [Activity](#github-activity) · [Enable animation](README.md)

Open to remote work and relocation. Russian C2 · English B2.

<p>
  <a href="resume/Kirill_Belyakov_Resume_EN.pdf"><picture><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/resume-en-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/resume-en-mobile.svg"><source media="(prefers-color-scheme: light)" srcset="assets/resume-en-light.svg"><img src="assets/resume-en.svg" width="49%" alt="Resume in English (PDF)"></picture></a>
  <a href="resume/Kirill_Belyakov_Resume_RU.pdf"><picture><source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/resume-ru-mobile-light.svg"><source media="(max-width: 600px)" srcset="assets/resume-ru-mobile.svg"><source media="(prefers-color-scheme: light)" srcset="assets/resume-ru-light.svg"><img src="assets/resume-ru.svg" width="49%" alt="Резюме на русском (PDF)"></picture></a>
</p>

## Projects

### SchoolPro

A Telegram platform for UNT exam prep. I'm the sole developer: backend, database, deployment and maintenance.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/proof-mobile-light.svg">
  <source media="(max-width: 600px)" srcset="assets/proof-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/proof-light.svg">
  <img src="assets/proof.svg" width="100%" alt="SchoolPro: 100+ paying subscribers, 5 user roles, in production since May 2025.">
</picture>

- Homework, quizzes and student progress, with separate interfaces for five roles.
- Redis caches role lookups; Google Sheets sync lets staff update course content.
- PostgreSQL migrations with backups and rollback plans.

**Python · aiogram · PostgreSQL · SQLAlchemy · Redis · Docker**

<details>
<summary>How a request moves through SchoolPro</summary>

<br>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/flow-mobile-light-static.svg">
  <source media="(max-width: 600px)" srcset="assets/flow-mobile-static.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/flow-light-static.svg">
  <img src="assets/flow-static.svg" width="100%" alt="SchoolPro request flow: Telegram event → role middleware with Redis cache → domain services → SQLAlchemy and PostgreSQL. Illustration, not live traffic.">
</picture>

Role checks happen in middleware. Domain services handle quizzes, homework and progress; SQLAlchemy handles database access.

</details>

### hh_mogger

A Telegram Mini App for job searches. It fetches vacancies from hh.ru, scores matches locally, then generates cover letters for relevant vacancies. Applications are rate-limited.

**Python · React · TypeScript · hh.ru API · OAuth**

### ANOMIA

A released visual novel with turn-based combat and save migrations. I also built a Python pipeline for generating assets with ComfyUI, reviewing contact sheets and adding approved images to the game. Available on itch.io and Patreon, with an English translation.

**Python · ComfyUI**

The repositories are private: client work and commercial projects. I can discuss the architecture and share code where permitted.

## Stack

| | Tools I use |
| :--- | :--- |
| Backend | Python, asyncio, aiogram, FastAPI |
| Data | PostgreSQL, SQLAlchemy, Alembic, Redis |
| Deployment & testing | Docker, Linux, Git, pytest |
| Frontend | React, TypeScript, Telegram Mini Apps |

## GitHub activity

<a href="https://github.com/Keysheero?tab=overview">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/activity-mobile-light.svg">
    <source media="(max-width: 600px)" srcset="assets/activity-mobile.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/activity-light.svg">
    <img src="assets/activity.svg" width="100%" alt="GitHub activity: 383 contributions on 58 active days, 2025-12-23 to 2026-12-22. Updated 2026-12-22.">
  </picture>
</a>

<sub>Activity visible on my public profile · updated daily.</sub>

---

[kbelakov88@gmail.com](mailto:kbelakov88@gmail.com) · Almaty, Kazakhstan
