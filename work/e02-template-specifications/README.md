# E02 Template specifications

Part of the [work plan](../README.md). An enabler Epic: it completes the template's specifications, repository settings and guides, points them at the platform code and proves them with a new application.

## Pitch

An application is created from the template and built from its specifications with an AI coding assistant. This Epic completes what the template still lacks, then points the specifications at the platform code, so an application takes the platform by version and generates only its own code. A new application proves the result by deploying from the template to AWS.

## Benefits

- A new application starts from complete specifications rather than filling gaps itself.
- The specifications say which code comes from the platform and which the application writes.

## Measurable results

- An application is created from the template and deployed end to end without a change to the template that is specific to that application.
- Gaps that application finds are fixed in the template specifications.

## Acceptance criteria

1. The template implements the [design](../../docs/design.md), as specifications only.
2. Each specification that the platform code implements names the package and the version that provides each part.
3. A new application has been created from the template and deployed end to end to AWS.

## Dependencies

- [E03 Platform code](../e03-platform-code/README.md), for F02.5 and F02.6.

## Features

| Feature | Type | Horizon | Detail |
|---|---|---|---|
| F02.1 Specification baseline | Enabler | Done | The generic specifications and AI working method: Claude Code settings and stop rules, the ADR template, generation rules, data classification, the architecture, authentication, deployment and local development specifications, the delivery plan stub, Dependabot and the pre-commit secret scan |
| F02.2 Repository settings and versions | Enabler | Done | The pull request template, the `CODEOWNERS` stub and the pinned Python, Node and PostgreSQL versions |
| F02.3 Guides | Enabler | Done | The developer setup guide in the standard, and the runbook stub and `TEMPLATE_USAGE.md` in the template |
| F02.4 Bootstrap network | Enabler | Now | [f02-4-bootstrap-network.md](f02-4-bootstrap-network.md) |
| F02.5 Platform code references | Enabler | Done | [f02-5-platform-code-references.md](f02-5-platform-code-references.md) |
| F02.6 Template proof | Enabler | Later | A new application created from the template and deployed end to end to AWS, with fixes made in the template ([decision 2](../README.md#decisions-needed)) |
| F02.7 Application rules | Enabler | Done | The rules every application follows whatever its domain, as `specs/23-application-rules.md` in the template, with their sources in the [design](../../docs/design.md#application-rules). The time within which withdrawn access ends is [ADR-0004](../../adrs/0004-identity-and-authorisation-model.md) sub-decision i. |
| F02.8 Refinements from a second application | Enabler | Done | What a second application built from the template found, made general: permissions and roles (`50-auth.md`); reference data rather than enumerations, and an index on every foreign key (`30-data-model.md`); reason codes as reference data (`31-audit.md`); decimal values as strings (`21-api.md`); concurrency, and the review checklist's Tests rows (`99-generation-rules.md`); local servers on the loopback address with a port check, a reloader at rest, and tests as the runtime user (`11-local-development.md`, `20-api-scaffold.md`); the ADR Decisions index and the GitHub plans section. In the standard: the developer setup guide's Consomme networking, port, userland proxy, Go and end-to-end browser steps, C-18, and ADR-0008 citing C-13 |
| F02.9 Pattern for file storage | Enabler | Next | [f02-9-file-storage-pattern.md](f02-9-file-storage-pattern.md) |
| F02.10 Pattern for a security log | Enabler | Next | [f02-10-security-log-pattern.md](f02-10-security-log-pattern.md) |
| F02.11 The mock's tenant for local tools | Enabler | Next | [f02-11-mock-tenant-for-local-tools.md](f02-11-mock-tenant-for-local-tools.md) |
| F02.12 Further refinements from a second application | Enabler | Done | What the same application found next, made general: a request body's yes or no and whole numbers taken only in their JSON type, and every list paged from its first version (`21-api.md`); a locking read that misses rows inserted while it waited, and a set rewritten from a client's copy carrying each member's version (`99-generation-rules.md`); confirming a change, actions and a record's state, focus, and `everyPage` for a whole list (`40-ui.md`); the platform's rule-removal tool (`11-local-development.md`). In the standard: AR-21's sources |
