I'm a designer with a specialty in product and business strategy, shipping with AI and learning as I go. I make plans and agents write 100% of code; we set checks, test together, and I approve final merge. This page tracks my technical progress by skill.

## Builds

| Build | Status | What it is |
|---|---|---|
| [Vote Or Else](https://voteorelse.com) | Live Product | Web app, plus a SwiftUI iOS and WatchOS build. Next.js, TypeScript, Postgres. A personal California ballot buddy, kept current by scheduled agents. Site now hosts original experience and case study of how it's built. |
| Jury | Live Product | iOS app in SwiftUI, with a Fastify, Prisma and Postgres API. Friends describe you, make your profile, and swipe for you. Everyone hangs out IRL together. Launched on App Store, since shut down. |
| [meetjury.com](https://meetjury.com) | Live Product | Marketing site. Next.js, TypeScript, Tailwind. An explosion of fun or a commentary on our collective numbing, built as a reusable module. |
| [fucktech.ai](https://www.fucktech.ai) | Live Product | Web app. Next.js, TypeScript, Stripe, Supabase. One scroll-based manifesto and a shut down investment reservation workflow. |
| [everybodywitness.org](https://www.everybodywitness.org) | Live Product | Web app. Plain JavaScript, Supabase, serverless functions. Statement intake where people can speak or type what they now about my attacks, with personal data encrypted field by field. A moth cursor. |
| [smokecheeky.com](https://smokecheeky.com) | Prototype | Web. Plain JavaScript and three.js in a single file. A concept brand with a WebGL product scene built from layered cut-outs, a waitlist, and its own imagery lab for composing renders. |
| [sizzler](https://github.com/nicoleym/sizzler) | Prototype | Local web tool. JavaScript. A timeline editor for coded product films; what I use to help create marketing content animating product and brand elements simultaneously. |
| [fragilefranchises.com](https://www.fragilefranchises.com) | Personal | Web. Plain JavaScript, no framework. A long read of what happened to me. |
| [nicoleyoungmuther.com](https://www.nicoleyoungmuther.com) | Personal | Web. React and Vite. My product portfolio. |
| [nym.design](https://nym.design) | Personal | Web. My design portfolio. |


## My AI shipping journey

- **A design system** — In H2 2024 I learned how to set up a shipping environment and stand up a design system for Jury on iOS in React. Thank you Pasan for helping me get going.
- **Some front-end** — In 2025, I built Jury beta's first flows in Swift and hired Denys and Mihir to configure gaps and extend the system.
- **Then full-stack** — I've been shipping solo since and building other products, tools, and ideas.

## Now I'm becoming AI native

- **Voice** — In Jury, people talk about their needs and describe their friends so we have to be very opinionated, thoughtful, and diligent in how we handle and converse back. Safety & style. On my witness intake form, people can type or speak their inputs.
- **Writing** — On Vote Or Else, various agent swarms drafted the profiles for 1,248 California election contests on Vote Or Else; no model runs in the product itself. The system checks what we wrote and is designed to focus on objectivity, accessibility, and truthfulness.
- **Classification** — For Pretty Bitch, a personal taxonomy, treatment library, system of contraindication labeling comes together to visualize your glow-up roadmap and make healthier suggestions.
- **Personal Intelligence** — Tools for my own life. A money tracker that pulls my bank feed, files transactions by rule, and suggests a folder for anything it can't place (no model yet). A video editing tool. GTM CRM dashboards. A failed Neopets desktop widget, lol.

## I can hold my own in Data Infrastructure but nowhere near close to Security/ML Research & experts would probably laugh at my setup.

- **Data** — Postgres on Neon and Supabase with row-level security; Cloudflare R2 for media, uploaded straight from the phone.
- **Pipelines** — Vote Or Else pulls campaign finance and legislative records on a weekly schedule and regenerates its data; build checks catch written figures that drift from the source.
- **Hosting and deploys** — Vercel; Fly.io with Docker and database migrations run at release; Firebase.
- **Security** — field-level AES-256-GCM encryption for personal data, bot checks that fail closed, rate limits, strict content security policy, signed Stripe webhooks. Still testing manually and improving automating gate-checks.

## Total costs

Probably like $250-300/mo.
