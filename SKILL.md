---
name: twenty-crm-cli
description: "Deploy and operate Twenty CRM CLI via openapi-to-cli (ocli). One-command setup from a live OpenAPI spec: npx skills add twenty-crm-cli."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [twenty, crm, openapi, cli, ocli, rest-api]
    related_skills: []
---

# Twenty CRM CLI

Operate [Twenty CRM](https://twenty.com) through a generated REST CLI built with `openapi-to-cli` (ocli).

## What it gives you

- One profile per Twenty instance.
- 226+ typed commands generated from the live OpenAPI spec: `companies_get`, `people_post`, `opportunities_id_patch`, etc.
- Bearer auth cached in the profile.
- No custom code needed: the CLI is generated dynamically from `/rest/open-api/core`.

## Prerequisites

- Node.js 18+ and `npx`.
- A running Twenty server (local or remote).
- A valid API key for that Twenty workspace.

## Quick start

### 1. Add this skill

```bash
npx skills add twenty-crm-cli
```

### 2. Make sure Twenty is reachable

If you deployed Twenty locally via Docker Compose on port `3002`:

```bash
curl http://127.0.0.1:3002/healthz
```

Expected: `{"status":"ok"}`.

### 3. Create or obtain an API key

**Option A — from the Twenty UI:**

Settings → Developers → API Keys → Create API key.

**Option B — from the server container:**

For development/test containers:

```bash
# Find workspace id
docker exec twenty-db-1 psql -U postgres -d default \
  -c "SELECT id, \"displayName\" FROM core.workspace;"

# Generate a non-expiring key for that workspace
docker exec twenty-server-1 sh -c \
  'cd /app/packages/twenty-server && env NODE_ENV=development timeout 120 node dist/command/command workspace:generate-api-key --workspace-id <WORKSPACE_ID> --name cli'
```

For production containers the command rejects `NODE_ENV=production`. See `references/production-api-key.md` for a container-side workaround that lets you generate a key without using the UI. Copy the printed JWT token.

### 4. Download the OpenAPI spec

```bash
API_TOKEN="<paste-token>"
curl -H "Authorization: Bearer $API_TOKEN" \
  http://127.0.0.1:3002/rest/open-api/core \
  -o /tmp/twenty-core-spec.json
```

### 5. Create the ocli profile

```bash
npx --yes openapi-to-cli profiles add twenty \
  --api-base-url http://127.0.0.1:3002/rest \
  --openapi-spec /tmp/twenty-core-spec.json \
  --api-bearer-token "$API_TOKEN"
```

### 6. Select the profile and explore commands

```bash
npx --yes openapi-to-cli use twenty
npx --yes openapi-to-cli commands
```

Search commands:

```bash
npx --yes openapi-to-cli commands --query companies
```

## Example commands

```bash
# List companies
npx --yes openapi-to-cli companies_get --limit 5

# Create a company
npx --yes openapi-to-cli companies_post \
  --body '{"name":"Acme Inc","domainName":{"primaryLinkUrl":"acme.com"}}'

# List people
npx --yes openapi-to-cli people_get --limit 5

# Get a specific person (replace id)
npx --yes openapi-to-cli people_id_get --id 00000000-0000-0000-0000-000000000000
```

## Updating the spec after schema changes

If you add custom objects or fields in Twenty, regenerate the spec and re-add the profile:

```bash
curl -H "Authorization: Bearer $API_TOKEN" \
  http://127.0.0.1:3002/rest/open-api/core \
  -o /tmp/twenty-core-spec.json

npx --yes openapi-to-cli profiles add twenty \
  --api-base-url http://127.0.0.1:3002/rest \
  --openapi-spec /tmp/twenty-core-spec.json \
  --api-bearer-token "$API_TOKEN"
```

## Troubleshooting

### `Cannot read property 'paths' of undefined` or empty spec

The unauthenticated `/open-api/core` endpoint returns only a skeleton. You must request `/rest/open-api/core` with a valid `Authorization: Bearer <token>` header.

### `workspace:generate-api-key` fails with "only available in development or test"

Production containers default to `NODE_ENV=production`. Override it for the one-shot command only when the container is in development/test mode. For production containers use the workaround in `references/production-api-key.md`. Do not leave `NODE_ENV=development` in your `.env`.

### `ocli` profile not found

Run `npx --yes openapi-to-cli use twenty` or add `--profile twenty` to every command.

### Bearer token expired

Generate a new key (step 3) and re-create the profile.

## Reference

- Twenty REST API docs are served by the server itself at `/open-api/core` (skeleton) and `/rest/open-api/core` (full, authenticated).
- `openapi-to-cli` npm package: https://npm.im/openapi-to-cli
- Twenty GitHub: https://github.com/twentyhq/twenty

## Files

- `references/twenty-core-spec.json` — cached OpenAPI 3.1 spec used to bootstrap the CLI (may be stale; always prefer the live spec from your server).
- `references/twenty-metadata-spec.json` — cached metadata OpenAPI spec.
- `references/production-api-key.md` — how to generate an API key when the server container runs in `production` mode.