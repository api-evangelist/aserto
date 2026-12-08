# Aserto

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

> **No longer operating.** This company or product has shut down, been discontinued, or been deprecated. This profile is kept as a historical record and is not maintained or rated.

Aserto provides cloud‑native authorization as a service for developers, delivering fine‑grained, policy‑based access control across applications and APIs. Built on the Open Policy Agent (OPA) and inspired by Google Zanzibar, Aserto offers REST and gRPC endpoints for real‑time authorization decisions, directory management of users, groups, objects, and relations, as well as comprehensive decision‑logs for audit and compliance. The platform supports RBAC, ABAC, and ReBAC models, enabling developers to add robust security in under a day. After winding down its commercial SaaS control plane in May 2025, the open‑source Topaz engine continues the core functionality for self‑hosted deployments.

**Areas:** Authorization · Fine-Grained Access Control · RBAC · ABAC · ReBAC · Policy · OPA · Cloud-Native · Security · Defunct

## Aserto on APIs.io (historical record)

Everything profiled for Aserto is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/aserto/](https://apis.io/providers/aserto/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [Aserto Decision Logs API](https://apis.io/apis/aserto/aserto-decision-logs-api-2/) — Collects and surfaces a complete audit trail of authorization decisions made by connected Authorizer instances. Supports compliance, debugging, and…
- [Aserto Control Plane API](https://apis.io/apis/aserto/aserto-control-plane-api/) — Management API for the Aserto SaaS control plane (wound down May 2025, succeeded by the open-source Topaz project). Provided lifecycle management of…
- [Aserto Authorizer API](https://apis.io/apis/aserto/aserto-authorizer-api/) — The Authorizer API from Aserto — 4 operation(s) for authorizer.
- [Aserto Decision Logs API](https://apis.io/apis/aserto/aserto-decision-logs-api/) — The decision_logs API from Aserto — 6 operation(s) for decision_logs.
- [Aserto Directory API](https://apis.io/apis/aserto/aserto-directory-api/) — The directory API from Aserto — 14 operation(s) for directory.
- [Aserto Info API](https://apis.io/apis/aserto/aserto-info-api/) — The Info API from Aserto — 1 operation(s) for info.
- [Aserto Policy API](https://apis.io/apis/aserto/aserto-policy-api/) — The Policy API from Aserto — 2 operation(s) for policy.
- [Aserto Auth ZEN API](https://apis.io/apis/aserto/aserto-auth-zen-api/) — The Auth ZEN API from Aserto — 5 operation(s) for auth zen.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Aserto Agentic Access](https://apis.io/agentic-access/aserto/aserto-agentic-access/)

#### JSON Schema (134)

The data models the API reads and writes.

- [apiIdentityContext](https://apis.io/schemas/aserto/aserto-authorizer-apiidentitycontext/)
- [apiIdentityType](https://apis.io/schemas/aserto/aserto-authorizer-apiidentitytype/)
- [apiModule](https://apis.io/schemas/aserto/aserto-authorizer-apimodule/)
- [apiPolicyContext](https://apis.io/schemas/aserto/aserto-authorizer-apipolicycontext/)
- [apiPolicyInstance](https://apis.io/schemas/aserto/aserto-authorizer-apipolicyinstance/)
- [authorizerv2Decision](https://apis.io/schemas/aserto/aserto-authorizer-authorizerv2decision/)
- [protobufAny](https://apis.io/schemas/aserto/aserto-authorizer-protobufany/)
- [protobufNullValue](https://apis.io/schemas/aserto/aserto-authorizer-protobufnullvalue/)
- [rpcStatus](https://apis.io/schemas/aserto/aserto-authorizer-rpcstatus/)
- [v2CompileRequest](https://apis.io/schemas/aserto/aserto-authorizer-v2compilerequest/)
- [v2CompileResponse](https://apis.io/schemas/aserto/aserto-authorizer-v2compileresponse/)
- [v2DecisionTreeOptions](https://apis.io/schemas/aserto/aserto-authorizer-v2decisiontreeoptions/)
- [v2DecisionTreeRequest](https://apis.io/schemas/aserto/aserto-authorizer-v2decisiontreerequest/)
- [v2DecisionTreeResponse](https://apis.io/schemas/aserto/aserto-authorizer-v2decisiontreeresponse/)
- [v2GetPolicyResponse](https://apis.io/schemas/aserto/aserto-authorizer-v2getpolicyresponse/)
- [v2InfoResponse](https://apis.io/schemas/aserto/aserto-authorizer-v2inforesponse/)
- [v2IsRequest](https://apis.io/schemas/aserto/aserto-authorizer-v2isrequest/)
- [v2IsResponse](https://apis.io/schemas/aserto/aserto-authorizer-v2isresponse/)
- [v2ListPoliciesResponse](https://apis.io/schemas/aserto/aserto-authorizer-v2listpoliciesresponse/)
- [- PATH_SEPARATOR_UNKNOWN: Value not set.\n - PATH_SEPARATOR_DOT: Dot \".\" path separator\n - PATH_SEPARATOR_SLASH: Slash \"/\" path separtor](https://apis.io/schemas/aserto/aserto-authorizer-v2pathseparator/)
- [v2QueryOptions](https://apis.io/schemas/aserto/aserto-authorizer-v2queryoptions/)
- [v2QueryRequest](https://apis.io/schemas/aserto/aserto-authorizer-v2queryrequest/)
- [v2QueryResponse](https://apis.io/schemas/aserto/aserto-authorizer-v2queryresponse/)
- [- TRACE_LEVEL_UNKNOWN: Value not set.\n - TRACE_LEVEL_OFF: ExplainOffV1   ExplainModeV1 = \"off\"\n - TRACE_LEVEL_FULL: ExplainFullV1  ExplainModeV1 = \"full\"\n - TRACE_LEVEL_NOTES: ExplainNotesV1 ExplainModeV1 = \"notes\"\n - TRACE_LEVEL_FAILS: ExplainFailsV1 ExplainModeV1 = \"fails\](https://apis.io/schemas/aserto/aserto-authorizer-v2tracelevel/)
- [protobufAny](https://apis.io/schemas/aserto/aserto-decision-logs-protobufany/)
- …and 109 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Aserto Context](https://apis.io/jsonld/aserto/aserto-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Aserto API Vocabulary](https://apis.io/vocabularies/aserto/aserto-vocabulary/)

#### Examples (3)

Example requests and responses.

- [Aserto Authorizer Examples](https://apis.io/examples/aserto/aserto-authorizer-examples/)
- [Aserto Decision Logs Examples](https://apis.io/examples/aserto/aserto-decision-logs-examples/)
- [Aserto Directory Examples](https://apis.io/examples/aserto/aserto-directory-examples/)

#### Collections (6)

Postman and Open Collection request collections.

- [aserto//v2/.proto Authorizer API](https://apis.io/collections/aserto/open-aserto-authorizer-api/)
- [aserto//v2/.proto Authorizer authzen API](https://apis.io/collections/aserto/open-aserto-authzen-api/)
- [aserto//v2/.proto Authorizer decision_logs API](https://apis.io/collections/aserto/open-aserto-decision-logs-api/)
- [aserto//v2/.proto Authorizer directory API](https://apis.io/collections/aserto/open-aserto-directory-api/)
- [aserto//v2/.proto Authorizer Info API](https://apis.io/collections/aserto/open-aserto-info-api/)
- [aserto//v2/.proto Authorizer Policy API](https://apis.io/collections/aserto/open-aserto-policy-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Aserto — jsonschema rules](https://apis.io/rules/aserto/aserto-jsonschema-spectral-rules/)
- [Aserto API Rules](https://apis.io/rules/aserto/aserto-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Aserto Authentication](https://apis.io/security/aserto/aserto-authentication/)
- [Aserto Domain Security](https://apis.io/security/aserto/aserto-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Aserto Plans Pricing](https://apis.io/plans/aserto/aserto-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Aserto Rate Limits](https://apis.io/rate-limits/aserto/aserto-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Aserto Finops](https://apis.io/finops/aserto/aserto-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.aserto.com/)
- [Documentation](https://docs.aserto.com/docs)
- [Getting started](https://docs.aserto.com/docs/getting-started/peoplefinder/peoplefinder-overview)
- [Pricing](https://www.aserto.com/pricing)
- [Support](https://www.aserto.com/contact-engineer)
- [Blog](https://www.aserto.com/blog)
- [Terms of service](https://www.aserto.com/terms-of-service)
- [Privacy policy](https://www.aserto.com/privacy-policy)
- [Status](https://status.aserto.com)

## API Evangelist rating

**Not rated** — this company is recorded as no longer operating, so no score is published. If it is in fact operating, say so on this repository and it will be re-profiled.

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Aserto: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/aserto/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
