# PilotWatt docs

Public documentation for [pilotwatt.app](https://pilotwatt.app), built with [Mintlify](https://mintlify.com).

## Quick start

1. Push this repo to GitHub (e.g. `pilotwatt-docs`).
2. Sign in at [mintlify.com](https://mintlify.com) → **New docs** → connect the repo.
3. Add DNS at Namecheap:
   ```
   CNAME   docs   {your-subdomain}.mintlify.app
   ```
4. In Mintlify → **Settings → Custom domain** → `docs.pilotwatt.app`.

## Local preview

```bash
npx mintlify dev
```

Requires Node 18+. Install the CLI once with `npm i -g mintlify`.

## What to add before launch

- [ ] Screenshots in `getting-started/connect-foxess` and `connect-octopus`
- [ ] Replace placeholder logos in `logo/`
- [ ] Dashboard screenshot on `index.mdx`
- [ ] Link from app Settings → docs (see `reference/api-keys`)
- [ ] Verify Octopus MPAN/serial steps against live onboarding UI

## Keeping docs accurate

When app behaviour changes, update the matching page and the table in the plan's **Accuracy** section. Source of truth lives in the `pilotwatt` app repo (`docs/PRD.md`, `lib/domain/optimiser.ts`, `SettingsForm.tsx`).
