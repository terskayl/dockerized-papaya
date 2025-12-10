# Papaya Asset Browser

## Project Description

Papaya is a web application designed to browse and manage 3D asset data stored on AWS S3 and a MySQL database. It consists of two main components:

1. Frontend: Built with Astro and React, enhanced with TailwindCSS for styling. The frontend supports both static content and SSR (server-side rendering) for dynamic pages like individual asset detail views.
2. Backend: A Django application serving as a REST API for asset data, integrating with MySQL for persistent storage and S3 for asset hosting.

The project is fully Dockerized, enabling easy local development and deployment. Docker Compose orchestrates three services:

- frontend — Astro SSR server on port 4321
- backend — Django API on port 8000
- mysql — MySQL database on port 3307 (to avoid conflicts with local installations)

Dynamic routes, such as /asset/[id], are handled server-side in SSR mode to allow on-demand rendering without pre-generating static pages.

---

## Project Features / Accomplishments

- SSR Frontend: React-based pages rendered on-demand using Astro Node adapter.
- Dynamic Routing: [id].astro pages render asset details dynamically.
- Dockerized Development: All services (frontend, backend, database) run in isolated containers.
- Backend Integration: Django API handles asset queries, connected to MySQL and S3.
- Environment Configurable: .env files for backend credentials (MySQL, AWS S3) and frontend backend URL.
- Seamless Networking: Docker Compose allows frontend to call backend using service hostname (http://backend:8000).

---

## Relevant Code / Structure

Folder structure:
```
papaya/
- frontend/
  - src/pages/...        # Astro pages including dynamic [id].astro
  - package.json
  - Dockerfile           # Builds SSR Astro container
  - astro.config.mjs     # SSR Node adapter, React, Tailwind
- backend/
  - manage.py
  - asset_library/       # Django app
  - requirements.txt
  - Dockerfile           # Python + Django container
  - .env                 # MySQL and S3 credentials
- docker-compose.yml     # Orchestrates frontend, backend, MySQL
- README.md
```

Frontend Dockerfile: Multi-stage build producing dist/server/entry.mjs for SSR.  
Backend Dockerfile: Python slim image with Django, installs MySQL client dependencies.  

---

## Running / Testing Locally

1. Clone the repository:
```
git clone https://github.com/terskayl/dockerized_papaya
cd papaya
```
2. Ensure Docker & Docker Compose are installed.

3. Start services:
```
docker compose up --build
```
- Frontend SSR: http://localhost:4321
- Backend API: http://localhost:8000
- MySQL: localhost:3307

4. Stopping containers:
```
docker compose down
```
---
