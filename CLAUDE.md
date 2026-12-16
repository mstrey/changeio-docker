# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Docker Compose deployment (no application code) of [changedetection.io](https://github.com/dgtlmoon/changedetection.io) with a headless Chrome ([sockpuppetbrowser](https://github.com/dgtlmoon/sockpuppetbrowser)) for JS-rendered pages, served behind Traefik. It runs on a Raspberry Pi (ARM64), which is why both containers have CPU/memory limits. The README, commit messages and compose comments are in Portuguese (pt-BR); keep that language for commits and docs.

## Commands

```bash
docker compose config            # validate compose file and check variable interpolation
docker compose up -d             # start/update the stack
docker compose pull && docker compose up -d   # upgrade to latest images
docker compose logs -f changedetection        # or sockpuppetbrowser
```

There is no build, lint or test step.

## Architecture

- **changedetection** (`dgtlmoon/changedetection.io:latest`, port 5000): the web UI and watcher. It reaches Chrome via `PLAYWRIGHT_DRIVER_URL=ws://sockpuppetbrowser:3000`.
- **sockpuppetbrowser** (`dgtlmoon/sockpuppetbrowser:latest`, port 3000, internal only): the Playwright/CDP target. It starts one Chrome per connection (`MAX_CONCURRENT_CHROME_PROCESSES`), needs `cap_add: SYS_ADMIN` and a large `shm_size`. Port 3000 is deliberately not published: the websocket has no authentication.
- **External resources that must exist before `up`**: the Docker network `frontend` (shared with the Traefik stack, see https://github.com/mstrey/traefik) and the volume `changedetection-data` (mounted at `/datastore`). Create them with `docker network create frontend` / `docker volume create changedetection-data` if missing.
- **Traefik routing** comes from container labels: the router/service name is `${SERVICE}`, the host rule is `${SERVICE}.${DOMAIN}`, and the entrypoint is `web` (plain HTTP only; external exposure goes through a tunnel in front of Traefik). The Traefik middlewares were removed on purpose.
- **`.env`** (gitignored) must define `SERVICE` and `DOMAIN`; these also build `BASE_URL`, which is used in notification text.
