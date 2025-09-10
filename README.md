# Unify

Short description

This repository contains configuration and runtime data for the Unify service. The project runs via Docker Compose and stores working data under the `data` directory (databases, logs, backups, etc.).

## Quick start

1. Make sure Docker and Docker Compose are installed on your machine.
2. Start the services:

```bash
docker compose up -d
```

3. Inspect logs or runtime data in the `data` directory (local only; do not commit it to the repository).

## Project layout

- `docker-compose.yml` — container configuration
- `data/` — runtime data (databases, logs, keys, backups). This folder is ignored by Git.

## Important notes

- The `data` directory may contain sensitive information (keys, backups). Do not publish it in public repositories.
- Regularly back up the `data/backup` directory.

## Contacts
