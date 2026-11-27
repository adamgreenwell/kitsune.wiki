> **Generated from [`docs/decision-log.md`](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md) — do not edit here.**
> Edit the source file and run `php bin/wiki-sync.php`. Changing a settled
> decision means amending its ADR, not editing a wiki page.

# Decision log

Every architectural decision, every alternative considered, and the specific reason each one lost. Two entries are reversals kept as failures rather than edited out — that is the standard the log is held to.

**44 decisions recorded.**

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-001--extensibility-layered-kernel--runtime-schema-engine) | Extensibility: layered kernel + runtime schema engine | ⚠️ amended |
| [ADR-002](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-002--delivery-hybrid-headless-core--blade-theme-layer) | Delivery: hybrid headless core + Blade theme layer | decided |
| [ADR-003](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-003--admin-ui-blade--livewire-reverses-an-earlier-pick) | Admin UI: Blade + Livewire (REVERSES an earlier pick) | ⚠️ amended |
| [ADR-004](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-004--monetization-open-core--paid-first-party-modules--hosting) | Monetization: open core + paid first-party modules + hosting | decided |
| [ADR-005](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-005--licensing-and-trademark-two-instruments-not-one) | Licensing and trademark: two instruments, not one | decided |
| [ADR-006](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-006--schema-storage-json--generated-columns) | Schema storage: JSON + generated columns | ⚠️ amended |
| [ADR-007](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-007--migration-a-source-agnostic-adapter-framework) | Migration: a source-agnostic adapter framework | ⚠️ amended |
| [ADR-008](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-008--build-on-full-filament-v5-panels) | Build on full Filament v5 panels | ⚠️ amended |
| [ADR-009](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-009--multi-tenancy-in-core-enforced-fail-closed-by-the-kernel) | Multi-tenancy in core, enforced fail-closed by the kernel | ⚠️ amended |
| [ADR-010](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-010--one-entry-model-with-a-type-discriminator) | One `Entry` model with a type discriminator | decided |
| [ADR-011](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-011--v10-scope-cut) | v1.0 scope cut | ⚠️ amended |
| [ADR-012](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-012--admin-routing-entity-type-as-a-route-parameter) | Admin routing: entity type as a route parameter | decided |
| [ADR-013](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-013--php-84-minimum-85-as-ci-primary) | PHP 8.4 minimum, 8.5 as CI primary | ⚠️ amended |
| [ADR-014](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-014--public-repository-from-the-first-commit) | Public repository from the first commit | decided |
| [ADR-015](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-015--three-storage-strategies-not-one) | Three storage strategies, not one | decided |
| [ADR-016](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-016--media-are-entries) | Media are entries | ⚠️ amended |
| [ADR-017](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-017--content-translation-entry-level-rows-with-per-field-scope) | Content translation: entry-level rows with per-field scope | ⚠️ amended |
| [ADR-018](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-018--product-internationalization-is-a-requirement-not-a-nice-to-have) | Product internationalization is a requirement, not a nice-to-have | ⚠️ amended |
| [ADR-019](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-019--path-segments-encode-resource-identity-everything-else-is-state) | Path segments encode resource identity; everything else is state | ⚠️ amended |
| [ADR-020](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-020--privacy-by-design-classification-redactable-revisions-payload-free-audit) | Privacy by design: classification, redactable revisions, payload-free audit | ⚠️ amended |
| [ADR-021](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-021--sites-a-third-structural-level-and-filaments-tenant-is-the-site) | Sites: a third structural level, and Filament's tenant is the Site | ⚠️ amended |
| [ADR-022](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-022--scoped-configuration-sparse-overrides-resolved-org--site-group--site) | Scoped configuration: sparse overrides resolved org → site group → site | ⚠️ amended |
| [ADR-023](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-023--governance-stated-bdfl-with-binding-commitments-and-a-disclosed-conflict) | Governance: stated BDFL, with binding commitments and a disclosed conflict | decided |
| [ADR-024](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-024--testing-pest-a-docker-engine-matrix-and-browser-tests-that-open-a-real-browser) | Testing: Pest, a Docker engine matrix, and browser tests that open a real browser | ⚠️ amended |
| [ADR-025](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-025--laravel-boost-a-development-dependency-and-kitsune-ships-guidelines-rather-than-the-runtime) | Laravel Boost: a development dependency, and Kitsune ships guidelines rather than the runtime | decided |
| [ADR-026](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-026--self-hosting-one-command-no-database-server-no-phone-home) | Self-hosting: one command, no database server, no phone-home | ⚠️ amended |
| [ADR-027](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-027--the-resource-floor-is-a-designed-constraint-with-a-number) | The resource floor is a designed constraint, with a number | ⚠️ amended |
| [ADR-028](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-028--a-generated-column-is-named-for-its-projection-not-for-its-owner) | A generated column is named for its projection, not for its owner | decided |
| [ADR-029](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-029--core-describes-a-control-the-panel-builds-it) | Core describes a control; the panel builds it | decided |
| [ADR-030](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-030--kitsunecmsorg-runs-on-kitsune-so-the-site-waits-for-the-blueprint) | kitsunecms.org runs on Kitsune, so the site waits for the blueprint | ⚠️ amended |
| [ADR-031](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-031--an-authored-pattern-is-validated-against-a-published-grammar-not-screened-for-known-divergences) | An authored pattern is validated against a published grammar, not screened for known divergences | ⚠️ amended |
| [ADR-032](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-032--the-mark-reduces-to-a-unit-not-to-a-lesser-fox-and-it-is-adopted-provisionally) | The mark reduces to a unit, not to a lesser fox, and it is adopted provisionally | provisional · ⚠️ amended |
| [ADR-033](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-033--kitsune-owns-its-rbac-and-a-permission-is-a-string-a-role-holds) | Kitsune owns its RBAC, and a permission is a string a role holds | ⚠️ amended |
| [ADR-034](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-034--the-skeleton-trusts-a-proxy-on-its-own-host-for-the-client-address-only) | The skeleton trusts a proxy on its own host, for the client address only | decided |
| [ADR-035](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-035--a-release-is-built-by-one-script-both-servers-run-pinned-to-the-commit-stage-rehearsed) | A release is built by one script both servers run, pinned to the commit stage rehearsed | ⚠️ amended |
| [ADR-036](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-036--chat-support-runs-as-its-own-service-and-kitsune-talks-to-it-over-the-network) | Chat support runs as its own service, and Kitsune talks to it over the network | decided |
| [ADR-037](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-037--a-reader-is-not-a-panel-user-and-gets-a-guard-of-their-own) | A reader is not a panel user, and gets a guard of their own | ⚠️ amended |
| [ADR-038](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-038--a-module-is-a-composer-package-core-keeps-a-receipt-for-and-the-kernel-is-a-record-and-a-refusal) | A module is a Composer package core keeps a receipt for, and the kernel is a record and a refusal | ⚠️ amended |
| [ADR-039](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-039--a-blueprint-is-an-org-scoped-apply-with-a-receipt-and-reverse-is-a-refusal) | A blueprint is an org-scoped apply with a receipt, and reverse is a refusal | ⚠️ amended |
| [ADR-040](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-040--commerce-is-a-module-entitlements-are-a-kernel-guard-and-v10-waits-for-both) | Commerce is a module, entitlements are a kernel guard, and v1.0 waits for both | ⚠️ amended |
| [ADR-041](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-041--media-bytes-are-private-by-default-sanitised-on-the-way-in-and-have-no-derivatives-yet) | Media bytes are private by default, sanitised on the way in, and have no derivatives yet | ⚠️ amended |
| [ADR-042](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-042--the-media-admin-shared-by-default-uploaded-through-one-path-and-withdrawn-from-the-web-when-deleted) | The media admin: shared by default, uploaded through one path, and withdrawn from the web when deleted | ⚠️ amended |
| [ADR-043](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-043--documentation-is-a-source-snapshot-searchable-without-a-running-application) | Documentation is a source snapshot, searchable without a running application | decided |
| [ADR-044](https://github.com/adamgreenwell/kitsune/blob/main/docs/decision-log.md#adr-044--the-trademark-policy-is-published-before-the-mark-is-registered) | The trademark policy is published before the mark is registered | decided |

Read the full log for the reasoning and the rejected alternatives — the summaries above are navigation, not substance.
