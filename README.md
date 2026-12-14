I'm a designer with a specialty in product and business strategy, shipping with AI and learning as I go. I make plans and agents write 100% of code; we set checks, test together, and I approve final merge. This page tracks what my technical progress by skill.

## Builds

| Build | Status | What it is |
|---|---|---|
| [Vote Or Else](https://voteorelse.com) | Live Product | Web app, plus a SwiftUI iOS build. Next.js, TypeScript, Postgres. A personal California ballot from a street address: 1,248 contests across all 58 counties, kept current by scheduled agents, with a film that re-encodes in the visitor's browser to show their own countdown. |
| Jury | Live Product | iOS app in SwiftUI, with a Fastify, Prisma and Postgres API. A dating app where friends sit as the jury. Voice recordings become written reflections, with safety handling decided in code. |
| [meetjury.com](https://meetjury.com) | Live Product | Marketing site. Next.js, TypeScript, Tailwind. A hero made of cut-out objects that respond to the pointer, built as a reusable module. |
| [fucktech.ai](https://www.fucktech.ai) | Live Product | Web app. Next.js, TypeScript, Stripe, Supabase. One scroll value drives the whole page: an object scene, a scroll-scrubbed logo film, a letter with a signature that draws itself, and a flashlight reveal, before the page hands scrolling back. |
| [everybodywitness.org](https://www.everybodywitness.org) | Live Product | Web app. Plain JavaScript, Supabase, serverless functions. Statement intake where people can speak instead of type, with personal data encrypted field by field. The cursor is a moth on a damped spring that flies, brakes, and folds its wings to perch. |
| [smokecheeky.com](https://smokecheeky.com) | Prototype | Web. Plain JavaScript and three.js in a single file. A concept brand with a WebGL product scene built from layered cut-outs, a waitlist, and its own imagery lab for composing renders. |
| [sizzler](https://github.com/nicoleym/sizzler) | Prototype | Local web tool. JavaScript. A timeline editor for coded product films; notes left on a scene go straight to a coding agent. |
| [fragilefranchises.com](https://www.fragilefranchises.com) | Personal | Web. Plain JavaScript, no framework. A long read in chapters, opening on a neon sign drawn on canvas with a synthesized hum, then hand-built SVG charts and an evidence timeline. |
| [nicoleyoungmuther.com](https://www.nicoleyoungmuther.com) | Personal | Web. React and Vite. Portfolio with scroll-scored sections, hand-traced SVG drawing, and its own design system. |
| [nym.design](https://nym.design) | Personal | Web. A canvas hero, verified against the original at three screen sizes. |

## Design engineering and marketing

- **[nicoleyoungmuther.com](https://www.nicoleyoungmuther.com)** — React. Scroll-scored sections, hand-traced SVG drawing, its own design system.
- **Jury (iOS)** — SwiftUI interface and motion in the production app; about 940 commits since October 2024.
- **[Vote Or Else](https://voteorelse.com)** — a personal ballot from an address: 1,248 contests made readable on a phone, with accessibility rules enforced as build errors.
- **[sizzler](https://github.com/nicoleym/sizzler)** — a timeline editor for coded product films. Notes left in the editor are picked up by a coding agent.
- **[nym.design](https://nym.design)** — canvas hero, verified against the original at three screen sizes.
- **Film** — launch and campaign videos for Vote Or Else and product demos for Jury. The Thank You For Voting trailer is written as code and rendered frame by frame with Playwright and ffmpeg.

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
