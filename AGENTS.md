# AGENTS.md

React project template. Root holds tooling/config only;
app generated into `apps/` (gitignored).

## Setup

- Clone with submodules: `git clone --recursive ...`.
- Git hooks: `git config core.hooksPath .githooks` (pre-commit runs `task lint:all`).
- If `taskfiles/` empty: `git submodule update --init --recursive`.
- `taskfiles/` is a separate repo (submodule).
- Node 24 (`.nvmrc`) host; container uses `node:26.8`.
- `cp .env.example .env` (or `task env:init`); `task env:validate`.
- Docker Swarm active + `lampy` stack deployed first
  (external network `proxylampy`, Traefik).
- CI clones `koromerzhin/lampy@6.1.1` into `./lampy`
  and runs `cd lampy && task exec`.

## Commands

- `task` / `task help`: list tasks.
- `task lint:all`: YAML + MD + actionlint + compose config.
- `task create:apps`: CRA TypeScript into `apps/` if absent.
- `task exec`: pull, create apps, deploy, wait, list.
- `task shell`: shell in `www`. `task remove`: remove stack.
- `npm run release`: release-it (needs `main`; lint hook).

## Verification

- No unit tests. E2E Cypress (`cypress/e2e/spec.cy.js`)
  against running stack; CI `continue-on-error: true`.
- Spec visits `https://${SERVERNAME}`; `.env.example`
  lacks `SERVERNAME`. Set it (e.g. `react.traefik.me`).
- Cypress config merges `.env` into `config.env`.

## Quirks

- Task names unnamespaced now (`task exec`).
  Confirm via `task --list`.
- `create:apps` no-op if `apps/` exists; remove first.
- `apps/` and `.env` gitignored; don't commit app.
- Default branch `develop`; release needs `main`.
- actionlint installed via `go`; linters via `npx`.
- Docker lint warns on `deploy.labels` outside Swarm.
