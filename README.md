# Eazy Platform Infra

This repository contains the **infrastructure layer** for the Eazy Platform ecosystem.

It defines how all Eazy services run together using Docker:

- `eazy-platform-api` – Laravel backend (auth, wallets, SILC, academies)
- `eazy-lander` – marketing / landing site
- `eazy-academies-web` – frontend for Eazy Academies
- `eazy-silc-web` – frontend for Eazy SILC
- PostgreSQL, Redis, pgAdmin
- Nginx reverse proxy

---

## 🔗 Related repositories (GitHub organisation)

All application code lives under the `EazyPlatform` GitHub organisation:

- `EazyPlatform/eazy-platform-infra`   ← this repo
- `EazyPlatform/eazy-platform-api`
- `EazyPlatform/eazy-lander`
- `EazyPlatform/eazy-academies-web`
- `EazyPlatform/eazy-silc-web`

---

## 📂 Expected local folder structure

When everything is cloned locally, the structure should look like this:

```text
eazy-platform/                     # clone of EazyPlatform/eazy-platform-infra
  docker-compose.yml
  infra/
    nginx/
      conf.d/
      certs/
  services/
    api/                           # clone of EazyPlatform/eazy-platform-api
    eazy-lander/                   # clone of EazyPlatform/eazy-lander
    eazy-academies-web/            # clone of EazyPlatform/eazy-academies-web
    eazy-silc-web/                 # clone of EazyPlatform/eazy-silc-web
  data/                            # Docker volumes (Postgres, etc.)

ℹ️ This repo does not contain app source code – it only orchestrates the services.

🧱 Requirements

Docker

Docker Compose v2

Ability to edit /etc/hosts (for local dev domains)

🚀 Getting started (full platform)
1. Clone the infra repository
git clone https://github.com/EazyPlatform/eazy-platform-infra.git eazy-platform
cd eazy-platform

2. Create services directory and clone app repositories
mkdir -p services
cd services

git clone https://github.com/EazyPlatform/eazy-platform-api.git api
git clone https://github.com/EazyPlatform/eazy-lander.git eazy-lander
git clone https://github.com/EazyPlatform/eazy-academies-web.git eazy-academies-web
git clone https://github.com/EazyPlatform/eazy-silc-web.git eazy-silc-web

cd ..

3. Configure environment files

Each service has its own .env file (see each repo’s README for details).
At minimum:

services/api/.env – Laravel app env (DB, Redis, etc.)

services/eazy-lander/.env (optional for future dynamic content)

services/eazy-academies-web/.env (for the frontend when implemented)

services/eazy-silc-web/.env (for the frontend when implemented)

4. Add local domains to /etc/hosts

On your development machine:

127.0.0.1  eazy.local academy.eazy.local silc.eazy.local api.eazy.local

5. Start the platform

From the infra repo root:

docker compose up -d --build


This will start:

Nginx reverse proxy

Laravel API

Frontend containers

PostgreSQL, Redis, pgAdmin

Queue worker & scheduler for the API

6. Open in your browser

http://eazy.local → Eazy Lander (marketing placeholder)

http://academy.eazy.local → Eazy Academies web placeholder

http://silc.eazy.local → Eazy SILC web placeholder

http://api.eazy.local → Eazy Platform API (Laravel)

🧪 Useful Docker commands

Stop everything:

docker compose down


View logs:

docker compose logs -f


Rebuild a specific service:

docker compose up -d --build api
docker compose up -d --build reverse-proxy

🛠 Development workflow

Backend developers work in eazy-platform-api (Laravel API).

Frontend developers work in:

eazy-lander

eazy-academies-web

eazy-silc-web

DevOps / Ops use this repo (eazy-platform-infra) to run the full stack.

This separation allows each app to be developed and deployed independently, while still running together as a unified platform locally and in production.


If you want, also add this `.gitignore` in the infra repo (just once):

```gitignore
data/
services/