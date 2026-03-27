# Delimit Compatibility Matrix

Automated daily testing of [`delimit lint`](https://github.com/delimit-ai/delimit-action) against real-world OpenAPI specs from popular open-source projects.

**View the live matrix:** [delimit-ai.github.io/compatibility](https://delimit-ai.github.io/compatibility)

## How it works

1. Every day at 6am UTC, a GitHub Action downloads OpenAPI specs from 15+ public repositories
2. Each spec is linted using `delimit-cli` to verify parsing and policy evaluation
3. Results are published as a static page via GitHub Pages

## Tested repositories

See [`repos.json`](repos.json) for the full list. Includes projects like cal.com, Backstage, Supabase, Appwrite, PostHog, Mattermost, and more.

## Adding a repository

Edit `repos.json` and add an entry:

```json
{
  "owner": "org-name",
  "repo": "repo-name",
  "spec": "path/to/openapi.yaml",
  "description": "Short description"
}
```

## Local testing

```bash
npm install -g delimit-cli
python3 test.py
open index.html
```
