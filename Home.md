# Kitsune

A multi-purpose content and application platform for Laravel. CMS, DAM, storefront or ERP from one kernel — configured rather than forked.

> **Status: pre-alpha. There is no installable release.**
> The repository holds the planning documents, the module kernel skeleton, and the test and CI foundation. The schema engine that makes it a product is Phase 4.

## Where things actually are

See **[Roadmap status](Roadmap-Status)** for live progress, generated from the roadmap itself.

Short version: Phase 0 (foundations) is most of the way done, Phase 1 (spikes) has cleared its highest-risk unknown, and the tenancy kernel has not started.

## What to read, and in what order

| If you want to know | Read |
|---|---|
| **Why** anything is the way it is | [`docs/decision-log.md`](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md) — and the [ADR index](Decision-Log) here |
| **What and when** | [`docs/roadmap.md`](https://github.com/adamgreenwell/kitsune/blob/main/docs/roadmap.md) |
| **How** it is built | [`docs/architecture.md`](https://github.com/adamgreenwell/kitsune/blob/main/docs/architecture.md) |
| The field type contract | [`docs/field-types.md`](https://github.com/adamgreenwell/kitsune/blob/main/docs/field-types.md) |
| How to contribute | [`CONTRIBUTING.md`](https://github.com/adamgreenwell/kitsune/blob/main/CONTRIBUTING.md) |
| Who decides, and what is promised | [`GOVERNANCE.md`](https://github.com/adamgreenwell/kitsune/blob/main/GOVERNANCE.md) |

## How this wiki relates to the repository

**The repository is the source of truth.** `docs/` is versioned with the code and gated by a rule in CONTRIBUTING: changing a settled decision means amending its ADR, with the old reasoning left visible. Nothing gates a wiki page.

So this wiki holds two kinds of page and they never overlap:

- **Generated pages** — [Decision log](Decision-Log), [Roadmap status](Roadmap-Status). Built from `docs/` by `php bin/wiki-sync.php` and marked do-not-edit. They are navigation into the real documents, never a substitute for them.
- **Hand-written pages** — [FAQ](FAQ) and anything else covering ground `docs/` does not: orientation, how-tos, troubleshooting.

If you find a wiki page contradicting `docs/`, the document wins and the wiki is wrong.

## The three pillars

1. **Moldable** — becomes what you need by configuration, not by forking
2. **Privacy first** — GDPR and CCPA obligations achievable by construction
3. **Accessible to everyone** — physical, linguistic, and economic

They conflict deliberately. The decision log names each conflict where it lands rather than resolving it silently, because a pillar that never costs anything is a slogan.
