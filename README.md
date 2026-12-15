I'm a designer with a specialty in product and business strategy, shipping and building AI. I make plans and agents write 100% of code; we set checks, test together, then I approve final merge. This page tracks my projects and technical progress.

## Builds

| Build | What it is | Stack |
|---|---|---|
| **[Vote Or Else](https://voteorelse.com)**<br><sub>Live</sub> | A personal California ballot buddy. | Web · iOS · watchOS<br>`Next.js` `TypeScript` `Postgres` `SwiftUI` |
| **Jury**<br><sub>Live</sub> | Launched on App Store. | iOS<br>`SwiftUI` `Fastify` `Prisma` `Postgres` |
| **[meetjury.com](https://meetjury.com)**<br><sub>Live</sub> | Built reusably. | Web<br>`Next.js` `TypeScript` `Tailwind` |
| **[fucktech.ai](https://www.fucktech.ai)**<br><sub>Live</sub> | A closed investment reservation workflow. | Web<br>`Next.js` `TypeScript` `Stripe` `Supabase` |
| **[everybodywitness.org](https://www.everybodywitness.org)**<br><sub>Live</sub> | Statement intake. | Web<br>`JavaScript` `Supabase` `serverless functions` |
| **[smokecheeky.com](https://smokecheeky.com)**<br><sub>Prototype</sub> | A concept brand and waitlist. | Web<br>`JavaScript` `three.js` |
| **[sizzler](https://github.com/nicoleym/sizzler)**<br><sub>Prototype</sub> | A timeline editor for coded product films. | Local web tool<br>`JavaScript` |
| **[fragilefranchises.com](https://www.fragilefranchises.com)**<br><sub>Personal</sub> | A long read of what happened to me. | Web<br>`JavaScript` `no framework` |
| **[nicoleyoungmuther.com](https://www.nicoleyoungmuther.com)**<br><sub>Personal</sub> | My product portfolio. | Web<br>`React` `Vite` |
| **[nym.design](https://nym.design)**<br><sub>Personal</sub> | My design portfolio. | Web |


## My AI shipping journey

- **A design system** — In H2 2024 I learned how to set up a shipping environment and stand up a design system for Jury on iOS in React. Thank you Pasan.
- **Some front-end** — In 2025, I built Jury beta's first flows in Swift and hired Denys and Mihir to configure gaps and extend the system.
- **Then full-stack** — I've been shipping solo since and building other stuff.

## Now I'm becoming AI native

- **Language** — In Jury, people talk about their needs and describe their friends so we have to be very opinionated, thoughtful, and diligent in how we handle and converse back. Safety & style. On Vote, agent swarms drafted profiles for 1,248 California election contests; no model runs in the product itself. The system checks for objectivity, accessibility, and truthfulness.
- **Classification** — For Pretty Bitch, a personal taxonomy, treatment library, and system of contraindication labeling guide your glow-up planning. A money system focused on transaction enrichment.
- **Personal Widgets** — A video editing tool. GTM CRM dashboards. A failed Neopets desktop widget!

## Stil learning 
I can hold my own in Data Infrastructure but nowhere near close to Security/ML Research & experts would probably laugh at my setup.

- **Data** — Postgres on Neon and Supabase with row-level security; Cloudflare R2 for media handling.
- **Pipelines** — Vote Or Else pulls campaign finance and legislative records on a weekly schedule, catches drift & regenerates its data.
- **Hosting and deploys** — Vercel; Fly.io with Docker and Prisma database migrations run at release; tried Firebase & AWS.
- **Security** — field-level encryption for personal data, bot checks that fail closed, rate limits, content security policy, signed Stripe webhooks. Still testing manually mostly; needs more data.

## Total costs

Probably like $250-300/mo. on compute.
