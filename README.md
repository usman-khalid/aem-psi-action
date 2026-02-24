# AEM PSI on Deploy

A GitHub Action that runs PageSpeed Insights on an AEM Edge Delivery site after every deploy and stores the scores for dashboard tracking.

## Usage

```yaml
name: PSI on Deploy
on:
  push:
    branches: [main]
jobs:
  psi:
    runs-on: ubuntu-latest
    steps:
      - uses: usman-khalid/aem-psi-action@v1
        with:
          org: my-org
          site: my-site
          admin-api-key: ${{ secrets.AEM_ADMIN_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `org` | Yes | | AEM organization name |
| `site` | Yes | | AEM site name |
| `branch` | No | `main` | AEM branch |
| `admin-api-key` | Yes | | AEM Admin API key (pass as a secret) |
| `psi-store-url` | No | `https://psi-store.aem-poc-lab.workers.dev` | PSI score storage endpoint |
| `wait` | No | `30` | Seconds to wait for code sync before running Lighthouse |

## Outputs

| Output | Description |
|---|---|
| `performance` | Performance score (0-100) |
| `accessibility` | Accessibility score (0-100) |
| `best-practices` | Best Practices score (0-100) |
| `seo` | SEO score (0-100) |
| `skipped` | `true` if PSI monitoring is not enabled in site config |

## How it works

1. Checks `config.json` to see if PSI monitoring is enabled (`public.psi.enabled`)
2. Waits for AEM code sync (configurable delay)
3. Runs Lighthouse via the AEM Admin API
4. Parses category scores from the result
5. POSTs scores to the PSI store worker for dashboard display

## Prerequisites

- An [AEM Admin API key](https://www.aem.live/docs/admin.html#tag/authentication) stored as `AEM_ADMIN_API_KEY` in your repo secrets
- PSI monitoring enabled in your site's config (toggle via the admin console dashboard)
