# DevHub — Unified Microservices & Event-Driven Platform

DevHub is a unified full-stack workspace that hosts multiple productivity mini-apps (**Daily Tasks Tracker**, **Study/Prep Log**, **Live Activity Feed**) backed by a **microservices** and **event-driven** architecture.

---

## Architecture Overview

- **Frontend Shell (`React` / `Next.js` + `Tailwind CSS`):** Single dashboard with modular app routes and a real-time notification feed.
- **API Gateway (`Express`):** Single entry point routing `/auth/*` and `/tasks/*` with JWT verification.
- **Auth & User Service (`Node.js` + `Express` + `MongoDB`):** Signup, login, JWT + `httpOnly` cookie authentication.
- **Tasks & Apps Service (`Spring Boot` / `Node.js` + `PostgreSQL`):** Core CRUD for tasks and notes; publishes domain events (`task.created`, `task.completed`).
- **Event-Driven Notification Worker (`Node.js` + `Redis Pub/Sub` + `Socket.io`):** Subscribes to `task.*` events asynchronously and pushes real-time updates to connected clients.
- **Infrastructure (`Nginx` + `Docker Compose`):** Nginx serves the SPA static build and reverse-proxies API/WebSocket traffic; Docker Compose spins up all services, databases, and Redis with a single command.

**Live Demo (AWS EC2):** `http://<EC2-PUBLIC-IP>/` *(updating soon)*

---

## Tech Stack

- **Frontend:** React, Next.js, TypeScript, Tailwind CSS
- **Backend:** Node.js, Express, Java, Spring Boot
- **Databases & Messaging:** PostgreSQL, MongoDB, Redis (Pub/Sub & Caching), Socket.io
- **DevOps & Proxy:** Docker, Docker Compose, Nginx (SPA static serving & reverse proxy), AWS EC2, Git

---

## Roadmap

- [x] Architecture & Repository Setup
- [ ] Phase 1: Daily Tasks Tracker (Frontend + Core API + DB)
- [ ] Phase 2: Auth Service (JWT + `httpOnly` Cookies)
- [ ] Phase 3: Event-Driven Notification Worker (Redis Pub/Sub + Socket.io)
- [ ] Phase 4: Docker Compose & Deployment
