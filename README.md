# RydCo website

This is the source for [RydCo's public website](https://rydco-web.vercel.app). RydCo is building a way for students
and employees to share the cost of trips they already make to class or work, starting with a pilot in Lahore,
Pakistan. The site explains how the service will work and lets riders and drivers register their interest.

## What this repo contains

- Public pages that explain how RydCo works, including information for drivers and organisations.
- An area map, a commute route picker and a preview of the app.
- Waitlist and contact forms. The site is a static Next.js export hosted on Vercel. An external Google Apps Script handles form submissions.

## Run locally

Use Node.js and the pnpm version specified in [package.json](package.json).

```bash
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:3000](http://localhost:3000). To test form submissions, set `NEXT_PUBLIC_FORM_ENDPOINT` in
`.env.local` to a test Apps Script endpoint before starting the dev server. The default endpoint is for the live site.

On a fresh checkout, generate the Next.js route types before running the checks:

```bash
pnpm exec next typegen
pnpm lint
pnpm typecheck
pnpm build
```

See [Architecture](docs/ARCHITECTURE.md) for the project layout and build process, and [Design](docs/DESIGN.md)
for the site's design conventions.

## Copyright

© 2026 RydCo. All rights reserved.

This repository is public so the site can be built and hosted. It is not open source. The code, design, text, logo
and images belong to RydCo. You may read them here, but you may not copy, reuse, change or share any part of them
without written permission from RydCo. See [LICENSE](LICENSE).

The RydCo name and logo identify RydCo. Please don't use them for another site, app or service.

## Contact

rydcoapp@gmail.com · [@rydco.app](https://www.instagram.com/rydco.app/) on Instagram
