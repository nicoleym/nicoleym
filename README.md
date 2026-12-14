I'm a designer with a specialty in product and business strategy, shipping with AI and learning as I go. I make plans and agents write 100% of code; we set checks, test together, and I approve final merge. This page tracks what my technical progress by skill.

## Builds

| Build | Status | What it is |
|---|---|---|
| [Vote Or Else](https://voteorelse.com) | Live Product | Web app, plus a SwiftUI iOS and WatchOS build. Next.js, TypeScript, Postgres. A personal California ballot from a street address: 1,248 contests across all 58 counties, kept current by scheduled agents, with a film that re-encodes in the visitor's browser to show their own countdown. |
| Jury | Live Product | iOS app in SwiftUI, with a Fastify, Prisma and Postgres API. Friends describe you, make your profile, and swipe for you. Everyone hangs out IRL together. Launched on App Store, since shut down. |
| [meetjury.com](https://meetjury.com) | Live Product | Marketing site. Next.js, TypeScript, Tailwind. An explosion of fun or a commentary on our collective numbing, built as a reusable module. |
| [fucktech.ai](https://www.fucktech.ai) | Live Product | Web app. Next.js, TypeScript, Stripe, Supabase. One scroll-based manifesto and a shut down investment reservation workflow. |
| [everybodywitness.org](https://www.everybodywitness.org) | Live Product | Web app. Plain JavaScript, Supabase, serverless functions. Statement intake where people can speak or type what they now about my attacks, with personal data encrypted field by field. A moth cursor. |
| [smokecheeky.com](https://smokecheeky.com) | Prototype | Web. Plain JavaScript and three.js in a single file. A concept brand with a WebGL product scene built from layered cut-outs, a waitlist, and its own imagery lab for composing renders. |
| [sizzler](https://github.com/nicoleym/sizzler) | Prototype | Local web tool. JavaScript. A timeline editor for coded product films; what I use to help create marketing content animating product and brand elements simultaneously. |
| [fragilefranchises.com](https://www.fragilefranchises.com) | Personal | Web. Plain JavaScript, no framework. A long read of what happened to me. |
| [nicoleyoungmuther.com](https://www.nicoleyoungmuther.com) | Personal | Web. React and Vite. My product portfolio. |
| [nym.design](https://nym.design) | Personal | Web. My design portfolio. |


## AI-enabled shipping

- **Vote Or Else** — seven scheduled agents kept the guide current, each opening a pull request for me to accept or reject. Parallel agents authored the contests from a generated queue. Every push had to pass 398 tests and a source-quality gate, enforced by a hook that refuses the push, and I closed about one in twelve pull requests unmerged.
- **Jury backend rewrite** — a new API (Fastify, Prisma, Postgres) built by agents from a written, chunked plan, with 197 automated tests that run on every pull request.
- **Jury iOS, alone** — sole engineer from November 2025; shipped App Store releases 1.0.1 through 1.0.7.

## Applied AI

- **Jury** — spoken reflections: speech transcription, then a language-model response held to a schema. Safety is decided in code, not by the prompt: a moderation check, crisis resources for self-harm, and a second look at hate speech before blocking. 34 tests pin that routing, and each was checked by breaking the code to confirm it fails.
- **Vote Or Else** — no model runs in the product; the work is verifying agent-drafted content. The build fails when a profile's dollar figure disagrees with the finance data, a heading no longer matches a ballot name, or a contest's sources score under 70.
- **A statement-intake site** — speech-to-text so people can speak instead of type.
- **A treatment planner** — Anthropic and OpenAI models called from cloud functions.

## Infra

- **Hosting and deploys** — Vercel; Fly.io with Docker and database migrations run at release; Firebase.
- **Data** — Postgres on Neon and Supabase with row-level security; Cloudflare R2 for media.
- **Security** — field-level AES-256-GCM encryption for personal data, bot checks that fail closed, rate limits, strict content security policy, signed Stripe webhooks.
- **Checks** — Jury's server tests run in GitHub Actions on every pull request; Vote Or Else gates every push locally.
- **Not yet** — staging environments, monitoring and alerting, recorded eval runs against the live models.

## AI/ML

Nothing yet.
