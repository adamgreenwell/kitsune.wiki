# FAQ

Answers are short on purpose. Each links to the decision that settles it — the reasoning and the rejected alternatives live in the log, not here.

## Can I use it yet?

No. There is no installable release. The app skeleton boots and reports that core is loaded, but there is no admin panel and no schema engine yet.

## Why MPL-2.0 rather than GPL or MIT?

MPL's copyleft is **file-level**. Modify a core file and that file's changes come back; write a plugin in your own files and it is entirely yours, sellable closed-source. GPL makes the plugin question legally murky; MIT lets a competitor fork core, close it, and give nothing back.

The licence is deliberately not the moat — see [ADR-005](Decision-Log).

## Can I fork it? Can I sell it?

Yes to both. The MPL guarantees it and that is a feature. What you may not do is call your fork Kitsune — the trademark is a separate instrument from the code licence, which is exactly how WordPress works.

## Why is there a CLA?

To preserve the option of dual-licensing, which cannot be recovered later — the first PR merged without one forecloses it permanently. It does not commit the project to dual-licensing. If signing is not acceptable to you, that is reasonable; contribute via issues instead. Full reasoning in [`CONTRIBUTING.md`](https://github.com/adamgreenwell/kitsune/blob/main/CONTRIBUTING.md).

## Who is behind it, and what happens if they stop?

One maintainer. The bus factor is **one**, stated plainly rather than dressed up, along with staged succession commitments and a disclosed commercial conflict of interest. See [`GOVERNANCE.md`](https://github.com/adamgreenwell/kitsune/blob/main/GOVERNANCE.md).

## What hardware does it need?

The designed floor is **1 vCPU, 1 GB RAM, SQLite, no container runtime** — a ~$5/month VPS or entry shared hosting. That is a constraint the project is measured against every phase, not a readout of whatever the code ends up needing ([ADR-027](Decision-Log)).

## Will it phone home?

No, and there is no setting to turn any on. That is a governance commitment, not a default.

## Why Livewire and not React?

Plugin-ecosystem size correlates almost perfectly with server-rendered admin, and a bundler must statically know every component at build time — which is incompatible with "upload a plugin and it works." This reversed an earlier decision to use Inertia + React, and the reversal is still in the log ([ADR-003](Decision-Log)).

## Why not just use Drupal / Statamic / Directus / Strapi?

Often you should. Kitsune's design is substantially shaped by studying what worked and what hurt in each of them — the specifics, with citations, are in the Standing Principles at the bottom of the decision log.

## Can I open an issue in a language other than English?

Yes. The maintainer reads English natively and gets by in German and Italian; everything else goes through machine translation, so replies may be slower and tone may be lost in both directions. If a reply reads as blunt, it is far more likely the translation than the intent.
