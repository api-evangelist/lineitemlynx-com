# LineItemLynx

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

LineItemLynx checks structured USD purchase orders against caller-supplied SKU prices, units, quantity limits and order history before approval or ERP entry, returning the lines that need review with the expected price and dollar difference. US businesses can register a key for free and buy 100 verifications for $10 through Stripe Checkout at commerce.lineitemlynx.com. Each purchase needs buyer authorization and there is no automatic recharge. A separate AWS Marketplace x402 flow is documented at a proposed $0.10 per verification; the published AWS contract lists that endpoint as locked pending release. api.lineitemlynx.com is a synthetic sandbox.

**Areas:** Purchase Order Verification · Purchase Orders · Procurement · Accounts Payable · Verification · AWS Marketplace

## LineItemLynx on APIs.io

Everything profiled for LineItemLynx is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/lineitemlynx-com/](https://apis.io/providers/lineitemlynx-com/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [LineItemLynx Aws API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-aws-api/) — The Aws API from LineItemLynx, for aws.
- [LineItemLynx Balance API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-balance-api/) — The Balance API from LineItemLynx, for balance.
- [LineItemLynx Checkout API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-checkout-api/) — The Checkout API from LineItemLynx, for checkout.
- [LineItemLynx Register API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-register-api/) — The Register API from LineItemLynx, for register.
- [LineItemLynx Usage API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-usage-api/) — The Usage API from LineItemLynx, for usage.
- [LineItemLynx .well Known API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-well-known-api/) — The .well Known API from LineItemLynx, for .well known.
- [LineItemLynx Health API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-health-api/) — The Health API from LineItemLynx, for health.
- [LineItemLynx Verify API](https://apis.io/apis/lineitemlynx-com/lineitemlynx-com-verify-api/) — The Verify API from LineItemLynx, for verify.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [LineItemLynx Agentic Access](https://apis.io/agentic-access/lineitemlynx-com/lineitemlynx-com-agentic-access/)

#### Overlays (3)

OpenAPI overlays, including conversational phrasing for each operation.

- [LineItemLynx Aws Marketplace Api Overlay](https://apis.io/overlays/lineitemlynx-com/lineitemlynx-com-aws-marketplace-api-overlay/)
- [LineItemLynx Commercial Api Overlay](https://apis.io/overlays/lineitemlynx-com/lineitemlynx-com-commercial-api-overlay/)
- [LineItemLynx Sandbox Api Overlay](https://apis.io/overlays/lineitemlynx-com/lineitemlynx-com-sandbox-api-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [LineItemLynx API Rules](https://apis.io/rules/lineitemlynx-com/lineitemlynx-com-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [LineItemLynx Authentication](https://apis.io/security/lineitemlynx-com/lineitemlynx-com-authentication/)
- [LineItemLynx Domain Security](https://apis.io/security/lineitemlynx-com/lineitemlynx-com-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [LineItemLynx Plans Pricing](https://apis.io/plans/lineitemlynx-com/lineitemlynx-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [LineItemLynx Rate Limits](https://apis.io/rate-limits/lineitemlynx-com/lineitemlynx-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://lineitemlynx.com)
- [Documentation](https://lineitemlynx.com/commercial-guide.md)
- [Getting started](https://lineitemlynx.com/commercial-guide.md)
- [API reference](https://lineitemlynx.com/commercial-openapi.json)
- [Pricing](https://lineitemlynx.com/#pricing)
- [Terms of service](https://lineitemlynx.com/commercial-policy.html)
- [Privacy policy](https://lineitemlynx.com/commercial-policy.html)

## API Evangelist rating

**Kin Score 47.7** — developing · rubric 0.30.0 · scored 2026-12-24

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 52.8 |
| Contract governance | 31.8 |
| Operational transparency | 0.0 |
| Developer ergonomics | 73.1 |
| Access clarity | 40.9 |

**Agent readiness 36.6** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 22.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/lineitemlynx-com/](https://apis.io/providers/lineitemlynx-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for LineItemLynx: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/lineitemlynx-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
