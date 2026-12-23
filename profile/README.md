<div align="center">

# PHIL

### Proclaim Honestly, Interact Liberally
*Parler Haut, Interagir Librement*

[![phil/enums on Packagist](https://img.shields.io/packagist/v/phil/enums?label=phil%2Fenums&logo=packagist&logoColor=white)](https://packagist.org/packages/phil/enums)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)](https://opensource.org/license/mit)
[![PHP 8.5+](https://img.shields.io/badge/PHP-8.5%2B-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![Symfony 8.2+](https://img.shields.io/badge/Symfony-8.2%2B-000000?logo=symfony&logoColor=white)](https://symfony.com)
[![ph-il.ca](https://img.shields.io/website?url=https%3A%2F%2Fph-il.ca&label=ph-il.ca)](https://ph-il.ca)

**[English](#what-phil-is)** · **[Français](#version-française)**

</div>

---

## What PHIL is

**phil-ip** (*Internet Platform*), also called **phil-pc** (*Collaborative Platform*), is a platform for building
collaborative websites, online and in person. We built it first for the websites of Le Gnome Archiviste — a game
shop and creator from Québec — and we publish its modules as open source, so that you can use them too and add your
own grain of salt.

PHIL is three things:

- **The `phil/*` libraries and Symfony bundles** — content and text, commerce, events, community, privacy,
  media and print, and the plumbing in between. The full list, with the state of each package, is
  [below](#the-packages).
- **PHIL UX** (`phil-ux`), the design system: a kit for the Symfony UX Toolkit and a CSS framework. Its site will be
  [ux.ph-il.ca](https://ux.ph-il.ca).
- **The tooling** every package is checked with: `phil/dev-tools` and the project templates.

[ph-il.ca](https://ph-il.ca) presents the platform and will become the catalogue of the modules: one page per
package, generated from its README and its documentation, in English and in French.

The game and gamification packages — dice, generators, points, badges, quests and the rest — live next door, in
[Tilttek](https://github.com/TiltTek).

## Why

Shops, conventions, clubs, publishers and online communities keep needing the same bricks: a catalogue and a cash
register, a calendar, a forum, a newsletter, a privacy policy that is actually applied. We would rather write each
brick once, carefully, in the open, than glue the same parts together on every site. And we would rather tell you
plainly how far along each brick is: **today, 402 packages are released; the others are in incubation,
and they follow by small daily groups.**

## Principles

- **Original code.** Third-party code enters a PHIL package only as a declared Composer dependency. Other projects
  are studied for their ideas.
- **MIT, all of it.** Every package carries its own licence file.
- **A modern floor:** PHP 8.5+ and Symfony 8.2+.
- **The next versions, early.** The next PHP and the next Symfony enter our test matrix at their first release
  candidate (today: PHP 8.6). Our constraints let you install them before we require them; a deprecation on the next
  PHP fails the build. The floor moves up when the next version reaches its first patch release for a Symfony minor
  (x.y.1), and its third for a Symfony major or a PHP version (x.0.3, x.y.3) — always in a new version of our
  packages, never in an existing one.
- **Strict quality gates.** PHPStan at its maximum level with strict rules, on every PHP of the matrix;
  PHP-CS-Fixer with the Symfony rules and `declare(strict_types=1)` everywhere; Rector; Deptrac and Arkitect for the
  architecture; PHPUnit failing on any deprecation, notice or warning; and every package installed and tested on its
  own.
- **A perfect mutation score.** Infection must kill every mutant. A surviving mutant is a missing test, or code that
  nothing can reach; the bar is never lowered, and a package does not leave incubation below it.
- **Accessible by default.** Keyboard and screen-reader use, visible focus, reduced motion, sufficient contrast, and
  never information carried by colour alone.
- **Every language, not only ours.** Data comes from CLDR and other open references; addresses, phone numbers,
  plural rules and typography follow each country and language. Nothing is limited to the languages of our own sites.
- **Privacy by design.** Built for Québec's Loi 25 and the GDPR: no tracking, no third-party trackers, analytics in
  aggregates only, IP addresses anonymised, personal fields declared so that they can be exported and erased, and
  queued messages that carry identifiers, never personal data.
- **Extensible on purpose.** Documented extension points (tagged services and public interfaces), so that add-ons
  plug in without patches; they are declared stable from 1.0.
- **Documented in English.** Each package has a README and a full `doc/` folder.

## How the packages are organised

- **A pure PHP library and its Symfony bundle.** `phil/money` works in any PHP project; `phil/money-bundle` wires it
  into forms, validation, Twig and Doctrine. Some packages exist only as a bundle. Libraries rely on the existing
  Symfony components rather than reinventing them.
- **Incubation.** New packages are written in a private monorepo, `phil-prerelease`, the permanent incubator, where
  changes that span several packages are made and tested together.
- **Release.** A finished package moves to the public monorepo
  [`parler-haut-interagir-librement/phil`](https://github.com/parler-haut-interagir-librement/phil), where it is
  developed from then on, and from which each package is split into its own read-only repository and published on
  [Packagist](https://packagist.org).
- **Versions.** Semantic versioning; each package keeps a [Keep a Changelog](https://keepachangelog.com) file.

## PHIL UX

PHIL UX goes through the [Symfony UX Toolkit](https://ux.symfony.com/toolkit): no custom installer, just
`ux:install`.

| Repository | What it holds | State |
|---|---|---|
| [ux-kit](https://github.com/parler-haut-interagir-librement/ux-kit) | The PHIL UX kit: the same recipes as the Toolkit's Shadcn kit — names, props, Twig blocks, Stimulus controllers — with their own HTML and CSS, styled with phil-ux. `php bin/console ux:install <recipe> --kit=github.com/parler-haut-interagir-librement/ux-kit` | ✅ released |
| [ux-css](https://github.com/parler-haut-interagir-librement/ux-css) | phil-ux, the CSS framework: real, mostly classless CSS with `--phil-*` tokens, light and dark, and `isX`/`hasX` state classes; for AssetMapper (Composer) and npm | ✅ released |

Available so far, in the incubator:

- **Logo** — a logo with its WebP source and alternative text, linked home when given an `href`, one per theme and
  language.
- **AnimatedHeadline** — a headline whose words take turns, in a Stimulus controller; under `prefers-reduced-motion`,
  nothing moves.
- **Illustration** — a figure showing one picture chosen on the server among candidates, at random or by seed.
- **ComingSoon**, a block — a "coming soon" page built from the three recipes above.
- **Layout utilities** in phil-ux — `isStack`, `isCluster`, `isCenter`, `isNarrow`, `isSplit`, `isCover`, `isBleed` and
  their kin, with gaps read from the tokens.
- **Themes** in phil-ux — light and dark, from an OKLCH palette whose pairs are checked against a contrast rule.

The Shadcn kit's components come next, starting with the ones our bundles need.

Because the recipes share the Shadcn kit's names and props, every PHIL bundle renders with PHIL UX **or** with the
Shadcn kit: keep Tailwind if you like it.

## Tooling

- **`phil/dev-tools`** — the shared configurations of PHP-CS-Fixer, PHPStan, Rector, Deptrac, Arkitect, Infection,
  PHPUnit and PHPBench; the Composer scripts that run them; documentation checks; real MySQL, PostgreSQL and
  Gotenberg servers in Docker for integration tests; replayable HTTP recordings; the PHP and Symfony version matrix;
  and the scaffolding of a new package. Published under the MIT licence:
  [dev-tools](https://github.com/parler-haut-interagir-librement/dev-tools), and listed with [the packages](#the-packages) under *Tooling*.
- **Project templates**, released as 8.2.0-RC1 and installed with `composer create-project phil/<name>`:
  - [MicroSymfony](https://github.com/parler-haut-interagir-librement/MicroSymfony) (based on `strangebuzz/MicroSymfony`):
    a Symfony app without a database, on FrankenPHP, with Castor tasks and every quality gate;
  - [WebSymfony](https://github.com/parler-haut-interagir-librement/WebSymfony): MicroSymfony with Doctrine, accounts,
    EasyAdmin and security headers;
  - [WebSkeleton](https://github.com/parler-haut-interagir-librement/WebSkeleton): a bilingual website base in a DDD
    layout, with PHIL UX and the PHIL bundles;
  - [ApiSymfony](https://github.com/parler-haut-interagir-librement/ApiSymfony): a REST API on API Platform with
    OpenAPI, problem+json errors and API keys.

## The packages

✅ **released** · 🧪 **in incubation**

**469 packages:** 402 released, 67 in incubation. The released packages are developed in the public monorepo
[`phil`](https://github.com/parler-haut-interagir-librement/phil), each split into its own read-only repository and
published on Packagist; `phil/enums` continues [`ph-il/enums`](https://packagist.org/packages/ph-il/enums). **The
showcase continues by small daily groups** of two to four packages, dependencies first.

<details>
<summary><b>Data &amp; infrastructure</b> — ✅ 54</summary>

- [`phil/enums`](https://github.com/parler-haut-interagir-librement/enums) · ✅ released ([Packagist](https://packagist.org/packages/phil/enums)) — Traits and attributes to list, compare, describe and group PHP enums (formerly `ph-il/enums`)
- [`phil/enums-bundle`](https://github.com/parler-haut-interagir-librement/enums-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/enums-bundle)) — Enums in Symfony forms, translations, Twig, validation, Doctrine and API contracts
- [`phil/resource`](https://github.com/parler-haut-interagir-librement/resource) · ✅ released ([Packagist](https://packagist.org/packages/phil/resource)) — Point at any record by its kind and identifier, such as `page:42`
- [`phil/ddd-bundle`](https://github.com/parler-haut-interagir-librement/ddd-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ddd-bundle)) — Shared domain types: identifiers, domain events, errors, command and query buses
- [`phil/doctrine-behaviours`](https://github.com/parler-haut-interagir-librement/doctrine-behaviours) · ✅ released ([Packagist](https://packagist.org/packages/phil/doctrine-behaviours)) — Opt-in timestamps, blame, soft delete and trees for Doctrine entities
- [`phil/doctrine-behaviours-bundle`](https://github.com/parler-haut-interagir-librement/doctrine-behaviours-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/doctrine-behaviours-bundle)) — Entity behaviours switched on by configuration in Symfony
- [`phil/slug`](https://github.com/parler-haut-interagir-librement/slug) · ✅ released ([Packagist](https://packagist.org/packages/phil/slug)) — URL slugs from titles and names, as a type that accepts nothing else
- [`phil/slug-bundle`](https://github.com/parler-haut-interagir-librement/slug-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/slug-bundle)) — Named sluggers declared in configuration, autowired and usable in Twig
- [`phil/url`](https://github.com/parler-haut-interagir-librement/url) · ✅ released ([Packagist](https://packagist.org/packages/phil/url)) — Web addresses as normalised values, their kind detected: Mastodon, YouTube, a website
- [`phil/url-bundle`](https://github.com/parler-haut-interagir-librement/url-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/url-bundle)) — Link fields that detect their kind, a constraint, a column type and Twig filters
- [`phil/references-bundle`](https://github.com/parler-haut-interagir-librement/references-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/references-bundle)) — Know where each resource is used, and refuse to delete one still needed
- [`phil/trash-bundle`](https://github.com/parler-haut-interagir-librement/trash-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/trash-bundle)) — A trash for deleted resources: restore them, or purge them after a set time
- [`phil/recurrence`](https://github.com/parler-haut-interagir-librement/recurrence) · ✅ released ([Packagist](https://packagist.org/packages/phil/recurrence)) — Repeating dates from RFC 5545 rules: read, check, write, list occurrences
- [`phil/recurrence-bundle`](https://github.com/parler-haut-interagir-librement/recurrence-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/recurrence-bundle)) — A form for repeating events, a column for the rule, and the rule in words
- [`phil/almanac`](https://github.com/parler-haut-interagir-librement/almanac) · ✅ released ([Packagist](https://packagist.org/packages/phil/almanac)) — Easter, Moon phases, seasons and dates in words, for any year
- [`phil/almanac-bundle`](https://github.com/parler-haut-interagir-librement/almanac-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/almanac-bundle)) — Holidays and computed dates in configuration, editable, shown in Twig
- [`phil/scheduled-transitions-bundle`](https://github.com/parler-haut-interagir-librement/scheduled-transitions-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/scheduled-transitions-bundle)) — Publish and unpublish on a schedule, with nobody online
- [`phil/tenancy-bundle`](https://github.com/parler-haut-interagir-librement/tenancy-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/tenancy-bundle)) — Which tenant an account acts in, switched instantly and enforced in every query
- [`phil/feature-flags-bundle`](https://github.com/parler-haut-interagir-librement/feature-flags-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/feature-flags-bundle)) — Turn features off without a deploy, run A/B tests, stop calling a failing service
- [`phil/usage-meter`](https://github.com/parler-haut-interagir-librement/usage-meter) · ✅ released ([Packagist](https://packagist.org/packages/phil/usage-meter)) — Measure what each subject used and refuse an action past its quota
- [`phil/http-cache-tags-bundle`](https://github.com/parler-haut-interagir-librement/http-cache-tags-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/http-cache-tags-bundle)) — Cache whole pages in Varnish or a CDN, purge exactly what an edit changed
- [`phil/api-contract`](https://github.com/parler-haut-interagir-librement/api-contract) · ✅ released ([Packagist](https://packagist.org/packages/phil/api-contract)) — Problem details, deprecation signals and OpenAPI documents checked for HTTP APIs
- [`phil/api-contract-bundle`](https://github.com/parler-haut-interagir-librement/api-contract-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/api-contract-bundle)) — Problem details, replayed idempotent requests and deprecation notices in Symfony
- [`phil/standard-webhooks`](https://github.com/parler-haut-interagir-librement/standard-webhooks) · ✅ released ([Packagist](https://packagist.org/packages/phil/standard-webhooks)) — Sign and verify webhooks to the Standard Webhooks specification
- [`phil/standard-webhooks-bundle`](https://github.com/parler-haut-interagir-librement/standard-webhooks-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/standard-webhooks-bundle)) — Verified webhook deliveries as controller arguments, and signed webhooks sent
- [`phil/usage-meter-bundle`](https://github.com/parler-haut-interagir-librement/usage-meter-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/usage-meter-bundle)) — Usage meters stored with DBAL, rate limiters and purge commands
- [`phil/idempotency`](https://github.com/parler-haut-interagir-librement/idempotency) · ✅ released ([Packagist](https://packagist.org/packages/phil/idempotency)) — Idempotency keys for APIs, Messenger, payment webhooks and double form posts
- [`phil/circuit-breaker`](https://github.com/parler-haut-interagir-librement/circuit-breaker) · ✅ released ([Packagist](https://packagist.org/packages/phil/circuit-breaker)) — One circuit breaker for HTTP clients and feature flags
- [`phil/circuit-breaker-bundle`](https://github.com/parler-haut-interagir-librement/circuit-breaker-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/circuit-breaker-bundle)) — One circuit breaker wired into Symfony HTTP clients and feature flags
- [`phil/console-bundle`](https://github.com/parler-haut-interagir-librement/console-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/console-bundle)) — Console guards per environment and timestamped output
- [`phil/rate-limit-bundle`](https://github.com/parler-haut-interagir-librement/rate-limit-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/rate-limit-bundle)) — Rate limits declared by attribute on routes, forms and APIs
- [`phil/api-keys-bundle`](https://github.com/parler-haut-interagir-librement/api-keys-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/api-keys-bundle)) — Personal access tokens for a public API: scopes, expiry, revocation, quotas
- [`phil/spreadsheet`](https://github.com/parler-haut-interagir-librement/spreadsheet) · ✅ released ([Packagist](https://packagist.org/packages/phil/spreadsheet)) — Read and write XLSX, ODS and CSV
- [`phil/import-wizard`](https://github.com/parler-haut-interagir-librement/import-wizard) · ✅ released ([Packagist](https://packagist.org/packages/phil/import-wizard)) — Guided file import, column by column
- [`phil/json-canvas`](https://github.com/parler-haut-interagir-librement/json-canvas) · ✅ released ([Packagist](https://packagist.org/packages/phil/json-canvas)) — Read and write the open JSON Canvas format
- [`phil/open-data`](https://github.com/parler-haut-interagir-librement/open-data) · ✅ released ([Packagist](https://packagist.org/packages/phil/open-data)) — Publish a site's open data
- [`phil/number-words`](https://github.com/parler-haut-interagir-librement/number-words) · ✅ released ([Packagist](https://packagist.org/packages/phil/number-words)) — Numbers in words on ICU: cardinals, ordinals, gender and amounts, corrected for six languages
- [`phil/natural-dates`](https://github.com/parler-haut-interagir-librement/natural-dates) · ✅ released ([Packagist](https://packagist.org/packages/phil/natural-dates)) — Dates typed in words ("next Thursday 7 pm") understood in each language
- [`phil/timezone-display`](https://github.com/parler-haut-interagir-librement/timezone-display) · ✅ released ([Packagist](https://packagist.org/packages/phil/timezone-display)) — Times shown in the visitor's time zone
- [`phil/rate-limit`](https://github.com/parler-haut-interagir-librement/rate-limit) · ✅ released ([Packagist](https://packagist.org/packages/phil/rate-limit)) — The production guard of Symfony rate limits: the build fails on a limiter that counts per server
- [`phil/safe-http`](https://github.com/parler-haut-interagir-librement/safe-http) · ✅ released ([Packagist](https://packagist.org/packages/phil/safe-http)) — A protected HTTP client for packages that read other sites: SSRF protection, size and time limits
- [`phil/rules`](https://github.com/parler-haut-interagir-librement/rules) · ✅ released ([Packagist](https://packagist.org/packages/phil/rules)) — Fixed, composable conditions evaluated without code, read by prices, promotions and access
- [`phil/rules-bundle`](https://github.com/parler-haut-interagir-librement/rules-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/rules-bundle)) — Named rules in Symfony, their conditions as tagged services
- [`phil/measurement`](https://github.com/parler-haut-interagir-librement/measurement) · ✅ released ([Packagist](https://packagist.org/packages/phil/measurement)) — Units of measure and their conversion, per sales channel
- [`phil/measurement-bundle`](https://github.com/parler-haut-interagir-librement/measurement-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/measurement-bundle)) — Measures in Symfony forms, Doctrine and Twig
- [`phil/custom-fields`](https://github.com/parler-haut-interagir-librement/custom-fields) · ✅ released ([Packagist](https://packagist.org/packages/phil/custom-fields)) — Custom fields: types, field sets applied by category, protected and formula fields
- [`phil/custom-fields-bundle`](https://github.com/parler-haut-interagir-librement/custom-fields-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/custom-fields-bundle)) — Custom fields in Symfony: generated forms and list filters
- [`phil/field-layout`](https://github.com/parler-haut-interagir-librement/field-layout) · ✅ released ([Packagist](https://packagist.org/packages/phil/field-layout)) — Declared layout of edit forms: tabs, widths, visibility conditions
- [`phil/field-layout-bundle`](https://github.com/parler-haut-interagir-librement/field-layout-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/field-layout-bundle)) — Field layouts rendered by a Symfony form theme
- [`phil/tenancy-database-bundle`](https://github.com/parler-haut-interagir-librement/tenancy-database-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/tenancy-database-bundle)) — A database for each tenant, or the shared one, chosen at each request on one Doctrine connection
- [`phil/outbox`](https://github.com/parler-haut-interagir-librement/outbox) · ✅ released ([Packagist](https://packagist.org/packages/phil/outbox)) — Never lose an event after a database write: saved in the same transaction, then delivered with retries
- [`phil/outbox-bundle`](https://github.com/parler-haut-interagir-librement/outbox-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/outbox-bundle)) — phil/outbox in Symfony: events in a Doctrine table, delivered by a command or the Scheduler
- [`phil/timezone-display-bundle`](https://github.com/parler-haut-interagir-librement/timezone-display-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/timezone-display-bundle)) — Show each visitor a time in their own zone in Symfony: Twig functions for the <time> element, the browser's zone offered by a form, the account's zone kept in Doctrine
- [`phil/ddd`](https://github.com/parler-haut-interagir-librement/ddd) · ✅ released ([Packagist](https://packagist.org/packages/phil/ddd)) — The few types every bounded context shares: identifiers, domain events, errors, command and query buses

</details>

<details>
<summary><b>Content &amp; text</b> — ✅ 46 · 🧪 8</summary>

- [`phil/content-bundle`](https://github.com/parler-haut-interagir-librement/content-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-bundle)) — Pages and articles stored by locale, stage and version, published from draft to live
- [`phil/ujo`](https://github.com/parler-haut-interagir-librement/ujo) · ✅ released ([Packagist](https://packagist.org/packages/phil/ujo)) — UJO (Universal JSON Output) documents read strictly, checked block by block, rendered as safe HTML
- [`phil/ujo-bundle`](https://github.com/parler-haut-interagir-librement/ujo-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ujo-bundle)) — UJO (Universal JSON Output) documents in Doctrine, forms and Twig
- [`phil/markup`](https://github.com/parler-haut-interagir-librement/markup) · ✅ released ([Packagist](https://packagist.org/packages/phil/markup)) — Markdown, BBCode, MediaWiki, DokuWiki, Creole, HTML or plain text turned into safe HTML
- [`phil/markup-bundle`](https://github.com/parler-haut-interagir-librement/markup-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/markup-bundle)) — Markup formats rendered safely in Twig and converted to UJO (Universal JSON Output), as Symfony services
- [`phil/block-editor-bundle`](https://github.com/parler-haut-interagir-librement/block-editor-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/block-editor-bundle)) — A block editor for Symfony forms in Stimulus, writing UJO (Universal JSON Output) checked on the server
- [`phil/edit-lock-bundle`](https://github.com/parler-haut-interagir-librement/edit-lock-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/edit-lock-bundle)) — One writer per block: edit leases, presence and saves pushed through Mercure
- [`phil/comments-bundle`](https://github.com/parler-haut-interagir-librement/comments-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/comments-bundle)) — Comments and suggested changes anchored to passages, following the text as it changes
- [`phil/text-diff`](https://github.com/parler-haut-interagir-librement/text-diff) · ✅ released ([Packagist](https://packagist.org/packages/phil/text-diff)) — What changed between two texts, word by word, paragraph by paragraph or block by block
- [`phil/highlight`](https://github.com/parler-haut-interagir-librement/highlight) · ✅ released ([Packagist](https://packagist.org/packages/phil/highlight)) — Code in 24 languages coloured on the server, as plain HTML any stylesheet can theme
- [`phil/css-sanitizer`](https://github.com/parler-haut-interagir-librement/css-sanitizer) · ✅ released ([Packagist](https://packagist.org/packages/phil/css-sanitizer)) — Let people style their pages without their CSS running code, loading what it should not, or leaving its frame
- [`phil/taxonomy-bundle`](https://github.com/parler-haut-interagir-librement/taxonomy-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/taxonomy-bundle)) — Tags and a translated category tree for any resource, with form types
- [`phil/svg-sanitizer`](https://github.com/parler-haut-interagir-librement/svg-sanitizer) · ✅ released ([Packagist](https://packagist.org/packages/phil/svg-sanitizer)) — Purify SVG: allow-list of elements and attributes, no script, no external reference
- [`phil/latex-mathml`](https://github.com/parler-haut-interagir-librement/latex-mathml) · ✅ released ([Packagist](https://packagist.org/packages/phil/latex-mathml)) — LaTeX formulas turned into the MathML that browsers draw, on the server
- [`phil/svg-chart`](https://github.com/parler-haut-interagir-librement/svg-chart) · ✅ released ([Packagist](https://packagist.org/packages/phil/svg-chart)) — Charts drawn as SVG on the server, from the configuration a chart editor already writes
- [`phil/svg-blocks`](https://github.com/parler-haut-interagir-librement/svg-blocks) · ✅ released ([Packagist](https://packagist.org/packages/phil/svg-blocks)) — Formulas, diagrams, charts and QR codes of block documents drawn once, on the server
- [`phil/svg-blocks-bundle`](https://github.com/parler-haut-interagir-librement/svg-blocks-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/svg-blocks-bundle)) — Block drawings made on save in Symfony, with Mermaid in a container
- [`phil/text-diff-bundle`](https://github.com/parler-haut-interagir-librement/text-diff-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/text-diff-bundle)) — Text comparison in Twig and Stimulus
- [`phil/highlight-bundle`](https://github.com/parler-haut-interagir-librement/highlight-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/highlight-bundle)) — Highlighting wired into UJO (Universal JSON Output) rendering and Twig, with a theme
- [`phil/wiki-bundle`](https://github.com/parler-haut-interagir-librement/wiki-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/wiki-bundle)) — A collaborative wiki: pages, compared revisions, `[[links]]`, block locks
- [`phil/faq-bundle`](https://github.com/parler-haut-interagir-librement/faq-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/faq-bundle)) — Frequently asked questions by section, searchable, with structured data
- [`phil/glossary-bundle`](https://github.com/parler-haut-interagir-librement/glossary-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/glossary-bundle)) — A glossary whose terms are linked automatically in texts
- [`phil/timeline-bundle`](https://github.com/parler-haut-interagir-librement/timeline-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/timeline-bundle)) — Timelines of dated content
- [`phil/series-bundle`](https://github.com/parler-haut-interagir-librement/series-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/series-bundle)) — Content series
- [`phil/footnotes-sidenotes`](https://github.com/parler-haut-interagir-librement/footnotes-sidenotes) · ✅ released ([Packagist](https://packagist.org/packages/phil/footnotes-sidenotes)) — Footnotes and side notes
- [`phil/citations`](https://github.com/parler-haut-interagir-librement/citations) · ✅ released ([Packagist](https://packagist.org/packages/phil/citations)) — References in CSL-JSON, BibTeX and RIS import, author-date, note and numeric styles in English and French
- [`phil/content-warnings`](https://github.com/parler-haut-interagir-librement/content-warnings) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-warnings)) — Content warnings for games, books, articles and events, with a translated base list
- [`phil/content-warnings-bundle`](https://github.com/parler-haut-interagir-librement/content-warnings-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-warnings-bundle)) — Content warnings in forms, pages and filters
- [`phil/content-templates`](https://github.com/parler-haut-interagir-librement/content-templates) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-templates)) — Templates for new content
- [`phil/curated-lists`](https://github.com/parler-haut-interagir-librement/curated-lists) · ✅ released ([Packagist](https://packagist.org/packages/phil/curated-lists)) — Hand-picked, annotated lists of content
- [`phil/related-content`](https://github.com/parler-haut-interagir-librement/related-content) · ✅ released ([Packagist](https://packagist.org/packages/phil/related-content)) — Related content and related products
- [`phil/content-transfer`](https://github.com/parler-haut-interagir-librement/content-transfer) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-transfer)) — Move content from one site to another with its media and links
- [`phil/editorial-calendar`](https://github.com/parler-haut-interagir-librement/editorial-calendar) · ✅ released ([Packagist](https://packagist.org/packages/phil/editorial-calendar)) — The editorial calendar of publications
- [`phil/page-protection`](https://github.com/parler-haut-interagir-librement/page-protection) · ✅ released ([Packagist](https://packagist.org/packages/phil/page-protection)) — Pages locked against editing or reserved to roles
- [`phil/reading-progress`](https://github.com/parler-haut-interagir-librement/reading-progress) · ✅ released ([Packagist](https://packagist.org/packages/phil/reading-progress)) — Reading progress through long content
- [`phil/publishing`](https://github.com/parler-haut-interagir-librement/publishing) · ✅ released ([Packagist](https://packagist.org/packages/phil/publishing)) — The PagePublished and PageRetired events and their contract, for what follows a page going online and offline
- [`phil/story-graph`](https://github.com/parler-haut-interagir-librement/story-graph) · ✅ released ([Packagist](https://packagist.org/packages/phil/story-graph)) — A branching story graph for branching lessons and gamebooks
- [`phil/content-access`](https://github.com/parler-haut-interagir-librement/content-access) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-access)) — Content access by entitlement: public, members, tiers, early access, fixed or sliding periods
- [`phil/content-access-bundle`](https://github.com/parler-haut-interagir-librement/content-access-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-access-bundle)) — Content access in Symfony: voters, Twig checks and rule administration
- [`phil/share-links`](https://github.com/parler-haut-interagir-librement/share-links) · ✅ released ([Packagist](https://packagist.org/packages/phil/share-links)) — Named private links to unpublished content, with visit counts and revocation
- [`phil/share-links-bundle`](https://github.com/parler-haut-interagir-librement/share-links-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/share-links-bundle)) — Share links in Symfony: routes, sandboxed preview, revocation
- [`phil/suggested-edits`](https://github.com/parler-haut-interagir-librement/suggested-edits) · ✅ released ([Packagist](https://packagist.org/packages/phil/suggested-edits)) — Suggested edits to a message or to a whole piece of content
- [`phil/form-logic`](https://github.com/parler-haut-interagir-librement/form-logic) · ✅ released ([Packagist](https://packagist.org/packages/phil/form-logic)) — Conditional form logic evaluated the same way in PHP and Stimulus, the server as judge
- [`phil/profile-editorial`](https://github.com/parler-haut-interagir-librement/profile-editorial) · ✅ released ([Packagist](https://packagist.org/packages/phil/profile-editorial)) — One require for the packages that publish editorial content: safe markup, citations, notes and schema.org data
- [`phil/content-transfer-bundle`](https://github.com/parler-haut-interagir-librement/content-transfer-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-transfer-bundle)) — Move content between Symfony sites: packages pulled from another site's API safely, kept in Doctrine until imported, and an identity map that updates instead of copying
- [`phil/content-templates-bundle`](https://github.com/parler-haut-interagir-librement/content-templates-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/content-templates-bundle)) — Content templates and canned replies for Symfony: kept in Doctrine DBAL, picked side by side with a preview of each, filled by the library's closed syntax.
- `phil/credits` · 🧪 in incubation — The credits page of a work: contributors, roles, order
- `phil/content-queries` · 🧪 in incubation — Content lists defined by a query in the administration
- `phil/content-expiry` · 🧪 in incubation — Content that shows its age or expires on a date
- `phil/dictionary` · 🧪 in incubation — A dictionary and thesaurus behind a port
- `phil/release-notes` · 🧪 in incubation — Announced release notes
- `phil/content-archive` · 🧪 in incubation — A portable content archive: faithful UJO (Universal JSON Output), readable Markdown, media
- `phil/live-preview-bundle` · 🧪 in incubation — Live preview on several targets and device sizes, morphed in place by Turbo
- `phil/curated-lists-bundle` · 🧪 in incubation — phil/curated-lists in Symfony: curated lists and their entries kept in your database through Doctrine DBAL, contributions opened by trust level, erased with the account

</details>

<details>
<summary><b>Languages, translation &amp; typography</b> — ✅ 5 · 🧪 2</summary>

- [`phil/translation-bundle`](https://github.com/parler-haut-interagir-librement/translation-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/translation-bundle)) — A translation screen: segments that survive edits, a memory and a checking glossary
- [`phil/translation-memory`](https://github.com/parler-haut-interagir-librement/translation-memory) · ✅ released ([Packagist](https://packagist.org/packages/phil/translation-memory)) — Segment-by-segment translation that reuses past work and keeps terms consistent
- [`phil/typography`](https://github.com/parler-haut-interagir-librement/typography) · ✅ released ([Packagist](https://packagist.org/packages/phil/typography)) — Real quotes, dashes, French spaces and soft hyphens in your HTML, in every language
- [`phil/typography-bundle`](https://github.com/parler-haut-interagir-librement/typography-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/typography-bundle)) — Typography everywhere a Symfony application prints text
- [`phil/locale-dimensions`](https://github.com/parler-haut-interagir-librement/locale-dimensions) · ✅ released ([Packagist](https://packagist.org/packages/phil/locale-dimensions)) — Locales, versions and declared fallback chains, as plain value objects
- `phil/machine-translation` · 🧪 in incubation — Machine-suggested translations, always reviewed
- `phil/translation-ui` · 🧪 in incubation — The screen for translating a site's content and messages

</details>

<details>
<summary><b>Media, documents &amp; print</b> — ✅ 29 · 🧪 5</summary>

- [`phil/media-bundle`](https://github.com/parler-haut-interagir-librement/media-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/media-bundle)) — Uploaded files and images, described, versioned and served at signed URLs
- [`phil/document-import`](https://github.com/parler-haut-interagir-librement/document-import) · ✅ released ([Packagist](https://packagist.org/packages/phil/document-import)) — Word-processing documents, Markdown and HTML turned into UJO (Universal JSON Output), with a report of what did not fit
- [`phil/epub`](https://github.com/parler-haut-interagir-librement/epub) · ✅ released ([Packagist](https://packagist.org/packages/phil/epub)) — EPUB 3 books from your HTML, valid for EPUBCheck and readable by assistive technologies
- [`phil/fonts`](https://github.com/parler-haut-interagir-librement/fonts) · ✅ released ([Packagist](https://packagist.org/packages/phil/fonts)) — What a font file says about itself — names, weight, embedding licence — and its `@font-face`
- [`phil/paged-media`](https://github.com/parler-haut-interagir-librement/paged-media) · ✅ released ([Packagist](https://packagist.org/packages/phil/paged-media)) — PDFs behind one API: a native writer with no dependency, form fields, print, a Gotenberg client
- [`phil/paged-media-bundle`](https://github.com/parler-haut-interagir-librement/paged-media-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/paged-media-bundle)) — PDFs in Symfony, from a native writer or Gotenberg, through one service, now or through Messenger
- [`phil/print-preflight`](https://github.com/parler-haut-interagir-librement/print-preflight) · ✅ released ([Packagist](https://packagist.org/packages/phil/print-preflight)) — Catch what a printer would refuse before the file reaches it
- [`phil/document-import-bundle`](https://github.com/parler-haut-interagir-librement/document-import-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/document-import-bundle)) — Document import wired into the media library
- [`phil/fonts-bundle`](https://github.com/parler-haut-interagir-librement/fonts-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/fonts-bundle)) — A font folder as a catalogue, `@font-face` CSS and a licence register checked by a command
- [`phil/epub-bundle`](https://github.com/parler-haut-interagir-librement/epub-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/epub-bundle)) — EPUB books in Symfony, built from sources declared by attribute, now or through Messenger
- [`phil/print-preflight-bundle`](https://github.com/parler-haut-interagir-librement/print-preflight-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/print-preflight-bundle)) — Printer profiles and checks by attribute, documents checked before they go to print
- [`phil/print-compositor`](https://github.com/parler-haut-interagir-librement/print-compositor) · ✅ released ([Packagist](https://packagist.org/packages/phil/print-compositor)) — Garment mock-ups and print files, one layer per ink
- [`phil/qr-code`](https://github.com/parler-haut-interagir-librement/qr-code) · ✅ released ([Packagist](https://packagist.org/packages/phil/qr-code)) — QR codes in plain PHP, Reed-Solomon included, in SVG and PNG
- [`phil/qr-code-bundle`](https://github.com/parler-haut-interagir-librement/qr-code-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/qr-code-bundle)) — QR codes in Twig, routes and typed contents (URL, vCard, Wi-Fi, iCalendar)
- [`phil/gallery-bundle`](https://github.com/parler-haut-interagir-librement/gallery-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/gallery-bundle)) — Photo galleries by album and by event
- [`phil/video-bundle`](https://github.com/parler-haut-interagir-librement/video-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/video-bundle)) — Hosted or linked videos, subtitles and chapters
- [`phil/live-stream-bundle`](https://github.com/parler-haut-interagir-librement/live-stream-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/live-stream-bundle)) — Live streams announced, embedded and archived
- [`phil/transcription`](https://github.com/parler-haut-interagir-librement/transcription) · ✅ released ([Packagist](https://packagist.org/packages/phil/transcription)) — Audio and video transcription behind a port
- [`phil/avatar`](https://github.com/parler-haut-interagir-librement/avatar) · ✅ released ([Packagist](https://packagist.org/packages/phil/avatar)) — Generated avatars
- [`phil/document-preview`](https://github.com/parler-haut-interagir-librement/document-preview) · ✅ released ([Packagist](https://packagist.org/packages/phil/document-preview)) — Document previews
- [`phil/pdf-watermark`](https://github.com/parler-haut-interagir-librement/pdf-watermark) · ✅ released ([Packagist](https://packagist.org/packages/phil/pdf-watermark)) — Personalised watermarks on sold PDFs
- [`phil/braille-export`](https://github.com/parler-haut-interagir-librement/braille-export) · ✅ released ([Packagist](https://packagist.org/packages/phil/braille-export)) — Contracted or uncontracted braille export of a document
- [`phil/paged-media-weasyprint`](https://github.com/parler-haut-interagir-librement/paged-media-weasyprint) · ✅ released ([Packagist](https://packagist.org/packages/phil/paged-media-weasyprint)) — The WeasyPrint engine for paged media: HTML and CSS laid out as PDF, offline
- [`phil/creation-disclosure`](https://github.com/parler-haut-interagir-librement/creation-disclosure) · ✅ released ([Packagist](https://packagist.org/packages/phil/creation-disclosure)) — How a work was made, declared part by part in the IPTC Digital Source Type vocabulary
- [`phil/audio`](https://github.com/parler-haut-interagir-librement/audio) · ✅ released ([Packagist](https://packagist.org/packages/phil/audio)) — Audio: optional transcoding, waveform, clips and an accessible player that works without JavaScript
- [`phil/audio-bundle`](https://github.com/parler-haut-interagir-librement/audio-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/audio-bundle)) — Audio in Symfony: player component, uploads and transcoding jobs
- [`phil/timed-text`](https://github.com/parler-haut-interagir-librement/timed-text) · ✅ released ([Packagist](https://packagist.org/packages/phil/timed-text)) — Timed text read and written: WebVTT, SRT, chapters and Podcasting 2.0 transcripts
- [`phil/braille-export-liblouis`](https://github.com/parler-haut-interagir-librement/braille-export-liblouis) · ✅ released ([Packagist](https://packagist.org/packages/phil/braille-export-liblouis)) — The braille export adapter that calls liblouis
- [`phil/slides-bundle`](https://github.com/parler-haut-interagir-librement/slides-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/slides-bundle)) — Slides read from a UJO document, with presenter mode, notes, timer and PDF export
- `phil/podcast-bundle` · 🧪 in incubation — Podcasts: episodes, Podcasting 2.0 feeds, chapters, transcripts
- `phil/image-editor` · 🧪 in incubation — An image editor: crop, rotate, filters, annotations
- `phil/demo-videos` · 🧪 in incubation — Demo videos of a product or package
- `phil/music-bundle` · 🧪 in incubation — An artist's or band's music: albums, tracks, sales and listening without purchase
- `phil/diagram` · 🧪 in incubation — Diagrams written as text and rendered as SVG on the server, with a text description

</details>

<details>
<summary><b>Search, SEO &amp; the open web</b> — ✅ 20 · 🧪 5</summary>

- [`phil/search-bundle`](https://github.com/parler-haut-interagir-librement/search-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/search-bundle)) — Full-text search over your own resources, kept up to date at each Doctrine flush
- [`phil/search-loupe`](https://github.com/parler-haut-interagir-librement/search-loupe) · ✅ released ([Packagist](https://packagist.org/packages/phil/search-loupe)) — Typo-tolerant search in SQLite files, with no server to run
- [`phil/sitemap`](https://github.com/parler-haut-interagir-librement/sitemap) · ✅ released ([Packagist](https://packagist.org/packages/phil/sitemap)) — Sitemap XML built from checked pages, cut to the protocol's limits
- [`phil/sitemap-bundle`](https://github.com/parler-haut-interagir-librement/sitemap-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/sitemap-bundle)) — `/sitemap.xml` from route options, URL providers and an event
- [`phil/search-synonyms`](https://github.com/parler-haut-interagir-librement/search-synonyms) · ✅ released ([Packagist](https://packagist.org/packages/phil/search-synonyms)) — Search synonyms per language: equivalent and one-way rules, validated, kept in files or the application's store
- [`phil/social-cards`](https://github.com/parler-haut-interagir-librement/social-cards) · ✅ released ([Packagist](https://packagist.org/packages/phil/social-cards)) — Open Graph tags and generated share images
- [`phil/social-cards-bundle`](https://github.com/parler-haut-interagir-librement/social-cards-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/social-cards-bundle)) — Share metadata and generated cards in Symfony, with a preview of incoming links
- [`phil/structured-data`](https://github.com/parler-haut-interagir-librement/structured-data) · ✅ released ([Packagist](https://packagist.org/packages/phil/structured-data)) — A page's schema.org graph assembled from JSON-LD pieces
- [`phil/structured-data-bundle`](https://github.com/parler-haut-interagir-librement/structured-data-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/structured-data-bundle)) — A page's schema.org graph in Symfony, with a command that checks it
- [`phil/feed-bundle`](https://github.com/parler-haut-interagir-librement/feed-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/feed-bundle)) — RSS, Atom and JSON Feed of any content
- [`phil/seo-check`](https://github.com/parler-haut-interagir-librement/seo-check) · ✅ released ([Packagist](https://packagist.org/packages/phil/seo-check)) — SEO checks at publication: title, description, links, structured data
- [`phil/link-checker`](https://github.com/parler-haut-interagir-librement/link-checker) · ✅ released ([Packagist](https://packagist.org/packages/phil/link-checker)) — Find and report dead links
- [`phil/redirects-bundle`](https://github.com/parler-haut-interagir-librement/redirects-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/redirects-bundle)) — Managed 301 redirects, 404 tracking, old domains
- [`phil/short-link-bundle`](https://github.com/parler-haut-interagir-librement/short-link-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/short-link-bundle)) — Short links on a dedicated domain, visits counted without tracking
- [`phil/well-known-bundle`](https://github.com/parler-haut-interagir-librement/well-known-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/well-known-bundle)) — `/.well-known/` endpoints: security.txt, change-password, WebFinger, nodeinfo
- [`phil/webmention-bundle`](https://github.com/parler-haut-interagir-librement/webmention-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/webmention-bundle)) — Send and receive Webmentions
- [`phil/embed-bundle`](https://github.com/parler-haut-interagir-librement/embed-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/embed-bundle)) — Embeddable features for other sites: a token signed for one origin, `frame-ancestors` for it alone
- [`phil/search-console`](https://github.com/parler-haut-interagir-librement/search-console) · ✅ released ([Packagist](https://packagist.org/packages/phil/search-console)) — Google Search Console data, read for any site
- [`phil/search-console-bundle`](https://github.com/parler-haut-interagir-librement/search-console-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/search-console-bundle)) — Search Console in Symfony: credentials, scheduled fetches, dashboard widgets
- [`phil/feed-import`](https://github.com/parler-haut-interagir-librement/feed-import) · ✅ released ([Packagist](https://packagist.org/packages/phil/feed-import)) — RSS and Atom feeds imported as content
- `phil/indexnow` · 🧪 in incubation — Notify search engines through IndexNow
- `phil/indexnow-bundle` · 🧪 in incubation — IndexNow in Symfony: the key file served, published or retired pages sent after the response
- `phil/activitypub-bundle` · 🧪 in incubation — Full ActivityPub federation for members (opt-in) and groups
- `phil/oembed-bundle` · 🧪 in incubation — An oEmbed provider for your pages
- `phil/sitemap-visual` · 🧪 in incubation — A visual site map for visitors

</details>

<details>
<summary><b>Identity, access &amp; security</b> — ✅ 36</summary>

- [`phil/user-secrets-bundle`](https://github.com/parler-haut-interagir-librement/user-secrets-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/user-secrets-bundle)) — Keys people lend your application, sealed and theirs alone
- [`phil/bot-detection-bundle`](https://github.com/parler-haut-interagir-librement/bot-detection-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/bot-detection-bundle)) — Tell a robot from a human in the browser, without a CAPTCHA
- [`phil/spam-protection`](https://github.com/parler-haut-interagir-librement/spam-protection) · ✅ released ([Packagist](https://packagist.org/packages/phil/spam-protection)) — Spot spam in a form submission without a CAPTCHA, in plain PHP
- [`phil/spam-protection-bundle`](https://github.com/parler-haut-interagir-librement/spam-protection-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/spam-protection-bundle)) — Keep spam out of Symfony forms without a CAPTCHA, a third party or an identifier
- [`phil/identity-provider-bundle`](https://github.com/parler-haut-interagir-librement/identity-provider-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/identity-provider-bundle)) — An OpenID Connect provider for Symfony: passkeys, passwords, TOTP, step-up
- [`phil/identity-provider-google-bundle`](https://github.com/parler-haut-interagir-librement/identity-provider-google-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/identity-provider-google-bundle)) — Google sign-in for the identity provider, the first federated sign-in package
- [`phil/identity-client-bundle`](https://github.com/parler-haut-interagir-librement/identity-client-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/identity-client-bundle)) — Connect a Symfony site to an OpenID provider, on Symfony 8.2's `oidc_login`
- [`phil/saml-sp`](https://github.com/parler-haut-interagir-librement/saml-sp) · ✅ released ([Packagist](https://packagist.org/packages/phil/saml-sp)) — Sign people in with their organisation's account: a SAML 2.0 service provider in pure PHP
- [`phil/saml-sp-bundle`](https://github.com/parler-haut-interagir-librement/saml-sp-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/saml-sp-bundle)) — SAML 2.0 sign-on in Symfony, one identity provider per organisation, accounts created on first login
- [`phil/organizations-bundle`](https://github.com/parler-haut-interagir-librement/organizations-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/organizations-bundle)) — Organisations, roles and invitations
- [`phil/access-bundle`](https://github.com/parler-haut-interagir-librement/access-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/access-bundle)) — Per-item visibility, sharing levels that expire, access groups and a logged “view as this member”
- [`phil/webauthn-step-up`](https://github.com/parler-haut-interagir-librement/webauthn-step-up) · ✅ released ([Packagist](https://packagist.org/packages/phil/webauthn-step-up)) — Confirm a sensitive action with a passkey
- [`phil/passwords`](https://github.com/parler-haut-interagir-librement/passwords) · ✅ released ([Packagist](https://packagist.org/packages/phil/passwords)) — A strength meter with its own dictionaries, k-anonymous breach checks, generation
- [`phil/browser-security-bundle`](https://github.com/parler-haut-interagir-librement/browser-security-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/browser-security-bundle)) — The protections a Symfony application asks of the browser: CSP with nonces, HSTS, signed cookies
- [`phil/route-access-check`](https://github.com/parler-haut-interagir-librement/route-access-check) · ✅ released ([Packagist](https://packagist.org/packages/phil/route-access-check)) — Fail CI when a route has no access rule
- [`phil/route-access-check-bundle`](https://github.com/parler-haut-interagir-librement/route-access-check-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/route-access-check-bundle)) — The route access check as a Symfony command, with a baseline and a strict mode
- [`phil/upload-scan`](https://github.com/parler-haut-interagir-librement/upload-scan) · ✅ released ([Packagist](https://packagist.org/packages/phil/upload-scan)) — Antivirus scanning of uploads behind a port
- [`phil/upload-scan-bundle`](https://github.com/parler-haut-interagir-librement/upload-scan-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/upload-scan-bundle)) — Upload scanning in Symfony: a file constraint, quarantine and rescans
- [`phil/fraud-signals`](https://github.com/parler-haut-interagir-librement/fraud-signals) · ✅ released ([Packagist](https://packagist.org/packages/phil/fraud-signals)) — Fraud signals on orders and sign-ups
- [`phil/trust-levels`](https://github.com/parler-haut-interagir-librement/trust-levels) · ✅ released ([Packagist](https://packagist.org/packages/phil/trust-levels)) — Trust levels that open rights with activity
- [`phil/verification-marks`](https://github.com/parler-haut-interagir-librement/verification-marks) · ✅ released ([Packagist](https://packagist.org/packages/phil/verification-marks)) — Verified-account marks
- [`phil/invitations`](https://github.com/parler-haut-interagir-librement/invitations) · ✅ released ([Packagist](https://packagist.org/packages/phil/invitations)) — Member invitations, with limits
- [`phil/resource-permissions`](https://github.com/parler-haut-interagir-librement/resource-permissions) · ✅ released ([Packagist](https://packagist.org/packages/phil/resource-permissions)) — Per-resource permissions inherited down a tree, the most specific one winning
- [`phil/access-codes`](https://github.com/parler-haut-interagir-librement/access-codes) · ✅ released ([Packagist](https://packagist.org/packages/phil/access-codes)) — Single-use codes in named batches, with a redemption page and codes stored hashed
- [`phil/access-links`](https://github.com/parler-haut-interagir-librement/access-links) · ✅ released ([Packagist](https://packagist.org/packages/phil/access-links)) — Invitations by personal link: token, validity, reminders, editable reply
- [`phil/delegated-accounts`](https://github.com/parler-haut-interagir-librement/delegated-accounts) · ✅ released ([Packagist](https://packagist.org/packages/phil/delegated-accounts)) — A parent manages the accounts of their minor children, with age checks
- [`phil/incident-mode-bundle`](https://github.com/parler-haut-interagir-librement/incident-mode-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/incident-mode-bundle)) — Pause sign-ups, invitations or forms during an attack, with an honest public notice and lifting at the end
- [`phil/profile-secure-input`](https://github.com/parler-haut-interagir-librement/profile-secure-input) · ✅ released ([Packagist](https://packagist.org/packages/phil/profile-secure-input)) — One require for the packages that guard what users send: addresses, outgoing fetches, rates, spam and uploads
- [`phil/cors-bundle`](https://github.com/parler-haut-interagir-librement/cors-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/cors-bundle)) — Let browsers call your API from the origins you allow: per-path CORS rules, preflight answered early, no wildcard with credentials
- [`phil/identity-provider-apple-bundle`](https://github.com/parler-haut-interagir-librement/identity-provider-apple-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/identity-provider-apple-bundle)) — Sign in with Apple for the identity provider, private relay included, sessions ended when access is revoked
- [`phil/webauthn-fixtures`](https://github.com/parler-haut-interagir-librement/webauthn-fixtures) · ✅ released ([Packagist](https://packagist.org/packages/phil/webauthn-fixtures)) — Software authenticators and CBOR writers for testing passkey code: ES256, RS256 and EdDSA keys, registrations, sign-ins and tampered answers
- [`phil/webauthn`](https://github.com/parler-haut-interagir-librement/webauthn) · ✅ released ([Packagist](https://packagist.org/packages/phil/webauthn)) — Passkey checks without a WebAuthn framework: ES256, RS256 and EdDSA keys, bounded CBOR, signatures and counters
- [`phil/verification-marks-bundle`](https://github.com/parler-haut-interagir-librement/verification-marks-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/verification-marks-bundle)) — Verification marks in Symfony: sites and domains proven through safe HTTP and DNS, rechecked on schedule
- [`phil/fraud-signals-bundle`](https://github.com/parler-haut-interagir-librement/fraud-signals-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/fraud-signals-bundle)) — phil/fraud-signals in Symfony: signals and policy from configuration, counters shared by the workers, IP and email domain lists downloaded by a command
- [`phil/secrets-rotation-bundle`](https://github.com/parler-haut-interagir-librement/secrets-rotation-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/secrets-rotation-bundle)) — phil/secrets-rotation in Symfony: key rings in files, a daily advance, rotate and compromise commands
- [`phil/delegated-accounts-bundle`](https://github.com/parler-haut-interagir-librement/delegated-accounts-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/delegated-accounts-bundle)) — Acting for someone else without sharing a password, in Symfony: who may act for whom, and for which account each session acts

</details>

<details>
<summary><b>Privacy, accessibility &amp; compliance</b> — ✅ 22</summary>

- [`phil/privacy-bundle`](https://github.com/parler-haut-interagir-librement/privacy-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/privacy-bundle)) — Declare personal fields, redact logs, answer access and erasure requests (Loi 25, GDPR)
- [`phil/analytics-bundle`](https://github.com/parler-haut-interagir-librement/analytics-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/analytics-bundle)) — Visits counted in daily aggregates, never tied to a person
- [`phil/audit-bundle`](https://github.com/parler-haut-interagir-librement/audit-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/audit-bundle)) — An append-only, tamper-evident audit trail that still lets you erase personal information
- [`phil/ip-anonymizer`](https://github.com/parler-haut-interagir-librement/ip-anonymizer) · ✅ released ([Packagist](https://packagist.org/packages/phil/ip-anonymizer)) — Truncate, salt-hash and generalise IP addresses
- [`phil/legal-notices`](https://github.com/parler-haut-interagir-librement/legal-notices) · ✅ released ([Packagist](https://packagist.org/packages/phil/legal-notices)) — A site's legal notices and privacy policy
- [`phil/terms-bundle`](https://github.com/parler-haut-interagir-librement/terms-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/terms-bundle)) — Versioned terms of use and their acceptance
- [`phil/accessibility-check`](https://github.com/parler-haut-interagir-librement/accessibility-check) · ✅ released ([Packagist](https://packagist.org/packages/phil/accessibility-check)) — Accessibility checks at publication: alt texts, heading order, contrast
- [`phil/accessibility-statement`](https://github.com/parler-haut-interagir-librement/accessibility-statement) · ✅ released ([Packagist](https://packagist.org/packages/phil/accessibility-statement)) — Versioned accessibility statements: conformance claimed, unmet criteria, alternatives and the feedback contact
- [`phil/accessibility-info`](https://github.com/parler-haut-interagir-librement/accessibility-info) · ✅ released ([Packagist](https://packagist.org/packages/phil/accessibility-info)) — Accessibility information for a venue or event
- [`phil/easy-read`](https://github.com/parler-haut-interagir-librement/easy-read) · ✅ released ([Packagist](https://packagist.org/packages/phil/easy-read)) — Easy-read versions of content, and their checks
- [`phil/age-gate`](https://github.com/parler-haut-interagir-librement/age-gate) · ✅ released ([Packagist](https://packagist.org/packages/phil/age-gate)) — Declarative age checks for content or listings
- [`phil/heatmaps`](https://github.com/parler-haut-interagir-librement/heatmaps) · ✅ released ([Packagist](https://packagist.org/packages/phil/heatmaps)) — Aggregated heatmaps, with no identifier
- [`phil/accessibility-statement-bundle`](https://github.com/parler-haut-interagir-librement/accessibility-statement-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/accessibility-statement-bundle)) — A versioned accessibility statement page in English and French, with a footer link
- [`phil/legal-notices-bundle`](https://github.com/parler-haut-interagir-librement/legal-notices-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/legal-notices-bundle)) — Legal notice and privacy policy pages, per locale, with every version at its own address
- [`phil/indexing-consent`](https://github.com/parler-haut-interagir-librement/indexing-consent) · ✅ released ([Packagist](https://packagist.org/packages/phil/indexing-consent)) — A public record's reach decided by the person it is about: listed, unindexed or unlisted
- [`phil/guardian-consent`](https://github.com/parler-haut-interagir-librement/guardian-consent) · ✅ released ([Packagist](https://packagist.org/packages/phil/guardian-consent)) — Age brackets and parental consent for minors under 14, as Quebec privacy law requires
- [`phil/account-lifecycle`](https://github.com/parler-haut-interagir-librement/account-lifecycle) · ✅ released ([Packagist](https://packagist.org/packages/phil/account-lifecycle)) — Inactive accounts warned, deactivated, then deleted or anonymized
- [`phil/audit-viewer-bundle`](https://github.com/parler-haut-interagir-librement/audit-viewer-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/audit-viewer-bundle)) — The audit log of phil/audit-bundle, read in an EasyAdmin back office
- [`phil/age-gate-bundle`](https://github.com/parler-haut-interagir-librement/age-gate-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/age-gate-bundle)) — Open content by its minimum age in Symfony: a neutral form that asks for an age bracket, the answer kept in the session for the visit, a voter for is_granted()
- [`phil/easy-read-bundle`](https://github.com/parler-haut-interagir-librement/easy-read-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/easy-read-bundle)) — phil/easy-read in Symfony: versions kept in Doctrine, forms to write and review them, and the validated version shown beside its source in Twig
- [`phil/guardian-consent-bundle`](https://github.com/parler-haut-interagir-librement/guardian-consent-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/guardian-consent-bundle)) — phil/guardian-consent in Symfony: age brackets and parental consent for minors under 14
- [`phil/accessibility-info-bundle`](https://github.com/parler-haut-interagir-librement/accessibility-info-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/accessibility-info-bundle)) — phil/accessibility-info in Symfony: the accessibility of a venue or event, kept, shown and checked for gaps

</details>

<details>
<summary><b>Community</b> — ✅ 41 · 🧪 12</summary>

- [`phil/chat-community`](https://github.com/parler-haut-interagir-librement/chat-community) · ✅ released ([Packagist](https://packagist.org/packages/phil/chat-community)) — Link a community to a chat service: linked roles, mirrored events, announcements
- [`phil/forum-bundle`](https://github.com/parler-haut-interagir-librement/forum-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/forum-bundle)) — Forums by section, with chat, reporting and per-section moderation
- [`phil/moderation-bundle`](https://github.com/parler-haut-interagir-librement/moderation-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/moderation-bundle)) — One report queue for forums, comments, reactions, listings and messages
- [`phil/reactions-bundle`](https://github.com/parler-haut-interagir-librement/reactions-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/reactions-bundle)) — Reactions to content, one per member, list chosen per site
- [`phil/mentions-bundle`](https://github.com/parler-haut-interagir-librement/mentions-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/mentions-bundle)) — @mentions in texts, and their notifications
- [`phil/follow-bundle`](https://github.com/parler-haut-interagir-librement/follow-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/follow-bundle)) — Follow content, threads, listings or members
- [`phil/conversation-bundle`](https://github.com/parler-haut-interagir-librement/conversation-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/conversation-bundle)) — Private messages one-to-one or in groups, encrypted at rest
- [`phil/groups-bundle`](https://github.com/parler-haut-interagir-librement/groups-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/groups-bundle)) — Member groups
- [`phil/profiles-bundle`](https://github.com/parler-haut-interagir-librement/profiles-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/profiles-bundle)) — A member's public page: what they show, and to whom
- [`phil/reviews-bundle`](https://github.com/parler-haut-interagir-librement/reviews-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/reviews-bundle)) — Moderated reviews and ratings of products, games or places
- [`phil/poll-bundle`](https://github.com/parler-haut-interagir-librement/poll-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/poll-bundle)) — Anonymous polls with votes changed by receipt, and Meek's single transferable vote with its rounds
- [`phil/poll`](https://github.com/parler-haut-interagir-librement/poll) · ✅ released ([Packagist](https://packagist.org/packages/phil/poll)) — A voting engine: ballots checked against their poll's rules, counted into standings
- [`phil/survey-bundle`](https://github.com/parler-haut-interagir-librement/survey-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/survey-bundle)) — Questionnaires with sections and conditional logic
- [`phil/ideas-bundle`](https://github.com/parler-haut-interagir-librement/ideas-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ideas-bundle)) — An idea box with statuses and votes
- [`phil/qa-bundle`](https://github.com/parler-haut-interagir-librement/qa-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/qa-bundle)) — Questions and answers, the best one accepted
- [`phil/code-of-conduct`](https://github.com/parler-haut-interagir-librement/code-of-conduct) · ✅ released ([Packagist](https://packagist.org/packages/phil/code-of-conduct)) — A code of conduct, its acceptance and its reports
- [`phil/onboarding-bundle`](https://github.com/parler-haut-interagir-librement/onboarding-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/onboarding-bundle)) — Welcoming new members: steps, guided tour, checklist
- [`phil/bookmarks-bundle`](https://github.com/parler-haut-interagir-librement/bookmarks-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/bookmarks-bundle)) — Members' bookmarks, sorted into lists
- [`phil/user-lists`](https://github.com/parler-haut-interagir-librement/user-lists) · ✅ released ([Packagist](https://packagist.org/packages/phil/user-lists)) — Lists of members kept by a member
- [`phil/listings`](https://github.com/parler-haut-interagir-librement/listings) · ✅ released ([Packagist](https://packagist.org/packages/phil/listings)) — The listings core: criteria, expiry, replies, moderation
- [`phil/matchmaking-bundle`](https://github.com/parler-haut-interagir-librement/matchmaking-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/matchmaking-bundle)) — Find partners: criteria, approximate place or online, safety first
- [`phil/tasks-bundle`](https://github.com/parler-haut-interagir-librement/tasks-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/tasks-bundle)) — Team tasks and kanban boards
- [`phil/collab-whiteboard`](https://github.com/parler-haut-interagir-librement/collab-whiteboard) · ✅ released ([Packagist](https://packagist.org/packages/phil/collab-whiteboard)) — A shared real-time whiteboard
- [`phil/mind-map`](https://github.com/parler-haut-interagir-librement/mind-map) · ✅ released ([Packagist](https://packagist.org/packages/phil/mind-map)) — A shared mind map
- [`phil/secret-santa`](https://github.com/parler-haut-interagir-librement/secret-santa) · ✅ released ([Packagist](https://packagist.org/packages/phil/secret-santa)) — Gift exchanges drawn at random
- [`phil/ownership-transfer`](https://github.com/parler-haut-interagir-librement/ownership-transfer) · ✅ released ([Packagist](https://packagist.org/packages/phil/ownership-transfer)) — Transfer ownership of content or a group to another member
- [`phil/membership-bundle`](https://github.com/parler-haut-interagir-librement/membership-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/membership-bundle)) — Membership of an organisation: dues, member card, renewal
- [`phil/spaces`](https://github.com/parler-haut-interagir-librement/spaces) · ✅ released ([Packagist](https://packagist.org/packages/phil/spaces)) — A registry of the modules a group or an organization switches on
- [`phil/ranking`](https://github.com/parler-haut-interagir-librement/ranking) · ✅ released ([Packagist](https://packagist.org/packages/phil/ranking)) — Popular, active, controversial and best-of sorts, shared by forum, ideas and Q&A
- [`phil/reputation`](https://github.com/parler-haut-interagir-librement/reputation) · ✅ released ([Packagist](https://packagist.org/packages/phil/reputation)) — Reputation from peer votes, with a daily cap and no downvotes
- [`phil/community-notes`](https://github.com/parler-haut-interagir-librement/community-notes) · ✅ released ([Packagist](https://packagist.org/packages/phil/community-notes)) — Community notes published by an explainable cross-agreement rule
- [`phil/user-blocks`](https://github.com/parler-haut-interagir-librement/user-blocks) · ✅ released ([Packagist](https://packagist.org/packages/phil/user-blocks)) — Ignore or mute a member, group, domain or keywords
- [`phil/watched-words`](https://github.com/parler-haut-interagir-librement/watched-words) · ✅ released ([Packagist](https://packagist.org/packages/phil/watched-words)) — Watched words that block, hold, flag, replace or tag
- [`phil/incident-mode`](https://github.com/parler-haut-interagir-librement/incident-mode) · ✅ released ([Packagist](https://packagist.org/packages/phil/incident-mode)) — A standalone incident mode: presets, mandatory duration, automatic lifting
- [`phil/elections-bundle`](https://github.com/parler-haut-interagir-librement/elections-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/elections-bundle)) — Moderator elections by single transferable vote
- [`phil/milestones`](https://github.com/parler-haut-interagir-librement/milestones) · ✅ released ([Packagist](https://packagist.org/packages/phil/milestones)) — Milestones on a counter and a production threshold for an item
- [`phil/milestones-bundle`](https://github.com/parler-haut-interagir-librement/milestones-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/milestones-bundle)) — Milestones in Symfony: counters tied to site events, progress in Twig
- [`phil/habits`](https://github.com/parler-haut-interagir-librement/habits) · ✅ released ([Packagist](https://packagist.org/packages/phil/habits)) — A habit tracker with streaks and a smoothed strength score
- [`phil/trust-levels-bundle`](https://github.com/parler-haut-interagir-librement/trust-levels-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/trust-levels-bundle)) — Trust levels in Symfony: rights opened as members earn trust, hidden content and pseudonyms moderated
- [`phil/ownership-transfer-bundle`](https://github.com/parler-haut-interagir-librement/ownership-transfer-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ownership-transfer-bundle)) — Hand pages, courses and groups to other members in Symfony: offers behind a fresh sign-in, pages to accept or decline, transfers in Doctrine, offers expired on schedule
- [`phil/expense-split`](https://github.com/parler-haut-interagir-librement/expense-split) · ✅ released ([Packagist](https://packagist.org/packages/phil/expense-split)) — Split a group's expenses
- `phil/classifieds-bundle` · 🧪 in incubation — Classified ads between members, without payment
- `phil/job-board-bundle` · 🧪 in incubation — A community's job and contract offers
- `phil/roadmap-bundle` · 🧪 in incubation — A public roadmap and its votes
- `phil/family-tree` · 🧪 in incubation — A family tree
- `phil/assembly-bundle` · 🧪 in incubation — General assemblies: notice, proposals, votes, minutes
- `phil/budget-transparency` · 🧪 in incubation — An organisation's budget published and explained
- `phil/sponsors-bundle` · 🧪 in incubation — Sponsors and their tiers
- `phil/press-kit-bundle` · 🧪 in incubation — A press kit: logos, photos, biographies, releases
- `phil/watch-party` · 🧪 in incubation — Listen or watch together in sync, with a moderated chat
- `phil/user-blocks-bundle` · 🧪 in incubation — Member blocks and keyword filters in Symfony: stored in Doctrine, erased with the account
- `phil/user-lists-bundle` · 🧪 in incubation — phil/user-lists in Symfony: members' lists kept in your database through Doctrine DBAL, bounds held under lock, blocked members kept off, erased with the account
- `phil/secret-santa-bundle` · 🧪 in incubation — Secret Santa in Symfony: exchanges sealed at rest, and an organizer who never sees the pairs

</details>

<details>
<summary><b>Learning &amp; credentials</b> — ✅ 16</summary>

- [`phil/open-badges`](https://github.com/parler-haut-interagir-librement/open-badges) · ✅ released ([Packagist](https://packagist.org/packages/phil/open-badges)) — Issue, sign, verify, bake and revoke Open Badges 3.0 credentials
- [`phil/open-badges-bundle`](https://github.com/parler-haut-interagir-librement/open-badges-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/open-badges-bundle)) — Issuer profile, public key and verification page for Open Badges
- [`phil/certificates-bundle`](https://github.com/parler-haut-interagir-librement/certificates-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/certificates-bundle)) — Verifiable certificates: criteria, PDF with QR code, public registry
- [`phil/courses-bundle`](https://github.com/parler-haut-interagir-librement/courses-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/courses-bundle)) — Online courses: modules, lessons, progress
- [`phil/mentoring-bundle`](https://github.com/parler-haut-interagir-librement/mentoring-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/mentoring-bundle)) — Mentoring: matching, sessions, follow-up
- [`phil/assessment`](https://github.com/parler-haut-interagir-librement/assessment) · ✅ released ([Packagist](https://packagist.org/packages/phil/assessment)) — Assessment: question types, certainty-based marking, a versioned question bank
- [`phil/assessment-bundle`](https://github.com/parler-haut-interagir-librement/assessment-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/assessment-bundle)) — Assessment in Symfony: quiz screens, attempts and question bank administration
- [`phil/competencies`](https://github.com/parler-haut-interagir-librement/competencies) · ✅ released ([Packagist](https://packagist.org/packages/phil/competencies)) — Competency frameworks, learning plans and Open Badges alignments
- [`phil/peer-review`](https://github.com/parler-haut-interagir-librement/peer-review) · ✅ released ([Packagist](https://packagist.org/packages/phil/peer-review)) — Peer assessment in phases, with a double grade and optional grader calibration
- [`phil/proposal-review`](https://github.com/parler-haut-interagir-librement/proposal-review) · ✅ released ([Packagist](https://packagist.org/packages/phil/proposal-review)) — One jury review engine for calls, courses and contests, with pairwise voting
- [`phil/spaced-repetition`](https://github.com/parler-haut-interagir-librement/spaced-repetition) · ✅ released ([Packagist](https://packagist.org/packages/phil/spaced-repetition)) — Generic spaced repetition: the FSRS algorithm, cards and reviews
- [`phil/lti-bundle`](https://github.com/parler-haut-interagir-librement/lti-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/lti-bundle)) — LTI 1.3 in Symfony: a tool, a platform, or both, from one configuration
- [`phil/lti`](https://github.com/parler-haut-interagir-librement/lti) · ✅ released ([Packagist](https://packagist.org/packages/phil/lti)) — LTI 1.3 in plain PHP, on both sides: a tool that platforms launch, and a platform that launches tools
- [`phil/elearning-packages`](https://github.com/parler-haut-interagir-librement/elearning-packages) · ✅ released ([Packagist](https://packagist.org/packages/phil/elearning-packages)) — SCORM 1.2, SCORM 2004 and cmi5 packages read safely, without a learning platform
- [`phil/virtual-classroom`](https://github.com/parler-haut-interagir-librement/virtual-classroom) · ✅ released ([Packagist](https://packagist.org/packages/phil/virtual-classroom)) — Live online classes behind one port: BigBlueButton and Jitsi rooms, join links, attendance
- [`phil/virtual-classroom-bundle`](https://github.com/parler-haut-interagir-librement/virtual-classroom-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/virtual-classroom-bundle)) — Live classes in Symfony: join links by role, attendance from signed webhooks, course completion

</details>

<details>
<summary><b>Notifications, mail &amp; messaging</b> — ✅ 16</summary>

- [`phil/instant-messenger`](https://github.com/parler-haut-interagir-librement/instant-messenger) · ✅ released ([Packagist](https://packagist.org/packages/phil/instant-messenger)) — Messaging handles per service: WhatsApp, Telegram, Signal, Matrix and more
- [`phil/instant-messenger-bundle`](https://github.com/parler-haut-interagir-librement/instant-messenger-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/instant-messenger-bundle)) — A messaging handle field, a constraint and Twig filters
- [`phil/notifications-bundle`](https://github.com/parler-haut-interagir-librement/notifications-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/notifications-bundle)) — Toasts, a notification centre, email digests, Web Push, Discord or Slack
- [`phil/newsletter-bundle`](https://github.com/parler-haut-interagir-librement/newsletter-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/newsletter-bundle)) — Newsletters: lists, double opt-in, templates, sending through Symfony Mailer
- [`phil/newsletter-archive-bundle`](https://github.com/parler-haut-interagir-librement/newsletter-archive-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/newsletter-archive-bundle)) — The public archive of sent newsletters
- [`phil/bounce-parser`](https://github.com/parler-haut-interagir-librement/bounce-parser) · ✅ released ([Packagist](https://packagist.org/packages/phil/bounce-parser)) — Parse DSN and ARF bounces and auto-replies
- [`phil/email-address`](https://github.com/parler-haut-interagir-librement/email-address) · ✅ released ([Packagist](https://packagist.org/packages/phil/email-address)) — Email addresses a mail server can deliver to, with suggestions for slips such as gmial.com
- [`phil/email-templates-bundle`](https://github.com/parler-haut-interagir-librement/email-templates-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/email-templates-bundle)) — Email templates shared between several sites, with conditional blocks
- [`phil/email-preview`](https://github.com/parler-haut-interagir-librement/email-preview) · ✅ released ([Packagist](https://packagist.org/packages/phil/email-preview)) — Preview email templates
- [`phil/mail-auth-check`](https://github.com/parler-haut-interagir-librement/mail-auth-check) · ✅ released ([Packagist](https://packagist.org/packages/phil/mail-auth-check)) — Test a sending domain's SPF, DKIM and DMARC
- [`phil/inbound-mail-bundle`](https://github.com/parler-haut-interagir-librement/inbound-mail-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/inbound-mail-bundle)) — Inbound mail, parsed and routed
- [`phil/sms-bundle`](https://github.com/parler-haut-interagir-librement/sms-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/sms-bundle)) — Send and receive SMS on Symfony Notifier
- [`phil/audience-segments`](https://github.com/parler-haut-interagir-librement/audience-segments) · ✅ released ([Packagist](https://packagist.org/packages/phil/audience-segments)) — Audience segments defined by rules, for newsletters and notifications
- [`phil/live-chat`](https://github.com/parler-haut-interagir-librement/live-chat) · ✅ released ([Packagist](https://packagist.org/packages/phil/live-chat)) — Live chat with a visitor
- [`phil/mime-reader`](https://github.com/parler-haut-interagir-librement/mime-reader) · ✅ released ([Packagist](https://packagist.org/packages/phil/mime-reader)) — MIME email reading, shared by bounce parsing and inbound mail
- [`phil/email-address-bundle`](https://github.com/parler-haut-interagir-librement/email-address-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/email-address-bundle)) — Email addresses in Symfony: a constraint, bounce rules and IMAP reading

</details>

<details>
<summary><b>Events, calendar &amp; booking</b> — ✅ 25 · 🧪 12</summary>

- [`phil/calendar-bundle`](https://github.com/parler-haut-interagir-librement/calendar-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/calendar-bundle)) — Events, repeating or not, as a month, week, day, list or posters
- [`phil/convention-bundle`](https://github.com/parler-haut-interagir-librement/convention-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/convention-bundle)) — A convention programme: tables, seats, sign-ups, venues and rooms
- [`phil/reservation`](https://github.com/parler-haut-interagir-librement/reservation) · ✅ released ([Packagist](https://packagist.org/packages/phil/reservation)) — The booking core: resources, slots, rules, conflicts and reminders
- [`phil/reservation-bundle`](https://github.com/parler-haut-interagir-librement/reservation-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/reservation-bundle)) — Bookings in Symfony: resources, slots, conflicts and reminders
- [`phil/scheduling-poll-bundle`](https://github.com/parler-haut-interagir-librement/scheduling-poll-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/scheduling-poll-bundle)) — Availability polls, answered by link without an account
- [`phil/checkin-bundle`](https://github.com/parler-haut-interagir-librement/checkin-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/checkin-bundle)) — Event check-in in Symfony, which keeps working offline
- [`phil/checkin`](https://github.com/parler-haut-interagir-librement/checkin) · ✅ released ([Packagist](https://packagist.org/packages/phil/checkin)) — A code read at a door, decided at once, recorded once, online or offline
- [`phil/qr-attendance`](https://github.com/parler-haut-interagir-librement/qr-attendance) · ✅ released ([Packagist](https://packagist.org/packages/phil/qr-attendance)) — Attendance read from QR codes
- [`phil/waitlist-bundle`](https://github.com/parler-haut-interagir-librement/waitlist-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/waitlist-bundle)) — Waiting lists and released places
- [`phil/workshops-bundle`](https://github.com/parler-haut-interagir-librement/workshops-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/workshops-bundle)) — Workshops: sessions, places, sign-ups
- [`phil/lodging-bundle`](https://github.com/parler-haut-interagir-librement/lodging-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/lodging-bundle)) — Event lodging: rooms, beds, assignments
- [`phil/meal-planning`](https://github.com/parler-haut-interagir-librement/meal-planning) · ✅ released ([Packagist](https://packagist.org/packages/phil/meal-planning)) — Event meals: menus, allergies, quantities
- [`phil/event-weather`](https://github.com/parler-haut-interagir-librement/event-weather) · ✅ released ([Packagist](https://packagist.org/packages/phil/event-weather)) — Forecast weather for an outdoor event
- [`phil/participant-safety-info`](https://github.com/parler-haut-interagir-librement/participant-safety-info) · ✅ released ([Packagist](https://packagist.org/packages/phil/participant-safety-info)) — Participants' safety information, encrypted, read by organisers only
- [`phil/press-accreditation`](https://github.com/parler-haut-interagir-librement/press-accreditation) · ✅ released ([Packagist](https://packagist.org/packages/phil/press-accreditation)) — Media accreditation for an event
- [`phil/digital-signage`](https://github.com/parler-haut-interagir-librement/digital-signage) · ✅ released ([Packagist](https://packagist.org/packages/phil/digital-signage)) — Digital signage: schedules and announcements on screens
- [`phil/virtual-queue`](https://github.com/parler-haut-interagir-librement/virtual-queue) · ✅ released ([Packagist](https://packagist.org/packages/phil/virtual-queue)) — A virtual queue for a booth or an activity
- [`phil/qr-menu`](https://github.com/parler-haut-interagir-librement/qr-menu) · ✅ released ([Packagist](https://packagist.org/packages/phil/qr-menu)) — A menu read from a QR code
- [`phil/calendar-sync`](https://github.com/parler-haut-interagir-librement/calendar-sync) · ✅ released ([Packagist](https://packagist.org/packages/phil/calendar-sync)) — External calendars synced: busy times read from ICS, CalDAV, Google and Microsoft, events written back
- [`phil/shifts`](https://github.com/parler-haut-interagir-librement/shifts) · ✅ released ([Packagist](https://packagist.org/packages/phil/shifts)) — Volunteer shifts, three assignment modes, a swap board and a reserve
- [`phil/shifts-bundle`](https://github.com/parler-haut-interagir-librement/shifts-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/shifts-bundle)) — Volunteer shifts in Symfony: sign-up, swap board, coordination screens
- [`phil/assignment`](https://github.com/parler-haut-interagir-librement/assignment) · ✅ released ([Packagist](https://packagist.org/packages/phil/assignment)) — Assignment by ranked preferences: ranked-choice rounds, then global optimization
- [`phil/stockroom`](https://github.com/parler-haut-interagir-librement/stockroom) · ✅ released ([Packagist](https://packagist.org/packages/phil/stockroom)) — A props stockroom: nested containers, every movement logged, packing lists checked on return
- [`phil/stockroom-bundle`](https://github.com/parler-haut-interagir-librement/stockroom-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/stockroom-bundle)) — The stockroom of phil/stockroom kept in the database, movements locked
- [`phil/calendar-import`](https://github.com/parler-haut-interagir-librement/calendar-import) · ✅ released ([Packagist](https://packagist.org/packages/phil/calendar-import)) — A calendar kept in step with external iCalendar feeds, the last good state kept when a feed fails
- `phil/booking-bundle` · 🧪 in incubation — Appointment booking on the reservation core
- `phil/shared-timer-bundle` · 🧪 in incubation — Shared timers over Mercure, chained, with a remote control
- `phil/carpool-bundle` · 🧪 in incubation — Carpooling to an event
- `phil/equipment-rental` · 🧪 in incubation — Equipment rental on the reservation core
- `phil/lost-and-found` · 🧪 in incubation — An event's lost and found
- `phil/schedule-app` · 🧪 in incubation — An event programme as an installable offline app with a personal schedule
- `phil/calendar-activitypub` · 🧪 in incubation — Calendar events federated through ActivityPub
- `phil/availability` · 🧪 in incubation — Absences with handover, date exceptions and holidays imported from ICS
- `phil/reservation-teams` · 🧪 in incubation — Collective reservations: weighted round robin, groups and reassignment
- `phil/call-for-papers-bundle` · 🧪 in incubation — A call for proposals: deadlines by session type, co-presenters, review cycle
- `phil/speakers-bundle` · 🧪 in incubation — Speakers with no account required, their profile reused from event to event
- `phil/signup-rounds` · 🧪 in incubation — Sign-up groups with capacities, and ranked choices processed in rounds

</details>

<details>
<summary><b>Commerce</b> — ✅ 43 · 🧪 11</summary>

- [`phil/expense-split`](https://github.com/parler-haut-interagir-librement/expense-split) · ✅ released ([Packagist](https://packagist.org/packages/phil/expense-split)) — Split a group's expenses
- [`phil/money`](https://github.com/parler-haut-interagir-librement/money) · ✅ released ([Packagist](https://packagist.org/packages/phil/money)) — Amounts of money as exact integers in a known currency, with no float anywhere
- [`phil/money-bundle`](https://github.com/parler-haut-interagir-librement/money-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/money-bundle)) — Money in Symfony forms, validation, Twig and Doctrine, without floats
- [`phil/tax`](https://github.com/parler-haut-interagir-librement/tax) · ✅ released ([Packagist](https://packagist.org/packages/phil/tax)) — Several taxes on one sale, itemised to the cent
- [`phil/commerce-bundle`](https://github.com/parler-haut-interagir-librement/commerce-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-bundle)) — Orders, prices, taxes, payments and receipts for a Symfony store, with modules on top
- [`phil/commerce-catalog-bundle`](https://github.com/parler-haut-interagir-librement/commerce-catalog-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-catalog-bundle)) — Products, price books and promotions
- [`phil/commerce-logistics-bundle`](https://github.com/parler-haut-interagir-librement/commerce-logistics-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-logistics-bundle)) — Stock per location, reservations, parcels and delivery methods per zone
- [`phil/commerce-pos-bundle`](https://github.com/parler-haut-interagir-librement/commerce-pos-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-pos-bundle)) — A cash register for counter sales: tills, shifts, cash counts, layaways, offline sales
- [`phil/commerce-returns-bundle`](https://github.com/parler-haut-interagir-librement/commerce-returns-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-returns-bundle)) — Returns from authorisation to refund, store credit or exchange, line by line
- [`phil/commerce-stored-value-bundle`](https://github.com/parler-haut-interagir-librement/commerce-stored-value-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-stored-value-bundle)) — Digital gift cards and store credit, spent as payments of an order
- [`phil/commerce-subscription-bundle`](https://github.com/parler-haut-interagir-librement/commerce-subscription-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-subscription-bundle)) — Recurring offers in tiers: trials, renewal, dunning and unlocked features
- [`phil/commerce-syndication-bundle`](https://github.com/parler-haut-interagir-librement/commerce-syndication-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-syndication-bundle)) — Resell another shop's products, orders forwarded to the supplier who ships
- [`phil/commerce-wholesale-bundle`](https://github.com/parler-haut-interagir-librement/commerce-wholesale-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-wholesale-bundle)) — Customer groups with their own prices and minimums, sales on credit with net terms
- [`phil/commerce-product-template`](https://github.com/parler-haut-interagir-librement/commerce-product-template) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-product-template)) — Product templates that generate combinations, SKUs, mock-ups and production sheets
- [`phil/commerce-product-template-bundle`](https://github.com/parler-haut-interagir-librement/commerce-product-template-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-product-template-bundle)) — Product templates in the catalogue and the administration
- [`phil/coupons-bundle`](https://github.com/parler-haut-interagir-librement/coupons-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/coupons-bundle)) — Promo codes usable without the catalogue: donations, tickets, memberships
- [`phil/digital-downloads`](https://github.com/parler-haut-interagir-librement/digital-downloads) · ✅ released ([Packagist](https://packagist.org/packages/phil/digital-downloads)) — Sell and deliver digital files
- [`phil/product-bundles`](https://github.com/parler-haut-interagir-librement/product-bundles) · ✅ released ([Packagist](https://packagist.org/packages/phil/product-bundles)) — Products sold together
- [`phil/preorders-bundle`](https://github.com/parler-haut-interagir-librement/preorders-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/preorders-bundle)) — Pre-orders, charged at release
- [`phil/receipt-email`](https://github.com/parler-haut-interagir-librement/receipt-email) · ✅ released ([Packagist](https://packagist.org/packages/phil/receipt-email)) — Payment receipts and donation tax receipts by email
- [`phil/invoicing-bundle`](https://github.com/parler-haut-interagir-librement/invoicing-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/invoicing-bundle)) — Invoices and their payments
- [`phil/abandoned-cart-bundle`](https://github.com/parler-haut-interagir-librement/abandoned-cart-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/abandoned-cart-bundle)) — One abandoned-cart reminder, sent only with the customer's express consent
- [`phil/inventory-alerts`](https://github.com/parler-haut-interagir-librement/inventory-alerts) · ✅ released ([Packagist](https://packagist.org/packages/phil/inventory-alerts)) — Low-stock and back-in-stock alerts
- [`phil/local-pickup`](https://github.com/parler-haut-interagir-librement/local-pickup) · ✅ released ([Packagist](https://packagist.org/packages/phil/local-pickup)) — Pick up an order in store or at a convention booth
- [`phil/trade-in-bundle`](https://github.com/parler-haut-interagir-librement/trade-in-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/trade-in-bundle)) — Trade in used items for credit
- [`phil/product-feeds`](https://github.com/parler-haut-interagir-librement/product-feeds) · ✅ released ([Packagist](https://packagist.org/packages/phil/product-feeds)) — Catalogue feeds for comparison sites and marketplaces
- [`phil/currency-display`](https://github.com/parler-haut-interagir-librement/currency-display) · ✅ released ([Packagist](https://packagist.org/packages/phil/currency-display)) — Prices shown in the visitor's currency
- [`phil/licensing-bundle`](https://github.com/parler-haut-interagir-librement/licensing-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/licensing-bundle)) — Licences for a work or a digital product
- [`phil/contracts-bundle`](https://github.com/parler-haut-interagir-librement/contracts-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/contracts-bundle)) — Contracts generated, sent and tracked
- [`phil/commerce-promotions-bundle`](https://github.com/parler-haut-interagir-librement/commerce-promotions-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-promotions-bundle)) — Automatic promotions: buy X get Y, free shipping, usage limits
- [`phil/commerce-quick-order-bundle`](https://github.com/parler-haut-interagir-librement/commerce-quick-order-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-quick-order-bundle)) — Quick ordering by SKU or barcode, pasted lines, reorders and shared lists
- [`phil/barcode`](https://github.com/parler-haut-interagir-librement/barcode) · ✅ released ([Packagist](https://packagist.org/packages/phil/barcode)) — EAN, UPC, ISBN, Code 128 and GS1 barcodes
- [`phil/barcode-bundle`](https://github.com/parler-haut-interagir-librement/barcode-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/barcode-bundle)) — Barcodes in Symfony: Twig rendering, validation, scanner input
- [`phil/benefit-deliverables`](https://github.com/parler-haut-interagir-librement/benefit-deliverables) · ✅ released ([Packagist](https://packagist.org/packages/phil/benefit-deliverables)) — Benefits owed to each member as a per-period checklist
- [`phil/external-entitlements`](https://github.com/parler-haut-interagir-librement/external-entitlements) · ✅ released ([Packagist](https://packagist.org/packages/phil/external-entitlements)) — Dated entitlements granted by external support platforms
- [`phil/pricing`](https://github.com/parler-haut-interagir-librement/pricing) · ✅ released ([Packagist](https://packagist.org/packages/phil/pricing)) — Prices from cost without float errors: margin, markup, cascading discounts and price endings
- [`phil/commerce-consignment-bundle`](https://github.com/parler-haut-interagir-librement/commerce-consignment-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-consignment-bundle)) — Owned and consigned stock side by side on one SKU, with the margin or commission of every sale
- [`phil/commerce-reports-bundle`](https://github.com/parler-haut-interagir-librement/commerce-reports-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-reports-bundle)) — Sales by product, category, channel, location and cashier, sell-through and dead stock
- [`phil/commerce-storefront-bundle`](https://github.com/parler-haut-interagir-librement/commerce-storefront-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-storefront-bundle)) — A shop's pages ready to use: product list and page, cart, checkout and customer orders
- [`phil/commerce-stripe-bundle`](https://github.com/parler-haut-interagir-librement/commerce-stripe-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-stripe-bundle)) — Card payments online and on Stripe Terminal readers, with signed webhooks
- [`phil/accounting-export-bundle`](https://github.com/parler-haut-interagir-librement/accounting-export-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/accounting-export-bundle)) — The store's sales and payments as accounting entries: one balanced entry per processor payout, written as CSV, Beancount or Ledger
- [`phil/digital-downloads-bundle`](https://github.com/parler-haut-interagir-librement/digital-downloads-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/digital-downloads-bundle)) — phil/digital-downloads in Symfony: purchases granted when paid, revoked when refunded
- [`phil/commerce-paypal-bundle`](https://github.com/parler-haut-interagir-librement/commerce-paypal-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/commerce-paypal-bundle)) — Take PayPal payments online, captured at once or later, refunded, with webhooks PayPal verifies: the PayPal adapter of phil/commerce-bundle.
- `phil/donations-bundle` · 🧪 in incubation — One-off or monthly donations
- `phil/accounting-export` · 🧪 in incubation — Export sales and payments to accounting
- `phil/affiliates-bundle` · 🧪 in incubation — Affiliate links, commissions and payouts
- `phil/auctions` · 🧪 in incubation — Auctions: bids, reserve price, closing, payment
- `phil/shoppable-images` · 🧪 in incubation — Images whose objects link to their product
- `phil/crm-lite` · 🧪 in incubation — A customer book and the history of exchanges
- `phil/commerce-payment-plans-bundle` · 🧪 in incubation — Payment plans with a grace period; nothing ships before the last payment
- `phil/commerce-embed` · 🧪 in incubation — A buy button and widget to embed in another page
- `phil/commerce-carrier-canada-post-bundle` · 🧪 in incubation — Canada Post rates, labels, refunds, voids and tracking for the shop's logistics
- `phil/commerce-carrier-chit-chats-bundle` · 🧪 in incubation — Chit Chats rates, labels and refunds for the shop's logistics
- `phil/commerce-carrier-shiptime-bundle` · 🧪 in incubation — Rates, labels, pickups, customs and tracking through ShipTime, with any of its carriers, for the shop's logistics

</details>

<details>
<summary><b>Places, contacts &amp; directories</b> — ✅ 15 · 🧪 1</summary>

- [`phil/address`](https://github.com/parler-haut-interagir-librement/address) · ✅ released ([Packagist](https://packagist.org/packages/phil/address)) — Postal addresses checked and written the way each country writes them
- [`phil/address-bundle`](https://github.com/parler-haut-interagir-librement/address-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/address-bundle)) — An address form whose fields follow the chosen country
- [`phil/phone`](https://github.com/parler-haut-interagir-librement/phone) · ✅ released ([Packagist](https://packagist.org/packages/phil/phone)) — Phone numbers read as typed, checked against their country's plan, and formatted
- [`phil/phone-bundle`](https://github.com/parler-haut-interagir-librement/phone-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/phone-bundle)) — A phone field, a constraint, a column type and Twig filters
- [`phil/contact`](https://github.com/parler-haut-interagir-librement/contact) · ✅ released ([Packagist](https://packagist.org/packages/phil/contact)) — Contact cards for people and organisations, as vCard or JSON-LD
- [`phil/contact-bundle`](https://github.com/parler-haut-interagir-librement/contact-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/contact-bundle)) — A contact card form, a JSON column and vCard downloads
- [`phil/contact-form-bundle`](https://github.com/parler-haut-interagir-librement/contact-form-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/contact-form-bundle)) — A "write to us" page, protected from spam without a CAPTCHA
- [`phil/geo`](https://github.com/parler-haut-interagir-librement/geo) · ✅ released ([Packagist](https://packagist.org/packages/phil/geo)) — Coordinates, distances and bounding boxes as values, geocoding through the provider you pick
- [`phil/geo-bundle`](https://github.com/parler-haut-interagir-librement/geo-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/geo-bundle)) — Stored coordinates, distances in Twig, geocoders and nearest-first lists
- [`phil/opening-hours`](https://github.com/parler-haut-interagir-librement/opening-hours) · ✅ released ([Packagist](https://packagist.org/packages/phil/opening-hours)) — A place's opening hours, and whether it is open right now
- [`phil/opening-hours-bundle`](https://github.com/parler-haut-interagir-librement/opening-hours-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/opening-hours-bundle)) — An opening-hours form, a JSON column and localised hours in Twig
- [`phil/directory-bundle`](https://github.com/parler-haut-interagir-librement/directory-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/directory-bundle)) — A directory of listings that members write and administrators publish
- [`phil/map-bundle`](https://github.com/parler-haut-interagir-librement/map-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/map-bundle)) — Leaflet maps in Stimulus, on tracking-free tiles
- [`phil/contact-sync`](https://github.com/parler-haut-interagir-librement/contact-sync) · ✅ released ([Packagist](https://packagist.org/packages/phil/contact-sync)) — Contact synchronisation over CardDAV
- [`phil/library-bundle`](https://github.com/parler-haut-interagir-librement/library-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/library-bundle)) — A game or book library: catalogue, loans, returns
- `phil/portfolio-bundle` · 🧪 in incubation — A portfolio, one listing per project

</details>

<details>
<summary><b>Operations &amp; administration</b> — ✅ 21 · 🧪 2</summary>

- [`phil/migration`](https://github.com/parler-haut-interagir-librement/migration) · ✅ released ([Packagist](https://packagist.org/packages/phil/migration)) — Release notes and news that Doctrine migrations send to chat
- [`phil/migration-bundle`](https://github.com/parler-haut-interagir-librement/migration-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/migration-bundle)) — Each migration run announced once on your chat channels
- [`phil/sites-console-bundle`](https://github.com/parler-haut-interagir-librement/sites-console-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/sites-console-bundle)) — Run several sites: versions, health, shared configuration, admin accounts
- [`phil/backup-bundle`](https://github.com/parler-haut-interagir-librement/backup-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/backup-bundle)) — Backups and guarded restores: database, media, encryption, rotation
- [`phil/backup`](https://github.com/parler-haut-interagir-librement/backup) · ✅ released ([Packagist](https://packagist.org/packages/phil/backup)) — Back up a database and its media, encrypted and rotated, and prove they restore
- [`phil/monitoring-bundle`](https://github.com/parler-haut-interagir-librement/monitoring-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/monitoring-bundle)) — Health checks, maintenance mode, uptime, cron and queue health
- [`phil/error-tracking`](https://github.com/parler-haut-interagir-librement/error-tracking) · ✅ released ([Packagist](https://packagist.org/packages/phil/error-tracking)) — Self-hosted error tracking, personal data scrubbed before anything is written
- [`phil/error-tracking-bundle`](https://github.com/parler-haut-interagir-librement/error-tracking-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/error-tracking-bundle)) — Error tracking in Symfony: groups, regressions by release, alerts through a queue
- [`phil/status-page-bundle`](https://github.com/parler-haut-interagir-librement/status-page-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/status-page-bundle)) — A status page in HTML, JSON and Atom with no script, its snapshot pushed outside the monitored infrastructure
- [`phil/broken-flow-alerts`](https://github.com/parler-haut-interagir-librement/broken-flow-alerts) · ✅ released ([Packagist](https://packagist.org/packages/phil/broken-flow-alerts)) — Alerts when a user journey stops completing
- [`phil/reporting-bundle`](https://github.com/parler-haut-interagir-librement/reporting-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/reporting-bundle)) — Dashboards in Twig components, accessible charts, scheduled reports
- [`phil/bulk-actions`](https://github.com/parler-haut-interagir-librement/bulk-actions) · ✅ released ([Packagist](https://packagist.org/packages/phil/bulk-actions)) — Bulk actions in an administration
- [`phil/admin-notes`](https://github.com/parler-haut-interagir-librement/admin-notes) · ✅ released ([Packagist](https://packagist.org/packages/phil/admin-notes)) — Internal admin notes on a record
- [`phil/settings-bundle`](https://github.com/parler-haut-interagir-librement/settings-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/settings-bundle)) — Settings that users change themselves
- [`phil/duplicate-detector`](https://github.com/parler-haut-interagir-librement/duplicate-detector) · ✅ released ([Packagist](https://packagist.org/packages/phil/duplicate-detector)) — Detect and merge duplicate records
- [`phil/secrets-rotation`](https://github.com/parler-haut-interagir-librement/secrets-rotation) · ✅ released ([Packagist](https://packagist.org/packages/phil/secrets-rotation)) — Rotate an application's secrets
- [`phil/helpdesk-bundle`](https://github.com/parler-haut-interagir-librement/helpdesk-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/helpdesk-bundle)) — A help desk: requests, queues, canned replies
- [`phil/automations`](https://github.com/parler-haut-interagir-librement/automations) · ✅ released ([Packagist](https://packagist.org/packages/phil/automations)) — A no-code automation builder: JSON definitions, delays, filters, branches, retries and compensation through Messenger
- [`phil/data-table-export`](https://github.com/parler-haut-interagir-librement/data-table-export) · ✅ released ([Packagist](https://packagist.org/packages/phil/data-table-export)) — Rows written to CSV and XLSX files as they are read, in bounded memory
- [`phil/expenses-bundle`](https://github.com/parler-haut-interagir-librement/expenses-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/expenses-bundle)) — Expense claims: displayed policy, nobody approves their own, private receipts
- [`phil/bench`](https://github.com/parler-haut-interagir-librement/bench) · ✅ released ([Packagist](https://packagist.org/packages/phil/bench)) — Benchmarks for PHP code, written with native attributes and compared with a reference
- `phil/dependency-report` · 🧪 in incubation — A package's or site's dependencies and their licences
- `phil/admin-notes-bundle` · 🧪 in incubation — phil/admin-notes in Symfony: notes kept in Doctrine, pages to write and pin them, a Notes action and badge in EasyAdmin, each change in the audit trail

</details>

<details>
<summary><b>Integrations &amp; AI</b> — ✅ 3 · 🧪 4</summary>

- [`phil/ai-bundle`](https://github.com/parler-haut-interagir-librement/ai-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ai-bundle)) — Language-model tasks that propose and never impose, counted to the token, forgetful of every word
- [`phil/mcp-bundle`](https://github.com/parler-haut-interagir-librement/mcp-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/mcp-bundle)) — An MCP server on Symfony AI, within the user's rights, audited
- [`phil/chat-community`](https://github.com/parler-haut-interagir-librement/chat-community) · ✅ released ([Packagist](https://packagist.org/packages/phil/chat-community)) — Link a community to a chat service: linked roles, mirrored events, announcements
- `phil/slack-interactions-bundle` · 🧪 in incubation — Signed Slack commands and interactions
- `phil/notion` · 🧪 in incubation — Read and write Notion databases, text converted to UJO (Universal JSON Output)
- `phil/logseq` · 🧪 in incubation — Read and write a Logseq graph
- `phil/chat-interactions-bundle` · 🧪 in incubation — Signed chat-service interactions: Ed25519 checks, commands, deferred replies

</details>

<details>
<summary><b>UX &amp; interface</b> — ✅ 11 · 🧪 5</summary>

- [`phil/ux-bundle`](https://github.com/parler-haut-interagir-librement/ux-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ux-bundle)) — PHIL UX in a Symfony application: the PHIL UX form theme on every form, and the phil-ux stylesheet in AssetMapper
- [`phil/ux-css`](https://github.com/parler-haut-interagir-librement/ux-css) · ✅ released ([Packagist](https://packagist.org/packages/phil/ux-css)) — phil-ux, the CSS framework: OKLCH tokens, light and dark themes, classless elements, layout utilities
- [`phil/ux-easyadmin-bundle`](https://github.com/parler-haut-interagir-librement/ux-easyadmin-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ux-easyadmin-bundle)) — The EasyAdmin back office in the colours, corners and fonts of the phil-ux tokens
- [`phil/ux-kit-bundle`](https://github.com/parler-haut-interagir-librement/ux-kit-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/ux-kit-bundle)) — The PHIL UX kit for the Symfony UX Toolkit: the recipes of the Shadcn kit and its own, styled with phil-ux
- [`phil/forms-bundle`](https://github.com/parler-haut-interagir-librement/forms-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/forms-bundle)) — Forms defined in the database, entries kept only as long as needed
- [`phil/menu-bundle`](https://github.com/parler-haut-interagir-librement/menu-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/menu-bundle)) — Navigation menus and breadcrumbs, with the current page marked
- [`phil/data-table-bundle`](https://github.com/parler-haut-interagir-librement/data-table-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/data-table-bundle)) — Live Component tables: sorting, filters, inline editing, stacked on mobile
- [`phil/forms-autosave-bundle`](https://github.com/parler-haut-interagir-librement/forms-autosave-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/forms-autosave-bundle)) — Form input saved as you go
- [`phil/pwa-bundle`](https://github.com/parler-haut-interagir-librement/pwa-bundle) · ✅ released ([Packagist](https://packagist.org/packages/phil/pwa-bundle)) — Installable, offline-readable sites without Workbox: manifest, service worker, offline page
- [`phil/landing-pages`](https://github.com/parler-haut-interagir-librement/landing-pages) · ✅ released ([Packagist](https://packagist.org/packages/phil/landing-pages)) — Landing pages composed in the administration
- [`phil/announcement-bar`](https://github.com/parler-haut-interagir-librement/announcement-bar) · ✅ released ([Packagist](https://packagist.org/packages/phil/announcement-bar)) — A site announcement bar
- `phil/forms-signature` · 🧪 in incubation — A handwritten or electronic signature field
- `phil/theme-builder` · 🧪 in incubation — Build a theme from PHIL UX tokens
- `phil/page-builder` · 🧪 in incubation — Pages composed of blocks, without code
- `phil/menu-builder-ui` · 🧪 in incubation — Edit menus with the mouse
- `phil/ux-translate` · 🧪 in incubation — The browser's Translator API in Stimulus and Twig, on demand, never sent to a service

</details>

<details>
<summary><b>Tooling</b> — ✅ 1</summary>

- [`phil/dev-tools`](https://github.com/parler-haut-interagir-librement/dev-tools) · ✅ released ([Packagist](https://packagist.org/packages/phil/dev-tools)) — The shared quality gates of every PHIL package: configurations, Composer scripts, Docker servers, version matrix, scaffolding (see [Tooling](#tooling))

</details>


## Get involved

- 💬 Questions and ideas: [Discussions](https://github.com/orgs/parler-haut-interagir-librement/discussions)
- 🐛 Bugs and feature requests: an issue in the repository concerned
- 🤝 [Contributing](https://github.com/parler-haut-interagir-librement/.github/blob/main/CONTRIBUTING.md) ·
  [Code of conduct](https://github.com/parler-haut-interagir-librement/.github/blob/main/CODE_OF_CONDUCT.md) ·
  [Security](https://github.com/parler-haut-interagir-librement/.github/blob/main/SECURITY.md) ·
  [Support](https://github.com/parler-haut-interagir-librement/.github/blob/main/SUPPORT.md)
- ✉️ [info@ph-il.ca](mailto:info@ph-il.ca) · 🌐 [ph-il.ca](https://ph-il.ca)

---

## Version française

**PHIL** — *Parler Haut, Interagir Librement* (*Proclaim Honestly, Interact Liberally*)

### Ce qu'est PHIL

**phil-ip** (*Internet Platform*), aussi appelée **phil-pc** (*Collaborative Platform*), est une plateforme pour bâtir
des sites collaboratifs, sur Internet et en présentiel. Nous l'avons d'abord créée pour les sites du Gnome
Archiviste — boutique et créateur de jeux du Québec — et nous publions ses modules en code ouvert, pour que vous en
profitiez aussi et y ajoutiez votre grain de sel.

PHIL, c'est trois choses :

- **Les librairies et les bundles Symfony `phil/*`** — contenu et texte, commerce, événements, communauté, vie
  privée, médias et impression, et la plomberie entre les deux. La liste complète, avec l'état de chaque paquet, est
  [plus bas](#les-paquets).
- **PHIL UX** (`phil-ux`), le système de design : un kit pour le Toolkit de Symfony UX et un cadre CSS. Son site sera
  [ux.ph-il.ca](https://ux.ph-il.ca).
- **L'outillage** qui vérifie chaque paquet : `phil/dev-tools` et les gabarits de projet.

[ph-il.ca](https://ph-il.ca) présente la plateforme et deviendra le catalogue des modules : une page par paquet,
générée de son README et de sa documentation, en anglais et en français.

Les paquets de jeu et de ludification — dés, générateurs, points, badges, quêtes et le reste — vivent à côté, chez
[Tilttek](https://github.com/TiltTek).

### Pourquoi

Boutiques, conventions, clubs, éditeurs et communautés en ligne ont sans cesse besoin des mêmes briques : un
catalogue et une caisse, un calendrier, un forum, une infolettre, une politique de confidentialité vraiment
appliquée. Nous préférons écrire chaque brique une fois, avec soin et à découvert, plutôt que recoller les mêmes
morceaux sur chaque site. Et nous préférons vous dire franchement où en est chacune : **aujourd'hui, 402 paquets
sont publiés ; les autres sont en incubation et suivent par petits groupes quotidiens.**

### Principes

- **Du code original.** Le code tiers n'entre dans un paquet PHIL que comme dépendance Composer déclarée. D'autres
  projets sont étudiés pour leurs idées.
- **MIT, en entier.** Chaque paquet porte son propre fichier de licence.
- **Un plancher moderne :** PHP 8.5+ et Symfony 8.2+.
- **Les versions suivantes, tôt.** Le PHP et le Symfony suivants entrent dans notre matrice de tests dès leur
  première version candidate (aujourd'hui : PHP 8.6). Nos contraintes vous laissent les installer avant que nous les
  exigions ; une dépréciation du PHP suivant fait échouer les tests. Le plancher monte quand la version suivante
  atteint sa première version corrective pour une mineure de Symfony (x.y.1), et sa troisième pour une majeure de
  Symfony ou une version de PHP (x.0.3, x.y.3) — toujours dans une nouvelle version de nos paquets, jamais dans une
  version existante.
- **Des barrières de qualité strictes.** PHPStan au niveau maximal avec les règles strictes, sur chaque PHP de la
  matrice ; PHP-CS-Fixer aux règles de Symfony et `declare(strict_types=1)` partout ; Rector ; Deptrac et Arkitect
  pour l'architecture ; PHPUnit qui échoue à la moindre dépréciation, notice ou avertissement ; et chaque paquet
  installé et testé seul.
- **Un score de mutation parfait.** Infection doit tuer chaque mutant. Un mutant qui survit est un test manquant, ou
  du code que rien n'atteint ; la barre ne baisse jamais, et un paquet ne sort pas d'incubation en dessous.
- **Accessible d'office.** Clavier et lecteur d'écran, focus visible, mouvement réduit, contraste suffisant, et jamais
  une information portée par la seule couleur.
- **Toutes les langues, pas seulement les nôtres.** Les données viennent du CLDR et d'autres références ouvertes ;
  adresses, numéros de téléphone, règles du pluriel et typographie suivent chaque pays et chaque langue. Rien n'est
  limité aux langues de nos propres sites.
- **La vie privée dès la conception.** Pensé pour la Loi 25 du Québec et le RGPD : aucun pistage, aucun traceur tiers,
  une analytique en agrégats seulement, des adresses IP anonymisées, des champs personnels déclarés pour être exportés
  et effacés, et des messages en file qui portent des identifiants, jamais de données personnelles.
- **Extensible à dessein.** Des points d'extension documentés (services tagués et interfaces publiques), pour que les
  add-ons se branchent sans correctif ; ils sont déclarés stables à partir de 1.0.
- **Documenté en anglais.** Chaque paquet a son README et un dossier `doc/` complet.

### L'organisation des paquets

- **Une librairie PHP pure et son bundle Symfony.** `phil/money` marche dans tout projet PHP ; `phil/money-bundle` le
  branche dans les formulaires, la validation, Twig et Doctrine. Certains paquets n'existent qu'en bundle. Les
  librairies s'appuient sur les composants Symfony existants plutôt que de les réinventer.
- **L'incubation.** Les nouveaux paquets s'écrivent dans un monodépôt privé, `phil-prerelease`, l'incubateur
  permanent, où un changement qui touche plusieurs paquets se fait et se teste d'un coup.
- **La sortie.** Un paquet fini passe au monodépôt public
  [`parler-haut-interagir-librement/phil`](https://github.com/parler-haut-interagir-librement/phil), où il est
  développé ensuite, et d'où chaque paquet est scindé dans son propre dépôt en lecture seule et publié sur
  [Packagist](https://packagist.org).
- **Les versions.** Versionnage sémantique ; chaque paquet tient un fichier [Keep a Changelog](https://keepachangelog.com).

### PHIL UX

PHIL UX passe par le [Toolkit de Symfony UX](https://ux.symfony.com/toolkit) : pas d'installateur maison, seulement
`ux:install`.

| Dépôt | Ce qu'il contient | État |
|---|---|---|
| [ux-kit](https://github.com/parler-haut-interagir-librement/ux-kit) | Le kit PHIL UX : les mêmes recettes que le kit Shadcn du Toolkit — noms, props, blocs Twig, contrôleurs Stimulus — avec leur propre HTML et leur propre CSS, habillés par phil-ux. `php bin/console ux:install <recette> --kit=github.com/parler-haut-interagir-librement/ux-kit` | ✅ publié |
| [ux-css](https://github.com/parler-haut-interagir-librement/ux-css) | phil-ux, le cadre CSS : du vrai CSS, presque sans classe, aux jetons `--phil-*`, clair et sombre, avec les classes d'état `isX`/`hasX` ; pour AssetMapper (Composer) et npm | ✅ publié |

Déjà disponibles, dans l'incubateur :

- **Logo** — un logo avec sa source WebP et son texte de remplacement, lié à l'accueil s'il a un `href`, un par thème
  et par langue.
- **AnimatedHeadline** — un titre dont les mots se relaient, par un contrôleur Stimulus ; sous
  `prefers-reduced-motion`, rien ne bouge.
- **Illustration** — une figure qui montre une image choisie au serveur parmi des candidates, au hasard ou par graine.
- **ComingSoon**, un bloc — une page « bientôt » bâtie des trois recettes ci-dessus.
- **Les utilitaires de mise en page** de phil-ux — `isStack`, `isCluster`, `isCenter`, `isNarrow`, `isSplit`, `isCover`,
  `isBleed` et leurs semblables, aux écarts tirés des jetons.
- **Les thèmes** de phil-ux — clair et sombre, sur une palette OKLCH dont les paires sont vérifiées par une règle de
  contraste.

Les composants du kit Shadcn suivent, à commencer par ceux dont nos bundles ont besoin.

Comme les recettes reprennent les noms et les props du kit Shadcn, chaque bundle PHIL se rend avec PHIL UX **ou** avec
le kit Shadcn : gardez Tailwind si vous l'aimez.

### L'outillage

- **`phil/dev-tools`** — les configurations partagées de PHP-CS-Fixer, PHPStan, Rector, Deptrac, Arkitect, Infection,
  PHPUnit et PHPBench ; les scripts Composer qui les lancent ; les vérifications de la documentation ; de vrais
  serveurs MySQL, PostgreSQL et Gotenberg en Docker pour les tests d'intégration ; des enregistrements HTTP rejouables ;
  la matrice des versions de PHP et de Symfony ; et la base d'un nouveau paquet. Publié sous licence MIT :
  [dev-tools](https://github.com/parler-haut-interagir-librement/dev-tools), et rangé parmi [les paquets](#les-paquets) sous *Outillage*.
- **Les gabarits de projet** — [MicroSymfony](https://github.com/parler-haut-interagir-librement/MicroSymfony)
  (issu de `strangebuzz/MicroSymfony`) et [WebSymfony](https://github.com/parler-haut-interagir-librement/WebSymfony).

### Les paquets

✅ **publié** · 🧪 **en incubation**

**469 paquets :** 402 publiés, 67 en incubation. Les paquets publiés sont développés dans le monodépôt
public [`phil`](https://github.com/parler-haut-interagir-librement/phil), scindés chacun dans son propre dépôt en
lecture seule et publiés sur Packagist ; `phil/enums` poursuit
[`ph-il/enums`](https://packagist.org/packages/ph-il/enums). **La vitrine se poursuit par petits groupes
quotidiens** de deux à quatre paquets, les dépendances d'abord.

<details>
<summary><b>Données et infrastructure</b> — ✅ 54</summary>

- [`phil/enums`](https://github.com/parler-haut-interagir-librement/enums) · ✅ publié ([Packagist](https://packagist.org/packages/phil/enums)) — Traits et attributs pour lister, comparer, décrire et regrouper les enums PHP (anciennement `ph-il/enums`)
- [`phil/enums-bundle`](https://github.com/parler-haut-interagir-librement/enums-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/enums-bundle)) — Les enums dans les formulaires, traductions, Twig, la validation, Doctrine et les contrats d'API de Symfony
- [`phil/resource`](https://github.com/parler-haut-interagir-librement/resource) · ✅ publié ([Packagist](https://packagist.org/packages/phil/resource)) — Désigner n'importe quel enregistrement par sa sorte et son identifiant, comme `page:42`
- [`phil/ddd-bundle`](https://github.com/parler-haut-interagir-librement/ddd-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ddd-bundle)) — Types de domaine communs : identifiants, événements, erreurs, bus de commandes et de requêtes
- [`phil/doctrine-behaviours`](https://github.com/parler-haut-interagir-librement/doctrine-behaviours) · ✅ publié ([Packagist](https://packagist.org/packages/phil/doctrine-behaviours)) — Horodatage, auteur, suppression douce et arbres pour les entités Doctrine, chacun sur option
- [`phil/doctrine-behaviours-bundle`](https://github.com/parler-haut-interagir-librement/doctrine-behaviours-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/doctrine-behaviours-bundle)) — Les comportements d'entité activés par configuration dans Symfony
- [`phil/slug`](https://github.com/parler-haut-interagir-librement/slug) · ✅ publié ([Packagist](https://packagist.org/packages/phil/slug)) — Des slugs d'URL tirés des titres et des noms, en type qui n'accepte rien d'autre
- [`phil/slug-bundle`](https://github.com/parler-haut-interagir-librement/slug-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/slug-bundle)) — Des générateurs de slugs nommés en configuration, injectés et utilisables dans Twig
- [`phil/url`](https://github.com/parler-haut-interagir-librement/url) · ✅ publié ([Packagist](https://packagist.org/packages/phil/url)) — Des adresses Web en valeurs normalisées, leur sorte détectée : Mastodon, YouTube, un site
- [`phil/url-bundle`](https://github.com/parler-haut-interagir-librement/url-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/url-bundle)) — Des champs de lien qui détectent leur sorte, une contrainte, un type de colonne et des filtres Twig
- [`phil/references-bundle`](https://github.com/parler-haut-interagir-librement/references-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/references-bundle)) — Savoir où chaque ressource est employée, et refuser d'effacer celle qui sert encore
- [`phil/trash-bundle`](https://github.com/parler-haut-interagir-librement/trash-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/trash-bundle)) — Une corbeille pour les ressources effacées : les restaurer, ou les purger après un délai
- [`phil/recurrence`](https://github.com/parler-haut-interagir-librement/recurrence) · ✅ publié ([Packagist](https://packagist.org/packages/phil/recurrence)) — Des dates répétées par les règles RFC 5545 : lire, vérifier, écrire, énumérer les occurrences
- [`phil/recurrence-bundle`](https://github.com/parler-haut-interagir-librement/recurrence-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/recurrence-bundle)) — Un formulaire d'événements répétés, une colonne pour la règle, et la règle en toutes lettres
- [`phil/almanac`](https://github.com/parler-haut-interagir-librement/almanac) · ✅ publié ([Packagist](https://packagist.org/packages/phil/almanac)) — Pâques, phases de la Lune, saisons et dates en toutes lettres, pour toute année
- [`phil/almanac-bundle`](https://github.com/parler-haut-interagir-librement/almanac-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/almanac-bundle)) — Fériés et dates calculées en configuration, modifiables, montrés dans Twig
- [`phil/scheduled-transitions-bundle`](https://github.com/parler-haut-interagir-librement/scheduled-transitions-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/scheduled-transitions-bundle)) — Publier et retirer à heure fixe, sans personne en ligne
- [`phil/tenancy-bundle`](https://github.com/parler-haut-interagir-librement/tenancy-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/tenancy-bundle)) — Le locataire où agit un compte, changé à l'instant et appliqué à chaque requête
- [`phil/feature-flags-bundle`](https://github.com/parler-haut-interagir-librement/feature-flags-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/feature-flags-bundle)) — Couper une fonction sans déploiement, mener un test A/B, cesser d'appeler un service en panne
- [`phil/usage-meter`](https://github.com/parler-haut-interagir-librement/usage-meter) · ✅ publié ([Packagist](https://packagist.org/packages/phil/usage-meter)) — Mesurer ce que chacun a consommé et refuser une action au-delà de son quota
- [`phil/http-cache-tags-bundle`](https://github.com/parler-haut-interagir-librement/http-cache-tags-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/http-cache-tags-bundle)) — Mettre des pages entières en cache Varnish ou CDN, purger exactement ce qu'une modification change
- [`phil/api-contract`](https://github.com/parler-haut-interagir-librement/api-contract) · ✅ publié ([Packagist](https://packagist.org/packages/phil/api-contract)) — Détails de problème, signaux de dépréciation et documents OpenAPI vérifiés pour les API HTTP
- [`phil/api-contract-bundle`](https://github.com/parler-haut-interagir-librement/api-contract-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/api-contract-bundle)) — Détails de problème, requêtes idempotentes rejouées et avis de dépréciation dans Symfony
- [`phil/standard-webhooks`](https://github.com/parler-haut-interagir-librement/standard-webhooks) · ✅ publié ([Packagist](https://packagist.org/packages/phil/standard-webhooks)) — Signer et vérifier des webhooks selon la spécification Standard Webhooks
- [`phil/standard-webhooks-bundle`](https://github.com/parler-haut-interagir-librement/standard-webhooks-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/standard-webhooks-bundle)) — Les livraisons de webhooks vérifiées en arguments de contrôleur, et l'envoi de webhooks signés
- [`phil/usage-meter-bundle`](https://github.com/parler-haut-interagir-librement/usage-meter-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/usage-meter-bundle)) — Compteurs d'usage stockés par DBAL, limiteurs de débit et commandes de purge
- [`phil/idempotency`](https://github.com/parler-haut-interagir-librement/idempotency) · ✅ publié ([Packagist](https://packagist.org/packages/phil/idempotency)) — Clés d'idempotence pour les API, Messenger, les webhooks de paiement et les doubles envois
- [`phil/circuit-breaker`](https://github.com/parler-haut-interagir-librement/circuit-breaker) · ✅ publié ([Packagist](https://packagist.org/packages/phil/circuit-breaker)) — Un seul disjoncteur pour les clients HTTP et les drapeaux de fonctions
- [`phil/circuit-breaker-bundle`](https://github.com/parler-haut-interagir-librement/circuit-breaker-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/circuit-breaker-bundle)) — Le disjoncteur branché dans les clients HTTP et les drapeaux de fonctions de Symfony
- [`phil/console-bundle`](https://github.com/parler-haut-interagir-librement/console-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/console-bundle)) — Garde-fous de console par environnement et sortie horodatée
- [`phil/rate-limit-bundle`](https://github.com/parler-haut-interagir-librement/rate-limit-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/rate-limit-bundle)) — Limites de débit déclarées par attribut sur les routes, formulaires et API
- [`phil/api-keys-bundle`](https://github.com/parler-haut-interagir-librement/api-keys-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/api-keys-bundle)) — Jetons d'accès personnels pour une API publique : portées, expiration, révocation, quotas
- [`phil/spreadsheet`](https://github.com/parler-haut-interagir-librement/spreadsheet) · ✅ publié ([Packagist](https://packagist.org/packages/phil/spreadsheet)) — Lire et écrire XLSX, ODS et CSV
- [`phil/import-wizard`](https://github.com/parler-haut-interagir-librement/import-wizard) · ✅ publié ([Packagist](https://packagist.org/packages/phil/import-wizard)) — L'import guidé d'un fichier, colonne par colonne
- [`phil/json-canvas`](https://github.com/parler-haut-interagir-librement/json-canvas) · ✅ publié ([Packagist](https://packagist.org/packages/phil/json-canvas)) — Lire et écrire le format ouvert JSON Canvas
- [`phil/open-data`](https://github.com/parler-haut-interagir-librement/open-data) · ✅ publié ([Packagist](https://packagist.org/packages/phil/open-data)) — Publier les données ouvertes d'un site
- [`phil/number-words`](https://github.com/parler-haut-interagir-librement/number-words) · ✅ publié ([Packagist](https://packagist.org/packages/phil/number-words)) — Les nombres en toutes lettres sur ICU : cardinaux, ordinaux, genre et montants, corrigés pour six langues
- [`phil/natural-dates`](https://github.com/parler-haut-interagir-librement/natural-dates) · ✅ publié ([Packagist](https://packagist.org/packages/phil/natural-dates)) — Une date écrite en mots (« jeudi prochain 19 h ») comprise dans chaque langue
- [`phil/timezone-display`](https://github.com/parler-haut-interagir-librement/timezone-display) · ✅ publié ([Packagist](https://packagist.org/packages/phil/timezone-display)) — Une heure affichée dans le fuseau du visiteur
- [`phil/rate-limit`](https://github.com/parler-haut-interagir-librement/rate-limit) · ✅ publié ([Packagist](https://packagist.org/packages/phil/rate-limit)) — La garde de production des limites de débit de Symfony : la construction échoue si un limiteur compte par serveur
- [`phil/safe-http`](https://github.com/parler-haut-interagir-librement/safe-http) · ✅ publié ([Packagist](https://packagist.org/packages/phil/safe-http)) — Un client HTTP protégé pour les paquets qui lisent d'autres sites : protection contre le SSRF, limites de taille et de durée
- [`phil/rules`](https://github.com/parler-haut-interagir-librement/rules) · ✅ publié ([Packagist](https://packagist.org/packages/phil/rules)) — Des conditions fixes et composables évaluées sans code, lues par les prix, les promotions et l'accès
- [`phil/rules-bundle`](https://github.com/parler-haut-interagir-librement/rules-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/rules-bundle)) — Des règles nommées dans Symfony, leurs conditions en services étiquetés
- [`phil/measurement`](https://github.com/parler-haut-interagir-librement/measurement) · ✅ publié ([Packagist](https://packagist.org/packages/phil/measurement)) — Les unités de mesure et leur conversion, par canal de vente
- [`phil/measurement-bundle`](https://github.com/parler-haut-interagir-librement/measurement-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/measurement-bundle)) — Les mesures dans les formulaires, Doctrine et Twig de Symfony
- [`phil/custom-fields`](https://github.com/parler-haut-interagir-librement/custom-fields) · ✅ publié ([Packagist](https://packagist.org/packages/phil/custom-fields)) — Les champs personnalisés : types, trousses appliquées par catégorie, champs protégés et à formule
- [`phil/custom-fields-bundle`](https://github.com/parler-haut-interagir-librement/custom-fields-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/custom-fields-bundle)) — Les champs personnalisés dans Symfony : formulaires générés et filtres de listes
- [`phil/field-layout`](https://github.com/parler-haut-interagir-librement/field-layout) · ✅ publié ([Packagist](https://packagist.org/packages/phil/field-layout)) — La disposition déclarée des formulaires d'édition : onglets, largeurs, conditions de visibilité
- [`phil/field-layout-bundle`](https://github.com/parler-haut-interagir-librement/field-layout-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/field-layout-bundle)) — Les dispositions de champs rendues par un thème de formulaire Symfony
- [`phil/tenancy-database-bundle`](https://github.com/parler-haut-interagir-librement/tenancy-database-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/tenancy-database-bundle)) — Une base par locataire, ou la base commune, choisie à chaque requête sur une seule connexion Doctrine
- [`phil/outbox`](https://github.com/parler-haut-interagir-librement/outbox) · ✅ publié ([Packagist](https://packagist.org/packages/phil/outbox)) — Ne plus perdre un événement après une écriture en base : enregistré dans la même transaction, puis livré avec de nouveaux essais
- [`phil/outbox-bundle`](https://github.com/parler-haut-interagir-librement/outbox-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/outbox-bundle)) — phil/outbox dans Symfony : les événements dans une table Doctrine, livrés par une commande ou le Scheduler
- [`phil/timezone-display-bundle`](https://github.com/parler-haut-interagir-librement/timezone-display-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/timezone-display-bundle)) — Montrer à chaque visiteur une heure dans son propre fuseau avec Symfony : des fonctions Twig pour l'élément <time>, le fuseau du navigateur proposé par un formulaire, le fuseau du compte gardé dans Doctrine
- [`phil/ddd`](https://github.com/parler-haut-interagir-librement/ddd) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ddd)) — Les quelques types que partage chaque contexte : identifiants, événements, erreurs, bus de commandes et de requêtes

</details>

<details>
<summary><b>Contenu et texte</b> — ✅ 46 · 🧪 8</summary>

- [`phil/content-bundle`](https://github.com/parler-haut-interagir-librement/content-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-bundle)) — Pages et articles gardés par langue, étape et version, publiés du brouillon à la mise en ligne
- [`phil/ujo`](https://github.com/parler-haut-interagir-librement/ujo) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ujo)) — Des documents UJO (Universal JSON Output) lus strictement, vérifiés bloc par bloc, rendus en HTML sûr
- [`phil/ujo-bundle`](https://github.com/parler-haut-interagir-librement/ujo-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ujo-bundle)) — Les documents UJO (Universal JSON Output) dans Doctrine, les formulaires et Twig
- [`phil/markup`](https://github.com/parler-haut-interagir-librement/markup) · ✅ publié ([Packagist](https://packagist.org/packages/phil/markup)) — Markdown, BBCode, MediaWiki, DokuWiki, Creole, HTML ou texte brut rendus en HTML sûr
- [`phil/markup-bundle`](https://github.com/parler-haut-interagir-librement/markup-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/markup-bundle)) — Les formats de balisage rendus sans danger dans Twig et convertis en UJO (Universal JSON Output), en services Symfony
- [`phil/block-editor-bundle`](https://github.com/parler-haut-interagir-librement/block-editor-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/block-editor-bundle)) — Un éditeur par blocs pour les formulaires Symfony, en Stimulus, qui écrit de l'UJO (Universal JSON Output) vérifié au serveur
- [`phil/edit-lock-bundle`](https://github.com/parler-haut-interagir-librement/edit-lock-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/edit-lock-bundle)) — Un seul rédacteur par bloc : baux d'édition, présence et enregistrements poussés par Mercure
- [`phil/comments-bundle`](https://github.com/parler-haut-interagir-librement/comments-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/comments-bundle)) — Commentaires et suggestions ancrés à des passages, qui suivent le texte quand il change
- [`phil/text-diff`](https://github.com/parler-haut-interagir-librement/text-diff) · ✅ publié ([Packagist](https://packagist.org/packages/phil/text-diff)) — Ce qui a changé entre deux textes, mot à mot, paragraphe par paragraphe ou bloc par bloc
- [`phil/highlight`](https://github.com/parler-haut-interagir-librement/highlight) · ✅ publié ([Packagist](https://packagist.org/packages/phil/highlight)) — Du code en 24 langages coloré au serveur, en HTML simple que toute feuille de style habille
- [`phil/css-sanitizer`](https://github.com/parler-haut-interagir-librement/css-sanitizer) · ✅ publié ([Packagist](https://packagist.org/packages/phil/css-sanitizer)) — Laisser les gens habiller leurs pages sans que leur CSS exécute du code, charge ce qu'il ne doit pas ou sorte de son cadre
- [`phil/taxonomy-bundle`](https://github.com/parler-haut-interagir-librement/taxonomy-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/taxonomy-bundle)) — Étiquettes et arbre de catégories traduit pour toute ressource, avec leurs types de formulaire
- [`phil/svg-sanitizer`](https://github.com/parler-haut-interagir-librement/svg-sanitizer) · ✅ publié ([Packagist](https://packagist.org/packages/phil/svg-sanitizer)) — Purifier le SVG : liste blanche d'éléments et d'attributs, ni script ni référence externe
- [`phil/latex-mathml`](https://github.com/parler-haut-interagir-librement/latex-mathml) · ✅ publié ([Packagist](https://packagist.org/packages/phil/latex-mathml)) — Des formules LaTeX converties, au serveur, en MathML que les navigateurs dessinent
- [`phil/svg-chart`](https://github.com/parler-haut-interagir-librement/svg-chart) · ✅ publié ([Packagist](https://packagist.org/packages/phil/svg-chart)) — Des graphiques dessinés en SVG au serveur, d'après la configuration qu'écrit déjà un éditeur de graphiques
- [`phil/svg-blocks`](https://github.com/parler-haut-interagir-librement/svg-blocks) · ✅ publié ([Packagist](https://packagist.org/packages/phil/svg-blocks)) — Les formules, schémas, graphiques et codes QR des documents par blocs, dessinés une fois au serveur
- [`phil/svg-blocks-bundle`](https://github.com/parler-haut-interagir-librement/svg-blocks-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/svg-blocks-bundle)) — Les dessins des blocs faits à l'enregistrement dans Symfony, Mermaid dans un conteneur
- [`phil/text-diff-bundle`](https://github.com/parler-haut-interagir-librement/text-diff-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/text-diff-bundle)) — La comparaison de textes dans Twig et Stimulus
- [`phil/highlight-bundle`](https://github.com/parler-haut-interagir-librement/highlight-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/highlight-bundle)) — La coloration branchée dans le rendu UJO (Universal JSON Output) et dans Twig, avec un thème
- [`phil/wiki-bundle`](https://github.com/parler-haut-interagir-librement/wiki-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/wiki-bundle)) — Un wiki collaboratif : pages, révisions comparées, liens `[[ ]]`, verrous par bloc
- [`phil/faq-bundle`](https://github.com/parler-haut-interagir-librement/faq-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/faq-bundle)) — Les questions fréquentes par section, cherchables, en données structurées
- [`phil/glossary-bundle`](https://github.com/parler-haut-interagir-librement/glossary-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/glossary-bundle)) — Un glossaire dont les termes se lient seuls dans les textes
- [`phil/timeline-bundle`](https://github.com/parler-haut-interagir-librement/timeline-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/timeline-bundle)) — Des lignes du temps de contenus datés
- [`phil/series-bundle`](https://github.com/parler-haut-interagir-librement/series-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/series-bundle)) — Les séries de contenus
- [`phil/footnotes-sidenotes`](https://github.com/parler-haut-interagir-librement/footnotes-sidenotes) · ✅ publié ([Packagist](https://packagist.org/packages/phil/footnotes-sidenotes)) — Notes de bas de page et notes en marge
- [`phil/citations`](https://github.com/parler-haut-interagir-librement/citations) · ✅ publié ([Packagist](https://packagist.org/packages/phil/citations)) — Des références en CSL-JSON, import BibTeX et RIS, styles auteur-date, notes et numérique en anglais et en français
- [`phil/content-warnings`](https://github.com/parler-haut-interagir-librement/content-warnings) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-warnings)) — Avertissements de contenu pour jeux, livres, articles et événements, sur une liste de base traduite
- [`phil/content-warnings-bundle`](https://github.com/parler-haut-interagir-librement/content-warnings-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-warnings-bundle)) — Les avertissements de contenu dans les formulaires, les pages et les filtres
- [`phil/content-templates`](https://github.com/parler-haut-interagir-librement/content-templates) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-templates)) — Les gabarits d'un nouveau contenu
- [`phil/curated-lists`](https://github.com/parler-haut-interagir-librement/curated-lists) · ✅ publié ([Packagist](https://packagist.org/packages/phil/curated-lists)) — Des listes de contenus choisies et commentées
- [`phil/related-content`](https://github.com/parler-haut-interagir-librement/related-content) · ✅ publié ([Packagist](https://packagist.org/packages/phil/related-content)) — Les contenus voisins et les produits voisins
- [`phil/content-transfer`](https://github.com/parler-haut-interagir-librement/content-transfer) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-transfer)) — Transférer un contenu d'un site à l'autre avec ses médias et ses liens
- [`phil/editorial-calendar`](https://github.com/parler-haut-interagir-librement/editorial-calendar) · ✅ publié ([Packagist](https://packagist.org/packages/phil/editorial-calendar)) — Le calendrier éditorial des publications
- [`phil/page-protection`](https://github.com/parler-haut-interagir-librement/page-protection) · ✅ publié ([Packagist](https://packagist.org/packages/phil/page-protection)) — Des pages verrouillées ou réservées à des rôles
- [`phil/reading-progress`](https://github.com/parler-haut-interagir-librement/reading-progress) · ✅ publié ([Packagist](https://packagist.org/packages/phil/reading-progress)) — La progression de lecture d'un long contenu
- [`phil/publishing`](https://github.com/parler-haut-interagir-librement/publishing) · ✅ publié ([Packagist](https://packagist.org/packages/phil/publishing)) — Les événements PagePublished et PageRetired et leur contrat, pour ce qui suit une page qui passe en ligne ou hors ligne
- [`phil/story-graph`](https://github.com/parler-haut-interagir-librement/story-graph) · ✅ publié ([Packagist](https://packagist.org/packages/phil/story-graph)) — Un graphe narratif à embranchements pour les leçons à embranchements et les livres-jeux
- [`phil/content-access`](https://github.com/parler-haut-interagir-librement/content-access) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-access)) — L'accès au contenu par droits : public, membres, paliers, accès anticipé, durées fixes ou glissantes
- [`phil/content-access-bundle`](https://github.com/parler-haut-interagir-librement/content-access-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-access-bundle)) — L'accès au contenu dans Symfony : voters, vérifications Twig et administration des règles
- [`phil/share-links`](https://github.com/parler-haut-interagir-librement/share-links) · ✅ publié ([Packagist](https://packagist.org/packages/phil/share-links)) — Des liens privés nommés vers du contenu non publié, avec compteur de visites et révocation
- [`phil/share-links-bundle`](https://github.com/parler-haut-interagir-librement/share-links-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/share-links-bundle)) — Les liens de partage dans Symfony : routes, aperçu en bac à sable, révocation
- [`phil/suggested-edits`](https://github.com/parler-haut-interagir-librement/suggested-edits) · ✅ publié ([Packagist](https://packagist.org/packages/phil/suggested-edits)) — Des modifications suggérées à un message ou à tout un contenu
- [`phil/form-logic`](https://github.com/parler-haut-interagir-librement/form-logic) · ✅ publié ([Packagist](https://packagist.org/packages/phil/form-logic)) — La logique conditionnelle des formulaires, évaluée de la même façon en PHP et en Stimulus, le serveur faisant foi
- [`phil/profile-editorial`](https://github.com/parler-haut-interagir-librement/profile-editorial) · ✅ publié ([Packagist](https://packagist.org/packages/phil/profile-editorial)) — Un seul require pour les paquets qui publient du contenu éditorial : balisage sûr, citations, notes et données schema.org
- [`phil/content-transfer-bundle`](https://github.com/parler-haut-interagir-librement/content-transfer-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-transfer-bundle)) — Déplacer du contenu entre sites Symfony : des paquets tirés sans risque de l'API d'un autre site, gardés dans Doctrine jusqu'à leur import, et une table des correspondances qui met à jour au lieu de copier
- [`phil/content-templates-bundle`](https://github.com/parler-haut-interagir-librement/content-templates-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/content-templates-bundle)) — Les gabarits de contenu et les réponses toutes faites dans Symfony : gardés dans Doctrine DBAL, choisis côte à côte avec un aperçu de chacun, remplis par la syntaxe fermée de la bibliothèque.
- `phil/credits` · 🧪 en incubation — La page des crédits d'une œuvre : contributeurs, rôles, ordre
- `phil/content-queries` · 🧪 en incubation — Des listes de contenus définies par une requête dans l'administration
- `phil/content-expiry` · 🧪 en incubation — Un contenu qui signale son âge ou expire à une date
- `phil/dictionary` · 🧪 en incubation — Un dictionnaire et un thésaurus derrière un port
- `phil/release-notes` · 🧪 en incubation — Les notes de version annoncées
- `phil/content-archive` · 🧪 en incubation — Une archive de contenu portable : UJO (Universal JSON Output) fidèle, Markdown lisible, médias
- `phil/live-preview-bundle` · 🧪 en incubation — L'aperçu en direct sur plusieurs cibles et tailles d'appareil, remplacé sur place par Turbo
- `phil/curated-lists-bundle` · 🧪 en incubation — phil/curated-lists dans Symfony : les listes thématiques et leurs entrées gardées dans votre base par Doctrine DBAL, contributions ouvertes selon le niveau de confiance, effacées avec le compte

</details>

<details>
<summary><b>Langues, traduction et typographie</b> — ✅ 5 · 🧪 2</summary>

- [`phil/translation-bundle`](https://github.com/parler-haut-interagir-librement/translation-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/translation-bundle)) — Un écran de traduction : segments qui survivent aux modifications, mémoire et glossaire qui vérifie
- [`phil/translation-memory`](https://github.com/parler-haut-interagir-librement/translation-memory) · ✅ publié ([Packagist](https://packagist.org/packages/phil/translation-memory)) — Traduction par segments qui réutilise l'acquis et garde les termes constants
- [`phil/typography`](https://github.com/parler-haut-interagir-librement/typography) · ✅ publié ([Packagist](https://packagist.org/packages/phil/typography)) — Vrais guillemets, tirets, espaces françaises et césure dans votre HTML, dans toutes les langues
- [`phil/typography-bundle`](https://github.com/parler-haut-interagir-librement/typography-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/typography-bundle)) — La typographie partout où une application Symfony écrit du texte
- [`phil/locale-dimensions`](https://github.com/parler-haut-interagir-librement/locale-dimensions) · ✅ publié ([Packagist](https://packagist.org/packages/phil/locale-dimensions)) — Les locales, les versions et les chaînes de repli déclarées, en simples objets-valeurs
- `phil/machine-translation` · 🧪 en incubation — Des traductions proposées par la machine, toujours relues
- `phil/translation-ui` · 🧪 en incubation — L'interface de traduction des contenus et des messages d'un site

</details>

<details>
<summary><b>Médias, documents et impression</b> — ✅ 29 · 🧪 5</summary>

- [`phil/media-bundle`](https://github.com/parler-haut-interagir-librement/media-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/media-bundle)) — Fichiers et images téléversés, décrits, versionnés et servis à des URL signées
- [`phil/document-import`](https://github.com/parler-haut-interagir-librement/document-import) · ✅ publié ([Packagist](https://packagist.org/packages/phil/document-import)) — Documents de traitement de texte, Markdown et HTML convertis en UJO (Universal JSON Output), avec le relevé de ce qui n'a pas passé
- [`phil/epub`](https://github.com/parler-haut-interagir-librement/epub) · ✅ publié ([Packagist](https://packagist.org/packages/phil/epub)) — Des livres EPUB 3 tirés de votre HTML, valides pour EPUBCheck et lisibles par les aides techniques
- [`phil/fonts`](https://github.com/parler-haut-interagir-librement/fonts) · ✅ publié ([Packagist](https://packagist.org/packages/phil/fonts)) — Ce qu'un fichier de police dit de lui-même — noms, graisse, licence d'intégration — et sa règle `@font-face`
- [`phil/paged-media`](https://github.com/parler-haut-interagir-librement/paged-media) · ✅ publié ([Packagist](https://packagist.org/packages/phil/paged-media)) — Les PDF derrière une seule API : écrivain natif sans dépendance, champs de formulaire, imprimés, client Gotenberg
- [`phil/paged-media-bundle`](https://github.com/parler-haut-interagir-librement/paged-media-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/paged-media-bundle)) — Les PDF dans Symfony, par un écrivain natif ou Gotenberg, par un seul service, tout de suite ou par Messenger
- [`phil/print-preflight`](https://github.com/parler-haut-interagir-librement/print-preflight) · ✅ publié ([Packagist](https://packagist.org/packages/phil/print-preflight)) — Repérer ce qu'un imprimeur refuserait avant que le fichier lui parvienne
- [`phil/document-import-bundle`](https://github.com/parler-haut-interagir-librement/document-import-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/document-import-bundle)) — L'import de documents branché dans la médiathèque
- [`phil/fonts-bundle`](https://github.com/parler-haut-interagir-librement/fonts-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/fonts-bundle)) — Un dossier de polices en catalogue, le CSS `@font-face` et un registre des licences vérifié par une commande
- [`phil/epub-bundle`](https://github.com/parler-haut-interagir-librement/epub-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/epub-bundle)) — Les livres EPUB dans Symfony, bâtis de sources déclarées par attribut, tout de suite ou par Messenger
- [`phil/print-preflight-bundle`](https://github.com/parler-haut-interagir-librement/print-preflight-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/print-preflight-bundle)) — Des profils d'imprimeur et des vérifications par attribut, les documents vérifiés avant l'impression
- [`phil/print-compositor`](https://github.com/parler-haut-interagir-librement/print-compositor) · ✅ publié ([Packagist](https://packagist.org/packages/phil/print-compositor)) — Maquettes de vêtements et fichiers d'impression, une couche par encre
- [`phil/qr-code`](https://github.com/parler-haut-interagir-librement/qr-code) · ✅ publié ([Packagist](https://packagist.org/packages/phil/qr-code)) — Des codes QR en PHP pur, Reed-Solomon compris, en SVG et PNG
- [`phil/qr-code-bundle`](https://github.com/parler-haut-interagir-librement/qr-code-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/qr-code-bundle)) — Les codes QR dans Twig, les routes et les contenus typés (URL, vCard, Wi-Fi, iCalendar)
- [`phil/gallery-bundle`](https://github.com/parler-haut-interagir-librement/gallery-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/gallery-bundle)) — Des galeries de photos par album et par événement
- [`phil/video-bundle`](https://github.com/parler-haut-interagir-librement/video-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/video-bundle)) — Des vidéos hébergées ou liées, sous-titres et chapitres
- [`phil/live-stream-bundle`](https://github.com/parler-haut-interagir-librement/live-stream-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/live-stream-bundle)) — La diffusion en direct annoncée, intégrée et archivée
- [`phil/transcription`](https://github.com/parler-haut-interagir-librement/transcription) · ✅ publié ([Packagist](https://packagist.org/packages/phil/transcription)) — La transcription d'un audio ou d'une vidéo derrière un port
- [`phil/avatar`](https://github.com/parler-haut-interagir-librement/avatar) · ✅ publié ([Packagist](https://packagist.org/packages/phil/avatar)) — Des avatars générés
- [`phil/document-preview`](https://github.com/parler-haut-interagir-librement/document-preview) · ✅ publié ([Packagist](https://packagist.org/packages/phil/document-preview)) — L'aperçu d'un document
- [`phil/pdf-watermark`](https://github.com/parler-haut-interagir-librement/pdf-watermark) · ✅ publié ([Packagist](https://packagist.org/packages/phil/pdf-watermark)) — Le filigrane personnalisé d'un PDF vendu
- [`phil/braille-export`](https://github.com/parler-haut-interagir-librement/braille-export) · ✅ publié ([Packagist](https://packagist.org/packages/phil/braille-export)) — L'export en braille abrégé ou intégral d'un document
- [`phil/paged-media-weasyprint`](https://github.com/parler-haut-interagir-librement/paged-media-weasyprint) · ✅ publié ([Packagist](https://packagist.org/packages/phil/paged-media-weasyprint)) — Le moteur WeasyPrint des médias paginés : HTML et CSS mis en page en PDF, sans réseau
- [`phil/creation-disclosure`](https://github.com/parler-haut-interagir-librement/creation-disclosure) · ✅ publié ([Packagist](https://packagist.org/packages/phil/creation-disclosure)) — La façon dont une œuvre a été faite, déclarée partie par partie dans le vocabulaire Digital Source Type de l'IPTC
- [`phil/audio`](https://github.com/parler-haut-interagir-librement/audio) · ✅ publié ([Packagist](https://packagist.org/packages/phil/audio)) — L'audio : transcodage facultatif, forme d'onde, extraits et lecteur accessible qui fonctionne sans JavaScript
- [`phil/audio-bundle`](https://github.com/parler-haut-interagir-librement/audio-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/audio-bundle)) — L'audio dans Symfony : composant de lecteur, téléversements et tâches de transcodage
- [`phil/timed-text`](https://github.com/parler-haut-interagir-librement/timed-text) · ✅ publié ([Packagist](https://packagist.org/packages/phil/timed-text)) — Le texte minuté lu et écrit : WebVTT, SRT, chapitres et transcriptions Podcasting 2.0
- [`phil/braille-export-liblouis`](https://github.com/parler-haut-interagir-librement/braille-export-liblouis) · ✅ publié ([Packagist](https://packagist.org/packages/phil/braille-export-liblouis)) — L'adaptateur de l'export braille qui appelle liblouis
- [`phil/slides-bundle`](https://github.com/parler-haut-interagir-librement/slides-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/slides-bundle)) — Des diapositives lues dans un document UJO, avec mode présentateur, notes, minuterie et export PDF
- `phil/podcast-bundle` · 🧪 en incubation — Un balado : épisodes, flux Podcasting 2.0, chapitres, transcriptions
- `phil/image-editor` · 🧪 en incubation — Un éditeur d'image : recadrage, rotation, filtres, annotations
- `phil/demo-videos` · 🧪 en incubation — Les vidéos de démonstration d'un produit ou d'un paquet
- `phil/music-bundle` · 🧪 en incubation — La musique d'un artiste ou d'un groupe : albums, pistes, ventes et écoute sans achat
- `phil/diagram` · 🧪 en incubation — Des diagrammes écrits en texte et rendus en SVG au serveur, avec une description textuelle

</details>

<details>
<summary><b>Recherche, référencement et Web ouvert</b> — ✅ 20 · 🧪 5</summary>

- [`phil/search-bundle`](https://github.com/parler-haut-interagir-librement/search-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/search-bundle)) — La recherche plein texte dans vos ressources, tenue à jour à chaque flush de Doctrine
- [`phil/search-loupe`](https://github.com/parler-haut-interagir-librement/search-loupe) · ✅ publié ([Packagist](https://packagist.org/packages/phil/search-loupe)) — Une recherche tolérante aux fautes dans des fichiers SQLite, sans serveur
- [`phil/sitemap`](https://github.com/parler-haut-interagir-librement/sitemap) · ✅ publié ([Packagist](https://packagist.org/packages/phil/sitemap)) — Des plans de site XML bâtis de pages vérifiées, coupés aux limites du protocole
- [`phil/sitemap-bundle`](https://github.com/parler-haut-interagir-librement/sitemap-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/sitemap-bundle)) — `/sitemap.xml` tiré des options de route, de fournisseurs d'URL et d'un événement
- [`phil/search-synonyms`](https://github.com/parler-haut-interagir-librement/search-synonyms) · ✅ publié ([Packagist](https://packagist.org/packages/phil/search-synonyms)) — Les synonymes de la recherche par langue : règles équivalentes et à sens unique, validées, gardées en fichiers ou dans l'application
- [`phil/social-cards`](https://github.com/parler-haut-interagir-librement/social-cards) · ✅ publié ([Packagist](https://packagist.org/packages/phil/social-cards)) — Balises Open Graph et images de partage générées
- [`phil/social-cards-bundle`](https://github.com/parler-haut-interagir-librement/social-cards-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/social-cards-bundle)) — Les métadonnées de partage et les cartes générées dans Symfony, avec l'aperçu des liens entrants
- [`phil/structured-data`](https://github.com/parler-haut-interagir-librement/structured-data) · ✅ publié ([Packagist](https://packagist.org/packages/phil/structured-data)) — Le graphe schema.org d'une page, assemblé de morceaux JSON-LD
- [`phil/structured-data-bundle`](https://github.com/parler-haut-interagir-librement/structured-data-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/structured-data-bundle)) — Le graphe schema.org d'une page dans Symfony, avec une commande qui le vérifie
- [`phil/feed-bundle`](https://github.com/parler-haut-interagir-librement/feed-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/feed-bundle)) — Flux RSS, Atom et JSON Feed de tout contenu
- [`phil/seo-check`](https://github.com/parler-haut-interagir-librement/seo-check) · ✅ publié ([Packagist](https://packagist.org/packages/phil/seo-check)) — Le contrôle de référencement à la publication : titre, description, liens, données structurées
- [`phil/link-checker`](https://github.com/parler-haut-interagir-librement/link-checker) · ✅ publié ([Packagist](https://packagist.org/packages/phil/link-checker)) — Trouver et signaler les liens morts
- [`phil/redirects-bundle`](https://github.com/parler-haut-interagir-librement/redirects-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/redirects-bundle)) — Redirections 301 gérées, suivi des 404, anciens domaines
- [`phil/short-link-bundle`](https://github.com/parler-haut-interagir-librement/short-link-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/short-link-bundle)) — Des liens courts sur un domaine dédié, visites comptées sans pistage
- [`phil/well-known-bundle`](https://github.com/parler-haut-interagir-librement/well-known-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/well-known-bundle)) — Les adresses `/.well-known/` : security.txt, change-password, WebFinger, nodeinfo
- [`phil/webmention-bundle`](https://github.com/parler-haut-interagir-librement/webmention-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/webmention-bundle)) — Envoyer et recevoir des Webmention
- [`phil/embed-bundle`](https://github.com/parler-haut-interagir-librement/embed-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/embed-bundle)) — Des fonctions intégrables ailleurs : un jeton signé pour une origine, `frame-ancestors` pour elle seule
- [`phil/search-console`](https://github.com/parler-haut-interagir-librement/search-console) · ✅ publié ([Packagist](https://packagist.org/packages/phil/search-console)) — Les données de Google Search Console, lues pour tout site
- [`phil/search-console-bundle`](https://github.com/parler-haut-interagir-librement/search-console-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/search-console-bundle)) — Search Console dans Symfony : identifiants, récupérations planifiées, widgets de tableau de bord
- [`phil/feed-import`](https://github.com/parler-haut-interagir-librement/feed-import) · ✅ publié ([Packagist](https://packagist.org/packages/phil/feed-import)) — Des fils RSS et Atom importés comme contenu
- `phil/indexnow` · 🧪 en incubation — Prévenir les moteurs de recherche par IndexNow
- `phil/indexnow-bundle` · 🧪 en incubation — IndexNow dans Symfony : le fichier de clé servi, les pages publiées ou retirées envoyées après la réponse
- `phil/activitypub-bundle` · 🧪 en incubation — La fédération ActivityPub complète pour les membres (sur option) et les groupes
- `phil/oembed-bundle` · 🧪 en incubation — Un fournisseur oEmbed pour vos pages
- `phil/sitemap-visual` · 🧪 en incubation — Le plan du site dessiné pour les visiteurs

</details>

<details>
<summary><b>Identité, accès et sécurité</b> — ✅ 36</summary>

- [`phil/user-secrets-bundle`](https://github.com/parler-haut-interagir-librement/user-secrets-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/user-secrets-bundle)) — Les clés que les gens prêtent à votre application, scellées et à eux seuls
- [`phil/bot-detection-bundle`](https://github.com/parler-haut-interagir-librement/bot-detection-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/bot-detection-bundle)) — Distinguer un robot d'un humain dans le navigateur, sans CAPTCHA
- [`phil/spam-protection`](https://github.com/parler-haut-interagir-librement/spam-protection) · ✅ publié ([Packagist](https://packagist.org/packages/phil/spam-protection)) — Repérer le pourriel d'un formulaire sans CAPTCHA, en PHP simple
- [`phil/spam-protection-bundle`](https://github.com/parler-haut-interagir-librement/spam-protection-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/spam-protection-bundle)) — Garder le pourriel hors des formulaires Symfony sans CAPTCHA, ni tiers, ni identifiant
- [`phil/identity-provider-bundle`](https://github.com/parler-haut-interagir-librement/identity-provider-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/identity-provider-bundle)) — Un fournisseur OpenID Connect pour Symfony : passkeys, mots de passe, TOTP, step-up
- [`phil/identity-provider-google-bundle`](https://github.com/parler-haut-interagir-librement/identity-provider-google-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/identity-provider-google-bundle)) — La connexion Google du fournisseur d'identité, premier paquet de connexion fédérée
- [`phil/identity-client-bundle`](https://github.com/parler-haut-interagir-librement/identity-client-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/identity-client-bundle)) — Brancher un site Symfony à un fournisseur OpenID, sur `oidc_login` de Symfony 8.2
- [`phil/saml-sp`](https://github.com/parler-haut-interagir-librement/saml-sp) · ✅ publié ([Packagist](https://packagist.org/packages/phil/saml-sp)) — Connecter les gens avec le compte de leur organisation : un fournisseur de service SAML 2.0 en PHP pur
- [`phil/saml-sp-bundle`](https://github.com/parler-haut-interagir-librement/saml-sp-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/saml-sp-bundle)) — La connexion SAML 2.0 dans Symfony, un fournisseur d'identité par organisation, comptes créés à la première connexion
- [`phil/organizations-bundle`](https://github.com/parler-haut-interagir-librement/organizations-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/organizations-bundle)) — Organisations, rôles et invitations
- [`phil/access-bundle`](https://github.com/parler-haut-interagir-librement/access-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/access-bundle)) — La visibilité par élément, des niveaux de partage qui expirent seuls, des groupes d'accès et un « voir comme ce membre » journalisé
- [`phil/webauthn-step-up`](https://github.com/parler-haut-interagir-librement/webauthn-step-up) · ✅ publié ([Packagist](https://packagist.org/packages/phil/webauthn-step-up)) — Confirmer une action sensible par une clé d'accès
- [`phil/passwords`](https://github.com/parler-haut-interagir-librement/passwords) · ✅ publié ([Packagist](https://packagist.org/packages/phil/passwords)) — Une jauge de robustesse avec ses propres dictionnaires, vérification des fuites par k-anonymat, génération
- [`phil/browser-security-bundle`](https://github.com/parler-haut-interagir-librement/browser-security-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/browser-security-bundle)) — Les protections qu'une application Symfony demande au navigateur : CSP avec nonces, HSTS, témoins signés
- [`phil/route-access-check`](https://github.com/parler-haut-interagir-librement/route-access-check) · ✅ publié ([Packagist](https://packagist.org/packages/phil/route-access-check)) — Faire échouer la CI quand une route n'a pas de règle d'accès
- [`phil/route-access-check-bundle`](https://github.com/parler-haut-interagir-librement/route-access-check-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/route-access-check-bundle)) — Le contrôle d'accès des routes en commande Symfony, avec baseline et mode strict
- [`phil/upload-scan`](https://github.com/parler-haut-interagir-librement/upload-scan) · ✅ publié ([Packagist](https://packagist.org/packages/phil/upload-scan)) — L'antivirus des téléversements derrière un port
- [`phil/upload-scan-bundle`](https://github.com/parler-haut-interagir-librement/upload-scan-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/upload-scan-bundle)) — L'analyse des téléversements dans Symfony : contrainte de fichier, quarantaine et nouvelles analyses
- [`phil/fraud-signals`](https://github.com/parler-haut-interagir-librement/fraud-signals) · ✅ publié ([Packagist](https://packagist.org/packages/phil/fraud-signals)) — Les signaux de fraude d'une commande ou d'une inscription
- [`phil/trust-levels`](https://github.com/parler-haut-interagir-librement/trust-levels) · ✅ publié ([Packagist](https://packagist.org/packages/phil/trust-levels)) — Des niveaux de confiance qui ouvrent des droits avec l'activité
- [`phil/verification-marks`](https://github.com/parler-haut-interagir-librement/verification-marks) · ✅ publié ([Packagist](https://packagist.org/packages/phil/verification-marks)) — La marque d'un compte vérifié
- [`phil/invitations`](https://github.com/parler-haut-interagir-librement/invitations) · ✅ publié ([Packagist](https://packagist.org/packages/phil/invitations)) — L'invitation d'une personne par un membre, avec ses limites
- [`phil/resource-permissions`](https://github.com/parler-haut-interagir-librement/resource-permissions) · ✅ publié ([Packagist](https://packagist.org/packages/phil/resource-permissions)) — Des permissions par ressource héritées le long d'un arbre, la plus précise l'emportant
- [`phil/access-codes`](https://github.com/parler-haut-interagir-librement/access-codes) · ✅ publié ([Packagist](https://packagist.org/packages/phil/access-codes)) — Des codes à usage unique par lots nommés, avec page d'échange et codes stockés sous forme d'empreinte
- [`phil/access-links`](https://github.com/parler-haut-interagir-librement/access-links) · ✅ publié ([Packagist](https://packagist.org/packages/phil/access-links)) — Les invitations par lien personnel : jeton, validité, rappels, réponse modifiable
- [`phil/delegated-accounts`](https://github.com/parler-haut-interagir-librement/delegated-accounts) · ✅ publié ([Packagist](https://packagist.org/packages/phil/delegated-accounts)) — Un parent gère les comptes de ses enfants mineurs, avec des vérifications d'âge
- [`phil/incident-mode-bundle`](https://github.com/parler-haut-interagir-librement/incident-mode-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/incident-mode-bundle)) — Suspendre les inscriptions, les invitations ou des formulaires pendant une attaque, avec un avis public honnête et une levée à la fin
- [`phil/profile-secure-input`](https://github.com/parler-haut-interagir-librement/profile-secure-input) · ✅ publié ([Packagist](https://packagist.org/packages/phil/profile-secure-input)) — Un seul require pour les paquets qui gardent ce que les usagers envoient : adresses, requêtes sortantes, débit, pourriel et téléversements
- [`phil/cors-bundle`](https://github.com/parler-haut-interagir-librement/cors-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/cors-bundle)) — Laisser les navigateurs appeler votre API depuis les origines permises : règles CORS par chemin, préflight répondu tôt, jamais de joker avec les identifiants
- [`phil/identity-provider-apple-bundle`](https://github.com/parler-haut-interagir-librement/identity-provider-apple-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/identity-provider-apple-bundle)) — La connexion Apple du fournisseur d'identité, relais privé compris, sessions fermées quand l'accès est révoqué
- [`phil/webauthn-fixtures`](https://github.com/parler-haut-interagir-librement/webauthn-fixtures) · ✅ publié ([Packagist](https://packagist.org/packages/phil/webauthn-fixtures)) — Des authentificateurs logiciels et des écrivains CBOR pour tester le code des clés d'accès : clés ES256, RS256 et EdDSA, inscriptions, connexions et réponses altérées
- [`phil/webauthn`](https://github.com/parler-haut-interagir-librement/webauthn) · ✅ publié ([Packagist](https://packagist.org/packages/phil/webauthn)) — La vérification des clés d'accès sans cadriciel WebAuthn : clés ES256, RS256 et EdDSA, CBOR borné, signatures et compteurs
- [`phil/verification-marks-bundle`](https://github.com/parler-haut-interagir-librement/verification-marks-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/verification-marks-bundle)) — Les marques de vérification dans Symfony : sites et domaines prouvés par HTTP sûr et DNS, revérifiés à l'horaire
- [`phil/fraud-signals-bundle`](https://github.com/parler-haut-interagir-librement/fraud-signals-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/fraud-signals-bundle)) — phil/fraud-signals dans Symfony : les signaux et la politique en configuration, des compteurs partagés par les workers, les listes d'IP et de domaines de courriel téléchargées par une commande
- [`phil/secrets-rotation-bundle`](https://github.com/parler-haut-interagir-librement/secrets-rotation-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/secrets-rotation-bundle)) — phil/secrets-rotation dans Symfony : trousseaux en fichiers, avance quotidienne, commandes de rotation et de compromission
- [`phil/delegated-accounts-bundle`](https://github.com/parler-haut-interagir-librement/delegated-accounts-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/delegated-accounts-bundle)) — Agir pour une autre personne sans partager de mot de passe, dans Symfony : qui peut agir pour qui, et pour quel compte agit chaque session

</details>

<details>
<summary><b>Vie privée, accessibilité et conformité</b> — ✅ 22</summary>

- [`phil/privacy-bundle`](https://github.com/parler-haut-interagir-librement/privacy-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/privacy-bundle)) — Déclarer les champs personnels, caviarder les journaux, répondre aux demandes d'accès et d'effacement (Loi 25, RGPD)
- [`phil/analytics-bundle`](https://github.com/parler-haut-interagir-librement/analytics-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/analytics-bundle)) — Les visites comptées en agrégats quotidiens, jamais liées à une personne
- [`phil/audit-bundle`](https://github.com/parler-haut-interagir-librement/audit-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/audit-bundle)) — Un journal d'audit en ajout seul, qui montre toute altération et permet quand même d'effacer les renseignements personnels
- [`phil/ip-anonymizer`](https://github.com/parler-haut-interagir-librement/ip-anonymizer) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ip-anonymizer)) — Tronquer, hacher avec sel et généraliser les adresses IP
- [`phil/legal-notices`](https://github.com/parler-haut-interagir-librement/legal-notices) · ✅ publié ([Packagist](https://packagist.org/packages/phil/legal-notices)) — Les mentions légales et la politique de confidentialité d'un site
- [`phil/terms-bundle`](https://github.com/parler-haut-interagir-librement/terms-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/terms-bundle)) — Des conditions d'utilisation versionnées et leur acceptation
- [`phil/accessibility-check`](https://github.com/parler-haut-interagir-librement/accessibility-check) · ✅ publié ([Packagist](https://packagist.org/packages/phil/accessibility-check)) — Le contrôle d'accessibilité à la publication : textes de remplacement, ordre des titres, contraste
- [`phil/accessibility-statement`](https://github.com/parler-haut-interagir-librement/accessibility-statement) · ✅ publié ([Packagist](https://packagist.org/packages/phil/accessibility-statement)) — Des déclarations d'accessibilité versionnées : conformité déclarée, critères non atteints, solutions de rechange et contact
- [`phil/accessibility-info`](https://github.com/parler-haut-interagir-librement/accessibility-info) · ✅ publié ([Packagist](https://packagist.org/packages/phil/accessibility-info)) — Les renseignements d'accessibilité d'un lieu ou d'un événement
- [`phil/easy-read`](https://github.com/parler-haut-interagir-librement/easy-read) · ✅ publié ([Packagist](https://packagist.org/packages/phil/easy-read)) — La version en langage simplifié d'un contenu, et sa vérification
- [`phil/age-gate`](https://github.com/parler-haut-interagir-librement/age-gate) · ✅ publié ([Packagist](https://packagist.org/packages/phil/age-gate)) — La vérification d'âge déclarative d'un contenu ou d'une annonce
- [`phil/heatmaps`](https://github.com/parler-haut-interagir-librement/heatmaps) · ✅ publié ([Packagist](https://packagist.org/packages/phil/heatmaps)) — Des cartes de chaleur agrégées, sans identifiant
- [`phil/accessibility-statement-bundle`](https://github.com/parler-haut-interagir-librement/accessibility-statement-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/accessibility-statement-bundle)) — La page de déclaration d'accessibilité versionnée, en anglais et en français, avec un lien de pied de page
- [`phil/legal-notices-bundle`](https://github.com/parler-haut-interagir-librement/legal-notices-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/legal-notices-bundle)) — Les pages d'avis légal et de politique de confidentialité, par langue, chaque version à sa propre adresse
- [`phil/indexing-consent`](https://github.com/parler-haut-interagir-librement/indexing-consent) · ✅ publié ([Packagist](https://packagist.org/packages/phil/indexing-consent)) — La portée d'une fiche publique décidée par la personne qu'elle concerne : listée, non indexée ou non listée
- [`phil/guardian-consent`](https://github.com/parler-haut-interagir-librement/guardian-consent) · ✅ publié ([Packagist](https://packagist.org/packages/phil/guardian-consent)) — Tranches d'âge et consentement parental des mineurs de moins de 14 ans, comme l'exige la loi québécoise
- [`phil/account-lifecycle`](https://github.com/parler-haut-interagir-librement/account-lifecycle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/account-lifecycle)) — Les comptes inactifs avertis, désactivés, puis supprimés ou anonymisés
- [`phil/audit-viewer-bundle`](https://github.com/parler-haut-interagir-librement/audit-viewer-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/audit-viewer-bundle)) — Le journal d'audit de phil/audit-bundle, lu dans une administration EasyAdmin
- [`phil/age-gate-bundle`](https://github.com/parler-haut-interagir-librement/age-gate-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/age-gate-bundle)) — Ouvrir un contenu selon son âge minimal dans Symfony : un formulaire neutre qui demande une tranche d'âge, la réponse gardée en session le temps de la visite, un voteur pour is_granted()
- [`phil/easy-read-bundle`](https://github.com/parler-haut-interagir-librement/easy-read-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/easy-read-bundle)) — phil/easy-read dans Symfony : des versions gardées dans Doctrine, des formulaires pour les écrire et les relire, et la version validée affichée à côté de sa source dans Twig
- [`phil/guardian-consent-bundle`](https://github.com/parler-haut-interagir-librement/guardian-consent-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/guardian-consent-bundle)) — phil/guardian-consent dans Symfony : tranches d'âge et consentement parental des moins de 14 ans
- [`phil/accessibility-info-bundle`](https://github.com/parler-haut-interagir-librement/accessibility-info-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/accessibility-info-bundle)) — phil/accessibility-info dans Symfony : l'accessibilité d'un lieu ou d'un événement, gardée, affichée et ses manques relevés

</details>

<details>
<summary><b>Communauté</b> — ✅ 41 · 🧪 12</summary>

- [`phil/chat-community`](https://github.com/parler-haut-interagir-librement/chat-community) · ✅ publié ([Packagist](https://packagist.org/packages/phil/chat-community)) — Relier une communauté à un service de clavardage : rôles liés, événements reproduits, annonces
- [`phil/forum-bundle`](https://github.com/parler-haut-interagir-librement/forum-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/forum-bundle)) — Des forums par section, leur clavardage, le signalement et la modération par section
- [`phil/moderation-bundle`](https://github.com/parler-haut-interagir-librement/moderation-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/moderation-bundle)) — Une seule file de signalements pour forums, commentaires, réactions, annonces et messages
- [`phil/reactions-bundle`](https://github.com/parler-haut-interagir-librement/reactions-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/reactions-bundle)) — Les réactions à un contenu, une par membre, liste choisie par site
- [`phil/mentions-bundle`](https://github.com/parler-haut-interagir-librement/mentions-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/mentions-bundle)) — Les @mentions dans un texte, et leur notification
- [`phil/follow-bundle`](https://github.com/parler-haut-interagir-librement/follow-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/follow-bundle)) — Suivre un contenu, un fil, une fiche ou un membre
- [`phil/conversation-bundle`](https://github.com/parler-haut-interagir-librement/conversation-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/conversation-bundle)) — Les messages privés à deux ou en groupe, chiffrés au repos
- [`phil/groups-bundle`](https://github.com/parler-haut-interagir-librement/groups-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/groups-bundle)) — Des groupes de membres
- [`phil/profiles-bundle`](https://github.com/parler-haut-interagir-librement/profiles-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/profiles-bundle)) — La page publique d'un membre : ce qu'il y montre, et à qui
- [`phil/reviews-bundle`](https://github.com/parler-haut-interagir-librement/reviews-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/reviews-bundle)) — Avis et notes modérés sur un produit, un jeu ou un lieu
- [`phil/poll-bundle`](https://github.com/parler-haut-interagir-librement/poll-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/poll-bundle)) — Des scrutins anonymes modifiables par reçu, et le vote unique transférable de Meek avec ses tours
- [`phil/poll`](https://github.com/parler-haut-interagir-librement/poll) · ✅ publié ([Packagist](https://packagist.org/packages/phil/poll)) — Un moteur de vote : des bulletins vérifiés selon les règles de leur scrutin, comptés en classements
- [`phil/survey-bundle`](https://github.com/parler-haut-interagir-librement/survey-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/survey-bundle)) — Des questionnaires à sections et à logique conditionnelle
- [`phil/ideas-bundle`](https://github.com/parler-haut-interagir-librement/ideas-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ideas-bundle)) — Une boîte à idées avec statuts et votes
- [`phil/qa-bundle`](https://github.com/parler-haut-interagir-librement/qa-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/qa-bundle)) — Des questions et leurs réponses, la meilleure acceptée
- [`phil/code-of-conduct`](https://github.com/parler-haut-interagir-librement/code-of-conduct) · ✅ publié ([Packagist](https://packagist.org/packages/phil/code-of-conduct)) — Un code de conduite, son acceptation et ses signalements
- [`phil/onboarding-bundle`](https://github.com/parler-haut-interagir-librement/onboarding-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/onboarding-bundle)) — L'accueil d'un nouveau membre : étapes, visite guidée, liste à cocher
- [`phil/bookmarks-bundle`](https://github.com/parler-haut-interagir-librement/bookmarks-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/bookmarks-bundle)) — Les signets d'un membre, rangés en listes
- [`phil/user-lists`](https://github.com/parler-haut-interagir-librement/user-lists) · ✅ publié ([Packagist](https://packagist.org/packages/phil/user-lists)) — Les listes de membres qu'un membre tient
- [`phil/listings`](https://github.com/parler-haut-interagir-librement/listings) · ✅ publié ([Packagist](https://packagist.org/packages/phil/listings)) — Le noyau des annonces : critères, expiration, réponses, modération
- [`phil/matchmaking-bundle`](https://github.com/parler-haut-interagir-librement/matchmaking-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/matchmaking-bundle)) — Trouver des partenaires : critères, lieu approximatif ou en ligne, sécurité d'abord
- [`phil/tasks-bundle`](https://github.com/parler-haut-interagir-librement/tasks-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/tasks-bundle)) — Des tâches et des tableaux kanban d'équipe
- [`phil/collab-whiteboard`](https://github.com/parler-haut-interagir-librement/collab-whiteboard) · ✅ publié ([Packagist](https://packagist.org/packages/phil/collab-whiteboard)) — Un tableau blanc partagé en temps réel
- [`phil/mind-map`](https://github.com/parler-haut-interagir-librement/mind-map) · ✅ publié ([Packagist](https://packagist.org/packages/phil/mind-map)) — Une carte mentale partagée
- [`phil/secret-santa`](https://github.com/parler-haut-interagir-librement/secret-santa) · ✅ publié ([Packagist](https://packagist.org/packages/phil/secret-santa)) — L'échange de cadeaux tiré au sort
- [`phil/ownership-transfer`](https://github.com/parler-haut-interagir-librement/ownership-transfer) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ownership-transfer)) — Transférer la propriété d'un contenu ou d'un groupe à un autre membre
- [`phil/membership-bundle`](https://github.com/parler-haut-interagir-librement/membership-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/membership-bundle)) — L'adhésion à une organisation : cotisation, carte de membre, renouvellement
- [`phil/spaces`](https://github.com/parler-haut-interagir-librement/spaces) · ✅ publié ([Packagist](https://packagist.org/packages/phil/spaces)) — Un registre des modules qu'active un groupe ou une organisation
- [`phil/ranking`](https://github.com/parler-haut-interagir-librement/ranking) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ranking)) — Les tris populaire, actif, controversé et meilleur, partagés par le forum, les idées et les questions
- [`phil/reputation`](https://github.com/parler-haut-interagir-librement/reputation) · ✅ publié ([Packagist](https://packagist.org/packages/phil/reputation)) — La réputation issue des votes des pairs, avec un plafond quotidien et sans vote négatif
- [`phil/community-notes`](https://github.com/parler-haut-interagir-librement/community-notes) · ✅ publié ([Packagist](https://packagist.org/packages/phil/community-notes)) — Des notes communautaires publiées selon une règle d'accord croisé explicable
- [`phil/user-blocks`](https://github.com/parler-haut-interagir-librement/user-blocks) · ✅ publié ([Packagist](https://packagist.org/packages/phil/user-blocks)) — Ignorer ou mettre en sourdine un membre, un groupe, un domaine ou des mots-clés
- [`phil/watched-words`](https://github.com/parler-haut-interagir-librement/watched-words) · ✅ publié ([Packagist](https://packagist.org/packages/phil/watched-words)) — Des mots surveillés qui bloquent, retiennent, signalent, remplacent ou étiquettent
- [`phil/incident-mode`](https://github.com/parler-haut-interagir-librement/incident-mode) · ✅ publié ([Packagist](https://packagist.org/packages/phil/incident-mode)) — Un mode d'incident autonome : préréglages, durée obligatoire, levée automatique
- [`phil/elections-bundle`](https://github.com/parler-haut-interagir-librement/elections-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/elections-bundle)) — Les élections de modérateurs par vote unique transférable
- [`phil/milestones`](https://github.com/parler-haut-interagir-librement/milestones) · ✅ publié ([Packagist](https://packagist.org/packages/phil/milestones)) — Des jalons sur un compteur et le seuil de production d'un article
- [`phil/milestones-bundle`](https://github.com/parler-haut-interagir-librement/milestones-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/milestones-bundle)) — Les jalons dans Symfony : compteurs reliés aux événements du site, progression dans Twig
- [`phil/habits`](https://github.com/parler-haut-interagir-librement/habits) · ✅ publié ([Packagist](https://packagist.org/packages/phil/habits)) — Un suivi d'habitudes avec séries et score de force lissé
- [`phil/trust-levels-bundle`](https://github.com/parler-haut-interagir-librement/trust-levels-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/trust-levels-bundle)) — Les niveaux de confiance dans Symfony : des droits ouverts à mesure que les membres gagnent la confiance, contenus masqués et pseudonymes modérés
- [`phil/ownership-transfer-bundle`](https://github.com/parler-haut-interagir-librement/ownership-transfer-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ownership-transfer-bundle)) — Confier pages, cours et groupes à d'autres membres dans Symfony : des offres derrière une connexion récente, des pages pour accepter ou refuser, les transferts dans Doctrine, les offres expirées à l'horaire
- [`phil/expense-split`](https://github.com/parler-haut-interagir-librement/expense-split) · ✅ publié ([Packagist](https://packagist.org/packages/phil/expense-split)) — Le partage des dépenses d'un groupe
- `phil/classifieds-bundle` · 🧪 en incubation — Des petites annonces entre membres, sans paiement
- `phil/job-board-bundle` · 🧪 en incubation — Les offres d'emploi et de contrat d'une communauté
- `phil/roadmap-bundle` · 🧪 en incubation — Une feuille de route publique et ses votes
- `phil/family-tree` · 🧪 en incubation — Un arbre généalogique
- `phil/assembly-bundle` · 🧪 en incubation — Les assemblées : convocation, propositions, votes, procès-verbal
- `phil/budget-transparency` · 🧪 en incubation — Le budget d'une organisation publié et expliqué
- `phil/sponsors-bundle` · 🧪 en incubation — Les commanditaires et leurs niveaux
- `phil/press-kit-bundle` · 🧪 en incubation — Une trousse de presse : logos, photos, biographies, communiqués
- `phil/watch-party` · 🧪 en incubation — Écouter ou regarder ensemble, synchronisés, avec un clavardage modéré
- `phil/user-blocks-bundle` · 🧪 en incubation — Les blocages entre membres et filtres de mots-clés dans Symfony : gardés dans Doctrine, effacés avec le compte
- `phil/user-lists-bundle` · 🧪 en incubation — phil/user-lists dans Symfony : les listes de membres gardées dans votre base par Doctrine DBAL, bornes tenues sous verrou, membres bloqués tenus à l'écart, effacées avec le compte
- `phil/secret-santa-bundle` · 🧪 en incubation — L'échange de cadeaux dans Symfony : tirages scellés au repos, et une personne organisatrice qui ne voit jamais les paires

</details>

<details>
<summary><b>Apprentissage et attestations</b> — ✅ 16</summary>

- [`phil/open-badges`](https://github.com/parler-haut-interagir-librement/open-badges) · ✅ publié ([Packagist](https://packagist.org/packages/phil/open-badges)) — Émettre, signer, vérifier, cuire et révoquer des justificatifs Open Badges 3.0
- [`phil/open-badges-bundle`](https://github.com/parler-haut-interagir-librement/open-badges-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/open-badges-bundle)) — Profil de l'émetteur, clé publique et page de vérification des Open Badges
- [`phil/certificates-bundle`](https://github.com/parler-haut-interagir-librement/certificates-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/certificates-bundle)) — Des certificats vérifiables : critères, PDF à code QR, registre public
- [`phil/courses-bundle`](https://github.com/parler-haut-interagir-librement/courses-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/courses-bundle)) — Des cours en ligne : modules, leçons, progression
- [`phil/mentoring-bundle`](https://github.com/parler-haut-interagir-librement/mentoring-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/mentoring-bundle)) — Le mentorat : jumelage, séances, suivi
- [`phil/assessment`](https://github.com/parler-haut-interagir-librement/assessment) · ✅ publié ([Packagist](https://packagist.org/packages/phil/assessment)) — L'évaluation : types de questions, notation selon la certitude, banque de questions versionnée
- [`phil/assessment-bundle`](https://github.com/parler-haut-interagir-librement/assessment-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/assessment-bundle)) — L'évaluation dans Symfony : écrans de questionnaire, tentatives et administration de la banque de questions
- [`phil/competencies`](https://github.com/parler-haut-interagir-librement/competencies) · ✅ publié ([Packagist](https://packagist.org/packages/phil/competencies)) — Référentiels de compétences, plans d'apprentissage et alignements Open Badges
- [`phil/peer-review`](https://github.com/parler-haut-interagir-librement/peer-review) · ✅ publié ([Packagist](https://packagist.org/packages/phil/peer-review)) — L'évaluation par les pairs en phases, avec une double note et un étalonnage facultatif des correcteurs
- [`phil/proposal-review`](https://github.com/parler-haut-interagir-librement/proposal-review) · ✅ publié ([Packagist](https://packagist.org/packages/phil/proposal-review)) — Un seul moteur d'évaluation par jury pour appels, cours et concours, avec vote par paires
- [`phil/spaced-repetition`](https://github.com/parler-haut-interagir-librement/spaced-repetition) · ✅ publié ([Packagist](https://packagist.org/packages/phil/spaced-repetition)) — La répétition espacée générique : l'algorithme FSRS, les cartes et les révisions
- [`phil/lti-bundle`](https://github.com/parler-haut-interagir-librement/lti-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/lti-bundle)) — LTI 1.3 dans Symfony : un outil, une plateforme, ou les deux, d'une seule configuration
- [`phil/lti`](https://github.com/parler-haut-interagir-librement/lti) · ✅ publié ([Packagist](https://packagist.org/packages/phil/lti)) — LTI 1.3 en PHP simple, des deux côtés : un outil que les plateformes lancent, et une plateforme qui lance des outils
- [`phil/elearning-packages`](https://github.com/parler-haut-interagir-librement/elearning-packages) · ✅ publié ([Packagist](https://packagist.org/packages/phil/elearning-packages)) — Les paquets SCORM 1.2, SCORM 2004 et cmi5 lus sans danger, sans plateforme d'apprentissage
- [`phil/virtual-classroom`](https://github.com/parler-haut-interagir-librement/virtual-classroom) · ✅ publié ([Packagist](https://packagist.org/packages/phil/virtual-classroom)) — Des classes en ligne en direct derrière un seul port : salles BigBlueButton et Jitsi, liens de participation, présences
- [`phil/virtual-classroom-bundle`](https://github.com/parler-haut-interagir-librement/virtual-classroom-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/virtual-classroom-bundle)) — Les classes en direct dans Symfony : liens de participation par rôle, présences par webhooks signés, achèvement des cours

</details>

<details>
<summary><b>Notifications, courriel et messagerie</b> — ✅ 16</summary>

- [`phil/instant-messenger`](https://github.com/parler-haut-interagir-librement/instant-messenger) · ✅ publié ([Packagist](https://packagist.org/packages/phil/instant-messenger)) — Les identifiants de messagerie par service : WhatsApp, Telegram, Signal, Matrix et d'autres
- [`phil/instant-messenger-bundle`](https://github.com/parler-haut-interagir-librement/instant-messenger-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/instant-messenger-bundle)) — Un champ d'identifiant de messagerie, une contrainte et des filtres Twig
- [`phil/notifications-bundle`](https://github.com/parler-haut-interagir-librement/notifications-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/notifications-bundle)) — Toasts, centre de notifications, résumés par courriel, Web Push, Discord ou Slack
- [`phil/newsletter-bundle`](https://github.com/parler-haut-interagir-librement/newsletter-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/newsletter-bundle)) — L'infolettre : listes, double inscription, gabarits, envoi par Symfony Mailer
- [`phil/newsletter-archive-bundle`](https://github.com/parler-haut-interagir-librement/newsletter-archive-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/newsletter-archive-bundle)) — L'archive publique des infolettres envoyées
- [`phil/bounce-parser`](https://github.com/parler-haut-interagir-librement/bounce-parser) · ✅ publié ([Packagist](https://packagist.org/packages/phil/bounce-parser)) — Lire les rebonds DSN et ARF et les réponses automatiques
- [`phil/email-address`](https://github.com/parler-haut-interagir-librement/email-address) · ✅ publié ([Packagist](https://packagist.org/packages/phil/email-address)) — Les adresses courriel qu'un serveur peut livrer, avec la correction des fautes comme gmial.com
- [`phil/email-templates-bundle`](https://github.com/parler-haut-interagir-librement/email-templates-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/email-templates-bundle)) — Des gabarits de courriel partagés entre plusieurs sites, à blocs conditionnels
- [`phil/email-preview`](https://github.com/parler-haut-interagir-librement/email-preview) · ✅ publié ([Packagist](https://packagist.org/packages/phil/email-preview)) — L'aperçu des gabarits de courriel
- [`phil/mail-auth-check`](https://github.com/parler-haut-interagir-librement/mail-auth-check) · ✅ publié ([Packagist](https://packagist.org/packages/phil/mail-auth-check)) — Tester SPF, DKIM et DMARC d'un domaine d'envoi
- [`phil/inbound-mail-bundle`](https://github.com/parler-haut-interagir-librement/inbound-mail-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/inbound-mail-bundle)) — Le courrier entrant, analysé et routé
- [`phil/sms-bundle`](https://github.com/parler-haut-interagir-librement/sms-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/sms-bundle)) — Envoyer et recevoir des SMS sur Symfony Notifier
- [`phil/audience-segments`](https://github.com/parler-haut-interagir-librement/audience-segments) · ✅ publié ([Packagist](https://packagist.org/packages/phil/audience-segments)) — Des segments d'audience définis par des règles, pour l'infolettre et les notifications
- [`phil/live-chat`](https://github.com/parler-haut-interagir-librement/live-chat) · ✅ publié ([Packagist](https://packagist.org/packages/phil/live-chat)) — Le clavardage en direct avec un visiteur
- [`phil/mime-reader`](https://github.com/parler-haut-interagir-librement/mime-reader) · ✅ publié ([Packagist](https://packagist.org/packages/phil/mime-reader)) — La lecture des courriels MIME, partagée par l'analyse des rebonds et le courriel entrant
- [`phil/email-address-bundle`](https://github.com/parler-haut-interagir-librement/email-address-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/email-address-bundle)) — Les adresses courriel dans Symfony : une contrainte, des règles de rebond et la lecture IMAP

</details>

<details>
<summary><b>Événements, calendrier et réservation</b> — ✅ 25 · 🧪 12</summary>

- [`phil/calendar-bundle`](https://github.com/parler-haut-interagir-librement/calendar-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/calendar-bundle)) — Des événements, répétés ou non, en mois, semaine, jour, liste ou affiches
- [`phil/convention-bundle`](https://github.com/parler-haut-interagir-librement/convention-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/convention-bundle)) — Le programme d'une convention : tables, places, inscriptions, lieux et salles
- [`phil/reservation`](https://github.com/parler-haut-interagir-librement/reservation) · ✅ publié ([Packagist](https://packagist.org/packages/phil/reservation)) — Le noyau de réservation : ressources, créneaux, règles, conflits et rappels
- [`phil/reservation-bundle`](https://github.com/parler-haut-interagir-librement/reservation-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/reservation-bundle)) — Les réservations dans Symfony : ressources, plages, conflits et rappels
- [`phil/scheduling-poll-bundle`](https://github.com/parler-haut-interagir-librement/scheduling-poll-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/scheduling-poll-bundle)) — Le sondage de disponibilités, répondu par lien sans compte
- [`phil/checkin-bundle`](https://github.com/parler-haut-interagir-librement/checkin-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/checkin-bundle)) — L'accueil d'un événement dans Symfony, qui continue hors ligne
- [`phil/checkin`](https://github.com/parler-haut-interagir-librement/checkin) · ✅ publié ([Packagist](https://packagist.org/packages/phil/checkin)) — Un code lu à une porte, décidé aussitôt, noté une fois, en ligne ou hors ligne
- [`phil/qr-attendance`](https://github.com/parler-haut-interagir-librement/qr-attendance) · ✅ publié ([Packagist](https://packagist.org/packages/phil/qr-attendance)) — La présence lue au code QR
- [`phil/waitlist-bundle`](https://github.com/parler-haut-interagir-librement/waitlist-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/waitlist-bundle)) — Les listes d'attente et la libération des places
- [`phil/workshops-bundle`](https://github.com/parler-haut-interagir-librement/workshops-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/workshops-bundle)) — Des ateliers : sessions, places, inscriptions
- [`phil/lodging-bundle`](https://github.com/parler-haut-interagir-librement/lodging-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/lodging-bundle)) — L'hébergement d'un événement : chambres, lits, attributions
- [`phil/meal-planning`](https://github.com/parler-haut-interagir-librement/meal-planning) · ✅ publié ([Packagist](https://packagist.org/packages/phil/meal-planning)) — Les repas d'un événement : menus, allergies, quantités
- [`phil/event-weather`](https://github.com/parler-haut-interagir-librement/event-weather) · ✅ publié ([Packagist](https://packagist.org/packages/phil/event-weather)) — Les prévisions météo d'un événement en plein air
- [`phil/participant-safety-info`](https://github.com/parler-haut-interagir-librement/participant-safety-info) · ✅ publié ([Packagist](https://packagist.org/packages/phil/participant-safety-info)) — Les renseignements de sécurité des participants, chiffrés, lus par les seuls responsables
- [`phil/press-accreditation`](https://github.com/parler-haut-interagir-librement/press-accreditation) · ✅ publié ([Packagist](https://packagist.org/packages/phil/press-accreditation)) — L'accréditation des médias à un événement
- [`phil/digital-signage`](https://github.com/parler-haut-interagir-librement/digital-signage) · ✅ publié ([Packagist](https://packagist.org/packages/phil/digital-signage)) — L'affichage dynamique : horaire et annonces sur des écrans
- [`phil/virtual-queue`](https://github.com/parler-haut-interagir-librement/virtual-queue) · ✅ publié ([Packagist](https://packagist.org/packages/phil/virtual-queue)) — La file d'attente virtuelle d'un kiosque ou d'une activité
- [`phil/qr-menu`](https://github.com/parler-haut-interagir-librement/qr-menu) · ✅ publié ([Packagist](https://packagist.org/packages/phil/qr-menu)) — Un menu consultable par code QR
- [`phil/calendar-sync`](https://github.com/parler-haut-interagir-librement/calendar-sync) · ✅ publié ([Packagist](https://packagist.org/packages/phil/calendar-sync)) — La synchronisation des calendriers externes : plages occupées lues dans ICS, CalDAV, Google et Microsoft, événements écrits chez eux
- [`phil/shifts`](https://github.com/parler-haut-interagir-librement/shifts) · ✅ publié ([Packagist](https://packagist.org/packages/phil/shifts)) — Les quarts de bénévolat, trois modes d'affectation, un tableau d'échanges et une réserve
- [`phil/shifts-bundle`](https://github.com/parler-haut-interagir-librement/shifts-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/shifts-bundle)) — Les quarts de bénévolat dans Symfony : inscription, tableau d'échanges, écrans de coordination
- [`phil/assignment`](https://github.com/parler-haut-interagir-librement/assignment) · ✅ publié ([Packagist](https://packagist.org/packages/phil/assignment)) — L'affectation par préférences classées : tours de choix classés, puis optimisation globale
- [`phil/stockroom`](https://github.com/parler-haut-interagir-librement/stockroom) · ✅ publié ([Packagist](https://packagist.org/packages/phil/stockroom)) — Un magasin d'accessoires : contenants imbriqués, chaque mouvement noté, listes de chargement vérifiées au retour
- [`phil/stockroom-bundle`](https://github.com/parler-haut-interagir-librement/stockroom-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/stockroom-bundle)) — Le magasin de phil/stockroom gardé en base, ses mouvements verrouillés
- [`phil/calendar-import`](https://github.com/parler-haut-interagir-librement/calendar-import) · ✅ publié ([Packagist](https://packagist.org/packages/phil/calendar-import)) — Un calendrier tenu à jour depuis des flux iCalendar externes, le dernier bon état gardé quand un flux échoue
- `phil/booking-bundle` · 🧪 en incubation — La prise de rendez-vous sur le noyau de réservation
- `phil/shared-timer-bundle` · 🧪 en incubation — Une minuterie partagée par Mercure, enchaînée, avec télécommande
- `phil/carpool-bundle` · 🧪 en incubation — Le covoiturage vers un événement
- `phil/equipment-rental` · 🧪 en incubation — La location de matériel sur le noyau de réservation
- `phil/lost-and-found` · 🧪 en incubation — Les objets perdus et trouvés d'un événement
- `phil/schedule-app` · 🧪 en incubation — Le programme d'un événement en application installable hors ligne, avec horaire personnel
- `phil/calendar-activitypub` · 🧪 en incubation — Les événements du calendrier fédérés par ActivityPub
- `phil/availability` · 🧪 en incubation — Les absences avec transfert, les exceptions de dates et les fériés importés d'ICS
- `phil/reservation-teams` · 🧪 en incubation — Les réservations collectives : tourniquet pondéré, groupes et réaffectation
- `phil/call-for-papers-bundle` · 🧪 en incubation — Un appel de propositions : échéances par type de séance, coprésentateurs, cycle d'évaluation
- `phil/speakers-bundle` · 🧪 en incubation — Les présentateurs sans compte requis, leur profil réutilisé d'un événement à l'autre
- `phil/signup-rounds` · 🧪 en incubation — Des groupes d'inscription avec capacités, et des choix classés traités par tours

</details>

<details>
<summary><b>Commerce</b> — ✅ 43 · 🧪 11</summary>

- [`phil/expense-split`](https://github.com/parler-haut-interagir-librement/expense-split) · ✅ publié ([Packagist](https://packagist.org/packages/phil/expense-split)) — Le partage des dépenses d'un groupe
- [`phil/money`](https://github.com/parler-haut-interagir-librement/money) · ✅ publié ([Packagist](https://packagist.org/packages/phil/money)) — Des montants en entiers exacts dans une devise connue, sans aucun nombre flottant
- [`phil/money-bundle`](https://github.com/parler-haut-interagir-librement/money-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/money-bundle)) — L'argent dans les formulaires, la validation, Twig et Doctrine de Symfony, sans flottants
- [`phil/tax`](https://github.com/parler-haut-interagir-librement/tax) · ✅ publié ([Packagist](https://packagist.org/packages/phil/tax)) — Plusieurs taxes sur une vente, détaillées au cent
- [`phil/commerce-bundle`](https://github.com/parler-haut-interagir-librement/commerce-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-bundle)) — Commandes, prix, taxes, paiements et reçus pour une boutique Symfony, avec des modules par-dessus
- [`phil/commerce-catalog-bundle`](https://github.com/parler-haut-interagir-librement/commerce-catalog-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-catalog-bundle)) — Produits, listes de prix et promotions
- [`phil/commerce-logistics-bundle`](https://github.com/parler-haut-interagir-librement/commerce-logistics-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-logistics-bundle)) — Stock par emplacement, réservations, colis et modes de livraison par zone
- [`phil/commerce-pos-bundle`](https://github.com/parler-haut-interagir-librement/commerce-pos-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-pos-bundle)) — Une caisse pour la vente au comptoir : tiroirs, quarts, comptes de caisse, mises de côté, ventes hors ligne
- [`phil/commerce-returns-bundle`](https://github.com/parler-haut-interagir-librement/commerce-returns-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-returns-bundle)) — Les retours, de l'autorisation au remboursement, au crédit ou à l'échange, ligne par ligne
- [`phil/commerce-stored-value-bundle`](https://github.com/parler-haut-interagir-librement/commerce-stored-value-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-stored-value-bundle)) — Cartes-cadeaux numériques et crédit en boutique, dépensés comme paiements d'une commande
- [`phil/commerce-subscription-bundle`](https://github.com/parler-haut-interagir-librement/commerce-subscription-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-subscription-bundle)) — Offres récurrentes par paliers : essais, renouvellement, relances et fonctions débloquées
- [`phil/commerce-syndication-bundle`](https://github.com/parler-haut-interagir-librement/commerce-syndication-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-syndication-bundle)) — Revendre les produits d'une autre boutique, commandes transmises au fournisseur qui expédie
- [`phil/commerce-wholesale-bundle`](https://github.com/parler-haut-interagir-librement/commerce-wholesale-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-wholesale-bundle)) — Groupes de clients à prix et minimums propres, ventes à crédit à terme net
- [`phil/commerce-product-template`](https://github.com/parler-haut-interagir-librement/commerce-product-template) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-product-template)) — Des gabarits de produit qui génèrent combinaisons, SKU, maquettes et bons de production
- [`phil/commerce-product-template-bundle`](https://github.com/parler-haut-interagir-librement/commerce-product-template-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-product-template-bundle)) — Les gabarits de produit dans le catalogue et l'administration
- [`phil/coupons-bundle`](https://github.com/parler-haut-interagir-librement/coupons-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/coupons-bundle)) — Des codes promotionnels utilisables sans le catalogue : dons, billets, adhésions
- [`phil/digital-downloads`](https://github.com/parler-haut-interagir-librement/digital-downloads) · ✅ publié ([Packagist](https://packagist.org/packages/phil/digital-downloads)) — Vendre et livrer des fichiers numériques
- [`phil/product-bundles`](https://github.com/parler-haut-interagir-librement/product-bundles) · ✅ publié ([Packagist](https://packagist.org/packages/phil/product-bundles)) — Les ensembles de produits vendus ensemble
- [`phil/preorders-bundle`](https://github.com/parler-haut-interagir-librement/preorders-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/preorders-bundle)) — Les précommandes, facturées à la sortie
- [`phil/receipt-email`](https://github.com/parler-haut-interagir-librement/receipt-email) · ✅ publié ([Packagist](https://packagist.org/packages/phil/receipt-email)) — Le reçu d'un paiement et le reçu fiscal d'un don par courriel
- [`phil/invoicing-bundle`](https://github.com/parler-haut-interagir-librement/invoicing-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/invoicing-bundle)) — Des factures et leurs paiements
- [`phil/abandoned-cart-bundle`](https://github.com/parler-haut-interagir-librement/abandoned-cart-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/abandoned-cart-bundle)) — Une seule relance de panier abandonné, envoyée seulement avec le consentement exprès du client
- [`phil/inventory-alerts`](https://github.com/parler-haut-interagir-librement/inventory-alerts) · ✅ publié ([Packagist](https://packagist.org/packages/phil/inventory-alerts)) — Les alertes de stock bas et de retour en stock
- [`phil/local-pickup`](https://github.com/parler-haut-interagir-librement/local-pickup) · ✅ publié ([Packagist](https://packagist.org/packages/phil/local-pickup)) — Le ramassage d'une commande en magasin ou au kiosque d'une convention
- [`phil/trade-in-bundle`](https://github.com/parler-haut-interagir-librement/trade-in-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/trade-in-bundle)) — La reprise d'articles usagés contre un crédit
- [`phil/product-feeds`](https://github.com/parler-haut-interagir-librement/product-feeds) · ✅ publié ([Packagist](https://packagist.org/packages/phil/product-feeds)) — Le catalogue en flux pour les comparateurs et places de marché
- [`phil/currency-display`](https://github.com/parler-haut-interagir-librement/currency-display) · ✅ publié ([Packagist](https://packagist.org/packages/phil/currency-display)) — Un prix affiché dans la devise du visiteur
- [`phil/licensing-bundle`](https://github.com/parler-haut-interagir-librement/licensing-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/licensing-bundle)) — Les licences d'une œuvre ou d'un produit numérique
- [`phil/contracts-bundle`](https://github.com/parler-haut-interagir-librement/contracts-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/contracts-bundle)) — Des contrats générés, envoyés et suivis
- [`phil/commerce-promotions-bundle`](https://github.com/parler-haut-interagir-librement/commerce-promotions-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-promotions-bundle)) — Les promotions automatiques : achetez X obtenez Y, livraison gratuite, limites d'usage
- [`phil/commerce-quick-order-bundle`](https://github.com/parler-haut-interagir-librement/commerce-quick-order-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-quick-order-bundle)) — La commande rapide par UGS ou code-barres, lignes collées, nouvelles commandes et listes partagées
- [`phil/barcode`](https://github.com/parler-haut-interagir-librement/barcode) · ✅ publié ([Packagist](https://packagist.org/packages/phil/barcode)) — Les codes-barres EAN, UPC, ISBN, Code 128 et GS1
- [`phil/barcode-bundle`](https://github.com/parler-haut-interagir-librement/barcode-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/barcode-bundle)) — Les codes-barres dans Symfony : rendu Twig, validation, saisie par lecteur
- [`phil/benefit-deliverables`](https://github.com/parler-haut-interagir-librement/benefit-deliverables) · ✅ publié ([Packagist](https://packagist.org/packages/phil/benefit-deliverables)) — Les avantages dus à chaque membre, en liste de contrôle par période
- [`phil/external-entitlements`](https://github.com/parler-haut-interagir-librement/external-entitlements) · ✅ publié ([Packagist](https://packagist.org/packages/phil/external-entitlements)) — Des droits datés accordés par des plateformes externes de soutien
- [`phil/pricing`](https://github.com/parler-haut-interagir-librement/pricing) · ✅ publié ([Packagist](https://packagist.org/packages/phil/pricing)) — Les prix à partir du coût sans erreurs de virgule flottante : marge, majoration, rabais en cascade et terminaisons de prix
- [`phil/commerce-consignment-bundle`](https://github.com/parler-haut-interagir-librement/commerce-consignment-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-consignment-bundle)) — Le stock possédé et le stock en consignation côte à côte sur une même UGS, avec la marge ou la commission de chaque vente
- [`phil/commerce-reports-bundle`](https://github.com/parler-haut-interagir-librement/commerce-reports-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-reports-bundle)) — Les ventes par produit, catégorie, canal, emplacement et caissier, l'écoulement et le stock dormant
- [`phil/commerce-storefront-bundle`](https://github.com/parler-haut-interagir-librement/commerce-storefront-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-storefront-bundle)) — Les pages d'une boutique prêtes à servir : liste et page des produits, panier, paiement et commandes du client
- [`phil/commerce-stripe-bundle`](https://github.com/parler-haut-interagir-librement/commerce-stripe-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-stripe-bundle)) — Les paiements par carte en ligne et sur les lecteurs Stripe Terminal, avec webhooks signés
- [`phil/accounting-export-bundle`](https://github.com/parler-haut-interagir-librement/accounting-export-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/accounting-export-bundle)) — Les ventes et les paiements de la boutique en écritures comptables : une écriture équilibrée par versement du processeur, en CSV, Beancount ou Ledger
- [`phil/digital-downloads-bundle`](https://github.com/parler-haut-interagir-librement/digital-downloads-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/digital-downloads-bundle)) — phil/digital-downloads dans Symfony : les achats accordés au paiement, retirés au remboursement
- [`phil/commerce-paypal-bundle`](https://github.com/parler-haut-interagir-librement/commerce-paypal-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/commerce-paypal-bundle)) — Recevoir les paiements PayPal en ligne, saisis tout de suite ou plus tard, remboursés, avec des webhooks que PayPal vérifie : l'adaptateur PayPal de phil/commerce-bundle.
- `phil/donations-bundle` · 🧪 en incubation — Les dons ponctuels ou mensuels
- `phil/accounting-export` · 🧪 en incubation — L'export des ventes et paiements vers la comptabilité
- `phil/affiliates-bundle` · 🧪 en incubation — L'affiliation : liens, commissions, versements
- `phil/auctions` · 🧪 en incubation — Les enchères : mises, prix de réserve, fin, paiement
- `phil/shoppable-images` · 🧪 en incubation — Une image dont chaque objet mène à sa fiche produit
- `phil/crm-lite` · 🧪 en incubation — Un carnet de clients et l'historique des échanges
- `phil/commerce-payment-plans-bundle` · 🧪 en incubation — Les paiements échelonnés avec délai de grâce ; rien n'est expédié avant le dernier paiement
- `phil/commerce-embed` · 🧪 en incubation — Un bouton d'achat et un widget à intégrer dans une autre page
- `phil/commerce-carrier-canada-post-bundle` · 🧪 en incubation — Les tarifs, étiquettes, remboursements, annulations et suivis de Postes Canada pour la logistique de la boutique
- `phil/commerce-carrier-chit-chats-bundle` · 🧪 en incubation — Les tarifs, étiquettes et remboursements de Chit Chats pour la logistique de la boutique
- `phil/commerce-carrier-shiptime-bundle` · 🧪 en incubation — Tarifs, étiquettes, cueillettes, douanes et suivi par ShipTime, avec n'importe lequel de ses transporteurs, pour la logistique de la boutique

</details>

<details>
<summary><b>Lieux, contacts et répertoires</b> — ✅ 15 · 🧪 1</summary>

- [`phil/address`](https://github.com/parler-haut-interagir-librement/address) · ✅ publié ([Packagist](https://packagist.org/packages/phil/address)) — Des adresses postales vérifiées et écrites comme chaque pays les écrit
- [`phil/address-bundle`](https://github.com/parler-haut-interagir-librement/address-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/address-bundle)) — Un formulaire d'adresse dont les champs suivent le pays choisi
- [`phil/phone`](https://github.com/parler-haut-interagir-librement/phone) · ✅ publié ([Packagist](https://packagist.org/packages/phil/phone)) — Des numéros de téléphone lus comme on les tape, vérifiés selon le plan de leur pays, et formatés
- [`phil/phone-bundle`](https://github.com/parler-haut-interagir-librement/phone-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/phone-bundle)) — Un champ de téléphone, une contrainte, un type de colonne et des filtres Twig
- [`phil/contact`](https://github.com/parler-haut-interagir-librement/contact) · ✅ publié ([Packagist](https://packagist.org/packages/phil/contact)) — Fiches de contact de personnes et d'organisations, en vCard ou JSON-LD
- [`phil/contact-bundle`](https://github.com/parler-haut-interagir-librement/contact-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/contact-bundle)) — Un formulaire de fiche de contact, une colonne JSON et le téléchargement en vCard
- [`phil/contact-form-bundle`](https://github.com/parler-haut-interagir-librement/contact-form-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/contact-form-bundle)) — Une page « écrivez-nous », protégée du pourriel sans CAPTCHA
- [`phil/geo`](https://github.com/parler-haut-interagir-librement/geo) · ✅ publié ([Packagist](https://packagist.org/packages/phil/geo)) — Coordonnées, distances et boîtes englobantes en valeurs, géocodage par le fournisseur choisi
- [`phil/geo-bundle`](https://github.com/parler-haut-interagir-librement/geo-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/geo-bundle)) — Coordonnées gardées, distances dans Twig, géocodeurs et listes du plus proche au plus loin
- [`phil/opening-hours`](https://github.com/parler-haut-interagir-librement/opening-hours) · ✅ publié ([Packagist](https://packagist.org/packages/phil/opening-hours)) — Les heures d'ouverture d'un lieu, et s'il est ouvert en ce moment
- [`phil/opening-hours-bundle`](https://github.com/parler-haut-interagir-librement/opening-hours-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/opening-hours-bundle)) — Un formulaire d'heures d'ouverture, une colonne JSON et les heures localisées dans Twig
- [`phil/directory-bundle`](https://github.com/parler-haut-interagir-librement/directory-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/directory-bundle)) — Un répertoire de fiches que les membres écrivent et l'administration publie
- [`phil/map-bundle`](https://github.com/parler-haut-interagir-librement/map-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/map-bundle)) — Des cartes Leaflet en Stimulus, sur des tuiles sans pistage
- [`phil/contact-sync`](https://github.com/parler-haut-interagir-librement/contact-sync) · ✅ publié ([Packagist](https://packagist.org/packages/phil/contact-sync)) — La synchronisation des contacts par CardDAV
- [`phil/library-bundle`](https://github.com/parler-haut-interagir-librement/library-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/library-bundle)) — Une ludothèque ou une bibliothèque : catalogue, prêts, retours
- `phil/portfolio-bundle` · 🧪 en incubation — Un portfolio, une fiche par projet

</details>

<details>
<summary><b>Exploitation et administration</b> — ✅ 21 · 🧪 2</summary>

- [`phil/migration`](https://github.com/parler-haut-interagir-librement/migration) · ✅ publié ([Packagist](https://packagist.org/packages/phil/migration)) — Notes de version et nouvelles que les migrations Doctrine envoient au clavardage
- [`phil/migration-bundle`](https://github.com/parler-haut-interagir-librement/migration-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/migration-bundle)) — Chaque passage des migrations annoncé une fois sur vos canaux de clavardage
- [`phil/sites-console-bundle`](https://github.com/parler-haut-interagir-librement/sites-console-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/sites-console-bundle)) — Gérer plusieurs sites : versions, santé, configuration commune, comptes d'administration
- [`phil/backup-bundle`](https://github.com/parler-haut-interagir-librement/backup-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/backup-bundle)) — Sauvegarde et restauration protégée : base, médias, chiffrement, rotation
- [`phil/backup`](https://github.com/parler-haut-interagir-librement/backup) · ✅ publié ([Packagist](https://packagist.org/packages/phil/backup)) — Sauvegarder une base et ses médias, chiffrés et en rotation, et prouver qu'ils se restaurent
- [`phil/monitoring-bundle`](https://github.com/parler-haut-interagir-librement/monitoring-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/monitoring-bundle)) — Points de santé, mode maintenance, disponibilité, tâches planifiées et files
- [`phil/error-tracking`](https://github.com/parler-haut-interagir-librement/error-tracking) · ✅ publié ([Packagist](https://packagist.org/packages/phil/error-tracking)) — Le suivi des erreurs chez soi, données personnelles retirées avant toute écriture
- [`phil/error-tracking-bundle`](https://github.com/parler-haut-interagir-librement/error-tracking-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/error-tracking-bundle)) — Le suivi des erreurs dans Symfony : groupes, régressions par version, alertes par une file
- [`phil/status-page-bundle`](https://github.com/parler-haut-interagir-librement/status-page-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/status-page-bundle)) — Une page d'état en HTML, JSON et Atom sans script, son instantané poussé hors de l'infrastructure surveillée
- [`phil/broken-flow-alerts`](https://github.com/parler-haut-interagir-librement/broken-flow-alerts) · ✅ publié ([Packagist](https://packagist.org/packages/phil/broken-flow-alerts)) — L'alerte quand un parcours cesse d'aboutir
- [`phil/reporting-bundle`](https://github.com/parler-haut-interagir-librement/reporting-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/reporting-bundle)) — Tableaux de bord en composants Twig, graphiques accessibles, rapports planifiés
- [`phil/bulk-actions`](https://github.com/parler-haut-interagir-librement/bulk-actions) · ✅ publié ([Packagist](https://packagist.org/packages/phil/bulk-actions)) — Les actions en lot dans une administration
- [`phil/admin-notes`](https://github.com/parler-haut-interagir-librement/admin-notes) · ✅ publié ([Packagist](https://packagist.org/packages/phil/admin-notes)) — Les notes internes de l'administration sur une fiche
- [`phil/settings-bundle`](https://github.com/parler-haut-interagir-librement/settings-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/settings-bundle)) — Les réglages qu'un usager modifie lui-même
- [`phil/duplicate-detector`](https://github.com/parler-haut-interagir-librement/duplicate-detector) · ✅ publié ([Packagist](https://packagist.org/packages/phil/duplicate-detector)) — Détecter et fusionner les fiches en double
- [`phil/secrets-rotation`](https://github.com/parler-haut-interagir-librement/secrets-rotation) · ✅ publié ([Packagist](https://packagist.org/packages/phil/secrets-rotation)) — La rotation des secrets d'une application
- [`phil/helpdesk-bundle`](https://github.com/parler-haut-interagir-librement/helpdesk-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/helpdesk-bundle)) — Un service d'assistance : demandes, files, réponses types
- [`phil/automations`](https://github.com/parler-haut-interagir-librement/automations) · ✅ publié ([Packagist](https://packagist.org/packages/phil/automations)) — Un constructeur d'automatisations sans code : définitions JSON, délais, filtres, branches, reprises et compensation par Messenger
- [`phil/data-table-export`](https://github.com/parler-haut-interagir-librement/data-table-export) · ✅ publié ([Packagist](https://packagist.org/packages/phil/data-table-export)) — Des lignes écrites en CSV et en XLSX à mesure qu'elles sont lues, en mémoire bornée
- [`phil/expenses-bundle`](https://github.com/parler-haut-interagir-librement/expenses-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/expenses-bundle)) — Les notes de frais : politique affichée, personne n'approuve la sienne, reçus privés
- [`phil/bench`](https://github.com/parler-haut-interagir-librement/bench) · ✅ publié ([Packagist](https://packagist.org/packages/phil/bench)) — Les bancs d'essai du code PHP, écrits avec des attributs natifs et comparés à une référence
- `phil/dependency-report` · 🧪 en incubation — Les dépendances d'un paquet ou d'un site et leurs licences
- `phil/admin-notes-bundle` · 🧪 en incubation — phil/admin-notes dans Symfony : des notes gardées dans Doctrine, des pages pour les écrire et les épingler, une action Notes et un compteur dans EasyAdmin, chaque changement au journal d'audit

</details>

<details>
<summary><b>Intégrations et IA</b> — ✅ 3 · 🧪 4</summary>

- [`phil/ai-bundle`](https://github.com/parler-haut-interagir-librement/ai-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ai-bundle)) — Des tâches de modèle de langue qui proposent sans imposer, comptées au jeton, sans rien retenir
- [`phil/mcp-bundle`](https://github.com/parler-haut-interagir-librement/mcp-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/mcp-bundle)) — Un serveur MCP sur Symfony AI, dans les droits de l'usager, audité
- [`phil/chat-community`](https://github.com/parler-haut-interagir-librement/chat-community) · ✅ publié ([Packagist](https://packagist.org/packages/phil/chat-community)) — Relier une communauté à un service de clavardage : rôles liés, événements reproduits, annonces
- `phil/slack-interactions-bundle` · 🧪 en incubation — Les commandes et interactions Slack signées
- `phil/notion` · 🧪 en incubation — Lire et écrire une base Notion, le texte converti en UJO (Universal JSON Output)
- `phil/logseq` · 🧪 en incubation — Lire et écrire un graphe Logseq
- `phil/chat-interactions-bundle` · 🧪 en incubation — Les interactions signées d'un service de clavardage : signatures Ed25519, commandes, réponses différées

</details>

<details>
<summary><b>UX et interface</b> — ✅ 11 · 🧪 5</summary>

- [`phil/ux-bundle`](https://github.com/parler-haut-interagir-librement/ux-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ux-bundle)) — PHIL UX dans une application Symfony : le thème de formulaire PHIL UX sur chaque formulaire, et la feuille de style phil-ux dans AssetMapper
- [`phil/ux-css`](https://github.com/parler-haut-interagir-librement/ux-css) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ux-css)) — phil-ux, le cadre CSS : jetons OKLCH, thèmes clair et sombre, éléments sans classe, utilitaires de mise en page
- [`phil/ux-easyadmin-bundle`](https://github.com/parler-haut-interagir-librement/ux-easyadmin-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ux-easyadmin-bundle)) — L'administration EasyAdmin aux couleurs, coins et polices des jetons de phil-ux
- [`phil/ux-kit-bundle`](https://github.com/parler-haut-interagir-librement/ux-kit-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/ux-kit-bundle)) — Le kit PHIL UX pour le Toolkit de Symfony UX : les recettes du kit Shadcn et les siennes, habillées par phil-ux
- [`phil/forms-bundle`](https://github.com/parler-haut-interagir-librement/forms-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/forms-bundle)) — Des formulaires définis en base, leurs réponses gardées le temps nécessaire seulement
- [`phil/menu-bundle`](https://github.com/parler-haut-interagir-librement/menu-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/menu-bundle)) — Menus de navigation et fil d'Ariane, avec la page courante marquée
- [`phil/data-table-bundle`](https://github.com/parler-haut-interagir-librement/data-table-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/data-table-bundle)) — Des tableaux en Live Component : tri, filtres, édition en ligne, empilés sur mobile
- [`phil/forms-autosave-bundle`](https://github.com/parler-haut-interagir-librement/forms-autosave-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/forms-autosave-bundle)) — La saisie d'un formulaire gardée en cours de route
- [`phil/pwa-bundle`](https://github.com/parler-haut-interagir-librement/pwa-bundle) · ✅ publié ([Packagist](https://packagist.org/packages/phil/pwa-bundle)) — Des sites installables et lisibles hors ligne, sans Workbox : manifeste, service worker, page hors ligne
- [`phil/landing-pages`](https://github.com/parler-haut-interagir-librement/landing-pages) · ✅ publié ([Packagist](https://packagist.org/packages/phil/landing-pages)) — Des pages d'atterrissage composées par l'administration
- [`phil/announcement-bar`](https://github.com/parler-haut-interagir-librement/announcement-bar) · ✅ publié ([Packagist](https://packagist.org/packages/phil/announcement-bar)) — Le bandeau d'annonce d'un site
- `phil/forms-signature` · 🧪 en incubation — Un champ de signature manuscrite ou électronique
- `phil/theme-builder` · 🧪 en incubation — Composer un thème à partir des jetons PHIL UX
- `phil/page-builder` · 🧪 en incubation — Des pages composées de blocs, sans code
- `phil/menu-builder-ui` · 🧪 en incubation — L'édition des menus à la souris
- `phil/ux-translate` · 🧪 en incubation — L'API Translator du navigateur en Stimulus et en Twig, à la demande, jamais envoyée à un service

</details>

<details>
<summary><b>Outillage</b> — ✅ 1</summary>

- [`phil/dev-tools`](https://github.com/parler-haut-interagir-librement/dev-tools) · ✅ publié ([Packagist](https://packagist.org/packages/phil/dev-tools)) — Les portes de qualité communes à tous les paquets de PHIL : configurations, scripts Composer, serveurs Docker, matrice de versions, gabarit de paquet (voir [L'outillage](#loutillage))

</details>


### Participer

- 💬 Questions et idées : [Discussions](https://github.com/orgs/parler-haut-interagir-librement/discussions)
- 🐛 Bogues et demandes de fonctions : un ticket dans le dépôt concerné
- 🤝 [Contribuer](https://github.com/parler-haut-interagir-librement/.github/blob/main/CONTRIBUTING.md) ·
  [Code de conduite](https://github.com/parler-haut-interagir-librement/.github/blob/main/CODE_OF_CONDUCT.md) ·
  [Sécurité](https://github.com/parler-haut-interagir-librement/.github/blob/main/SECURITY.md) ·
  [Soutien](https://github.com/parler-haut-interagir-librement/.github/blob/main/SUPPORT.md)
- ✉️ [info@ph-il.ca](mailto:info@ph-il.ca) · 🌐 [ph-il.ca](https://ph-il.ca)
