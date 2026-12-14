I'm a designer with a specialty in product and business strategy, shipping with AI and learning as I go. I make plans and agents write 100% of code; we set checks, test together, and I approve final merge. This page tracks what my technical progress by skill.

**Live:** [voteorelse.com](https://voteorelse.com) · [nicoleyoungmuther.com](https://www.nicoleyoungmuther.com) · [meetjury.com](https://meetjury.com) · [sizzler](https://github.com/nicoleym/sizzler)

## Design engineering

- **[nicoleyoungmuther.com](https://www.nicoleyoungmuther.com)** — React. Scroll-scored sections, hand-traced SVG drawing, its own design system.
- **Jury (iOS)** — SwiftUI interface and motion in the production app; about 940 commits since October 2024.
- **[Vote Or Else](https://voteorelse.com)** — a personal ballot from an address: 1,248 contests made readable on a phone, with accessibility rules enforced as build errors.
- **[sizzler](https://github.com/nicoleym/sizzler)** — a timeline editor for coded product films. Notes left in the editor are picked up by a coding agent.
- **[nym.design](https://nym.design)** — canvas hero, verified against the original at three screen sizes.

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

## Product

| Shipped | What | When |
|---|---|---|
| [Vote Or Else](https://voteorelse.com) | Nonpartisan California voter guide. All 58 counties; about 39,000 visitors around the election. | Jul–Nov 2026 |
| Jury | iOS dating app. App Store releases 1.0.1–1.0.7. | Oct 2024–present |
| [sizzler](https://github.com/nicoleym/sizzler) | Editor for coded product films. | Dec 2026 |
| [meetjury.com](https://meetjury.com), [commandnew.co](https://commandnew.co) | Marketing sites. | 2026 |

## AI/ML

Nothing yet.
