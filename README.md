# twenty-crm-cli

Hermes skill: deploy and operate [Twenty CRM](https://twenty.com) through a generated REST CLI built with `openapi-to-cli` (ocli).

## Install

```bash
npx skills add Asmadey/twenty-crm-skill
```

For the legacy `nobilix/twenty-crm-skill` reference, this repository provides the same skill published under the available account.

## What it gives you

- One profile per Twenty instance.
- 226+ typed commands generated from the live OpenAPI spec: `companies_get`, `people_post`, `opportunities_id_patch`, etc.
- Bearer auth cached in the profile.
- No custom code needed: the CLI is generated dynamically from `/rest/open-api/core`.

## Quick start

See `SKILL.md` for full usage instructions, including:

1. Health-check your Twenty server.
2. Creating or obtaining an API key.
3. Downloading the OpenAPI spec.
4. Creating the ocli profile.
5. Listing and running generated commands.

## Files

- `SKILL.md` — the skill documentation consumed by Hermes / compatible agents.
- `references/twenty-core-spec.json` — cached OpenAPI 3.1 spec for bootstrapping the CLI.
- `references/twenty-metadata-spec.json` — cached metadata OpenAPI spec.

## License

MIT
