# Spork

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Spork provides a suite of pay‑as‑you‑go web and media utility APIs, including website screenshots, URL‑to‑Markdown, HTML‑to‑PDF, image generation, background removal, and audio transcription, plus a remote MCP server for AI agents. The platform offers generous free credits and transparent pricing, targeting developers building content‑rich applications.

**Areas:** Company · API · Media · WebTools · AI

## Spork on APIs.io

Everything profiled for Spork is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/spork-run/](https://apis.io/providers/spork-run/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [Spork Account & Pricing API](https://apis.io/apis/spork-run/spork-run-account-pricing-api/) — Live wallet balance, expiry timestamp, tool pricing catalog, single/batch workload cost estimates, and 30-day usage.
- [Spork API Keys API](https://apis.io/apis/spork-run/spork-run-api-keys-api/) — Owner-only API and static-MCP key management with per-tool allowlists, spend caps, and expiry.
- [Spork Billing API](https://apis.io/apis/spork-run/spork-run-billing-api/) — Owner-only Stripe Checkout credit packs (2K / 11K / 25K / 150K), stacked monthly subscriptions, and Customer Billing Portal.
- [Spork Jobs API](https://apis.io/apis/spork-run/spork-run-jobs-api/) — Inspect prior jobs, mint fresh 24h signed URLs, or stream raw outputs (0 credits).
- [Spork MCP Connections API](https://apis.io/apis/spork-run/spork-run-mcp-connections-api/) — Owner-only Hosted OAuth 2.1 MCP client connection listing, per-tool allowlists, and revocation.
- [Spork System API](https://apis.io/apis/spork-run/spork-run-system-api/) — Unauthenticated health check, llms.txt index, and SKILL.md integration guide.
- [Spork Team API](https://apis.io/apis/spork-run/spork-run-team-api/) — Free unlimited workspace seats, 5-role member management, and single-use email invitations.
- [Spork Tools API](https://apis.io/apis/spork-run/spork-run-tools-api/) — Core web and media utility endpoints sharing one credit balance.
- [Spork Try Sandbox API](https://apis.io/apis/spork-run/spork-run-try-sandbox-api/) — Zero-auth 10-credit no-account sandbox (7 core tools, 15m attachment URLs, ASN-fenced).
- [Spork Webhooks API](https://apis.io/apis/spork-run/spork-run-webhooks-api/) — Per-account HMAC-SHA256 signing secrets, test pings, and delivery audit logs.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Spork Run Webhooks](https://apis.io/asyncapis/spork-run/spork-run-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Spork Agentic Access](https://apis.io/agentic-access/spork-run/spork-run-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [AccountExportResponse](https://apis.io/schemas/spork-run/spork-run-account-export-response/)
- [BillingPacksResponse](https://apis.io/schemas/spork-run/spork-run-billing-packs-response/)
- [EstimateCostResponse](https://apis.io/schemas/spork-run/spork-run-estimate-cost-response/)
- [GetJobResponse](https://apis.io/schemas/spork-run/spork-run-get-job-response/)
- [HtmlToPdfRequest](https://apis.io/schemas/spork-run/spork-run-html-to-pdf-request/)
- [ScreenshotWebsiteRequest](https://apis.io/schemas/spork-run/spork-run-screenshot-website-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Spork Run Context](https://apis.io/jsonld/spork-run/spork-run-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Spork API Rules](https://apis.io/rules/spork-run/spork-run-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Spork Authentication](https://apis.io/security/spork-run/spork-run-authentication/)
- [Spork Domain Security](https://apis.io/security/spork-run/spork-run-domain-security/)
- [Spork Vulnerability Disclosure](https://apis.io/security/spork-run/spork-run-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Spork Plans Pricing](https://apis.io/plans/spork-run/spork-run-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Spork Rate Limits](https://apis.io/rate-limits/spork-run/spork-run-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://spork.run/)
- [Documentation](https://spork.run/docs/api)
- [Getting started](https://spork.run/docs/quickstart)
- [Pricing](https://spork.run/pricing)
- [Changelog](https://spork.run/changelog)
- [Security](https://spork.run/legal/security)
- [Terms of service](https://spork.run/legal/terms)
- [Privacy policy](https://spork.run/legal/privacy)
- [Status](https://spork.run/status)

## API Evangelist rating

**Kin Score 69.1** — exemplar · rubric 0.30.0 · scored 2026-12-20

| Facet | Score |
|---|---|
| Discoverability | 81.7 |
| Contract quality | 70.3 |
| Contract governance | 79.1 |
| Operational transparency | 71.0 |
| Developer ergonomics | 54.0 |
| Access clarity | 59.1 |

**Agent readiness 68.2** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | served (partial credit) |

**Regulatory alignment 28.2** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/spork-run/](https://apis.io/providers/spork-run/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Spork: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/spork-run/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
