---
title: Getting started
description: Run the Archiviart modules locally
---

# Getting started

The Archiviart repository is a super-repository: each module is an independent
git repository included as a submodule. Run every command from inside the
relevant module folder.

| Module | What it is | Stack |
| --- | --- | --- |
| `archiviart-core` | Backend: HTTP API, OCR worker, CLI, shared services; its `archiviart-infra/` folder holds the local infrastructure (SeaweedFS + main PostgreSQL) | Go workspace, Gin; Docker Compose |
| `archiviart-monorepo` | Frontend apps (landing page, Archiviart Docs, …) | Next.js, Turborepo, yarn |
| `archiviart-smart-contract` | Contracts that anchor CEDiA evidence | Solidity, Hardhat |
| `archiviart-doc` | This documentation site | MkDocs Material |

Start the modules in this order: **infrastructure (`archiviart-core/archiviart-infra`) → archiviart-core → frontends**.

## Documentation (archiviart-doc)

Requires Python 3.11+.

```bash
cd archiviart-doc
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install .                    # python -m pip install --upgrade pip, if needed
mkdocs serve                     # http://127.0.0.1:8000
```

## Infrastructure (archiviart-core/archiviart-infra)

The file system and the main database run in Docker containers, defined in the
`archiviart-infra` folder of `archiviart-core` (the Compose project is named
`archiviart-infra`). Start Docker, then:

```bash
cd archiviart-core/archiviart-infra
./archiviart-infra.sh start             # start the containers
./archiviart-infra.sh stop              # stop and remove the containers
./archiviart-infra.sh restart           # stop, rebuild and start again
./archiviart-infra.sh prune             # remove containers, images and the SeaweedFS data in volumes/
./archiviart-infra.sh prune_and_start   # prune, then start from empty
```

The script works from any directory. SeaweedFS data lives in
`archiviart-core/archiviart-infra/volumes/` (git-ignored).

| Service | Port |
| --- | --- |
| SeaweedFS filer | `8888` |
| SeaweedFS master | `9333` |
| SeaweedFS volume | `8080` |
| SeaweedFS S3 gateway | `8333` |
| PostgreSQL `archiviart_main_db` (user `archiviart`, password `password`) | `5432` (or `ARCHIVIART_DB_PORT`) |

If a native PostgreSQL already uses port 5432, set `ARCHIVIART_DB_PORT` (e.g.
`5433`) in the git-ignored
`archiviart-core/archiviart-infra/.env` and use the same port in the DSN
of `archiviart-core/.env`.

## Backend (archiviart-core)

`archiviart-core` is a Go workspace (`go.work` is committed: do not run
`go mod init` or `go work init`). Copy `.env.example` to `.env` and fill it in.

After a fresh clone, generate the Swagger package (the server imports it):

```bash
cd archiviart-core
./build-swagger.sh
```

Run the services with `run.sh` (from any directory: it runs them from the
`archiviart-core` root, the working directory they need for `.env`,
`script/tesseract.sh` and `ocr_out/`):

```bash
./run.sh httpserver [run|hot]                # API server (:8083, /api/v1)
./run.sh ocrserver [run|hot]                 # OCR worker
./run.sh all [run|hot]                       # both in one terminal; Ctrl+C stops both
docker compose up --build                    # both in containers, using .env.docker
```

`run` (the default) uses `go run`. `hot` rebuilds and restarts the server on
every Go change with [air](https://github.com/air-verse/air) and the shared
`.air.toml` (each server builds its own binary in `tmp/`, so both can hot reload
together). Install air once:

```bash
go install github.com/air-verse/air@latest
```

The OCR worker needs `pdftoppm`, `tesseract` and `curl` on the `PATH`.

Tests:

```bash
go test ./modules/service/...                         # unit tests
go test ./modules/integrationtests/... -v -count=1    # functional tests against the running stack
```

## Frontends (archiviart-monorepo)

Install yarn once (`npm install -g yarn`, then restart the terminal), then:

```bash
cd archiviart-monorepo
yarn install
yarn dev                         # all apps through Turborepo
```

Every app reads one shared, git-ignored `archiviart-monorepo/.env.local`:
copy `.env.example` and fill in `AUTH_SECRET`, `AUTH_TRUST_HOST=true`, the
`KEYCLOAK_*` variables and `BACKEND_URL` (no trailing slash); the
`NEXT_PUBLIC_*` URLs and `BLOCKCHAIN_EXPLORER_URL` are optional.
`AUTH_TRUST_HOST` builds the next-auth callback URLs from the request host, so
no per-app `NEXTAUTH_URL` is needed. An app's own `.env.local`, or a variable
set in the shell, overrides a shared value.

Each app has its own port (set in its `package.json`):

| App | Port |
| --- | --- |
| Landing page | `3000` |
| Archiviart Docs | `3001` |
| Archiviart Expertise | `3003` |
| Archiviart Market | `3004` |
| Archiviart Pulse | `3005` |
| Archiviart Mecenate | `3006` |
| Archiviart Showcase | `3007` |
| Archiviart Workspace | `3008` |
| Archiviart Portal | `3009` |

## Smart contracts (archiviart-smart-contract)

```bash
cd archiviart-smart-contract
npx hardhat test
```
