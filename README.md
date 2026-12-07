# n8n-local-lab
- Purpose: a local n8n lab for building GRC automation workflows
- Prerequisites: Docker Desktop
- Usage:
 - Start: docker compose up -d
 - Stop: docker compose down, which stops n8n but keeps your data
 - Update: docker compose pull && docker compose up -d, which downloads the newest image and restarts

- Security notes: bound to localhost only; no secrets in the repo; data stored in a Docker volume
- Evidence: ![n8n running](docs/n8n-running.png) and ![Container status](docs/compose-ps.png)
