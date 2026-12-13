# Work plan

## Context

This plan covers the work that completes the AI application standard and the template that implements it, and builds the shared platform code applications use. Like the rest of [work/](./), it is a working document rather than part of the standard.

| Artefact | What it is | Where it is |
|---|---|---|
| AI application standard | The architecture, decisions and development process for applications built with AI coding assistants | This repository: [docs/](../docs/) and [adrs/](../adrs/) |
| AI application template | The specifications every application starts from. An application is created from it and then owns its copy. | The `ai-app-template` repository |
| Platform code | The code every application needs, such as settings, logging, sign-in and sessions, the mock identity provider, the web shell, Terraform modules and reusable workflows. Built first inside the first application, then extracted into shared, versioned packages ([ADR-0001](../adrs/0001-shape-of-the-outcomes.md)). | Built in the first application, then extracted into the public `ai-app-platform` repository ([Decision 1](#decisions-needed)) |
| The first application | An existing application being rearchitected to the standard. It is the first application to build the platform code. | Its own private repository, with its delivery plan in `docs/delivery/` |

## How the plan is structured

The plan uses the same work-breakdown hierarchy as an application's delivery plan, defined in the template's `docs/delivery/README.md`:

| Level | Where it is described |
|---|---|
| Outcome | [Outcome](#outcome) below |
| Epic | One folder per Epic, with its `README.md` |
| Feature | A file in its Epic's folder once it is near; a summary in the Epic file until then |
| Story | In its Feature file |
| Task | In its Feature file |

Detail follows distance:

| Horizon | Work | Detail held |
|---|---|---|
| Now | The ADRs, the open checks and the bootstrap network | A Feature file with Stories and Tasks |
| Next | The template proof, the patterns and platform changes raised as GitHub issues, and what follows them | A Feature summary with outline acceptance criteria, in the Epic file; or, where an issue already says what is wanted, a Feature file with a Story for each issue |
| Later | Everything beyond | One line per Feature, in the Epic file |

IDs are Epic `E01`, Feature `F01.1` and Story `S01.1.1`. The first application keeps its own delivery plan with IDs of the same form; this plan describes that work rather than citing its IDs. Each Story records the decisions it builds on, so it can be rechecked if they change.

The [tracker](tracker.md) records the status of every Epic, Feature and Story, and each item's GitHub issue where it has one. The plan files describe the work and are not updated as it progresses.

## Outcome

**Applications built with AI coding assistants start from one standard and share tested platform code.**

| Field | Content |
|---|---|
| Why | Without a standard, each application decides its architecture again. Without shared code, every application generates its own sign-in, secrets handling and audit, and their quality varies from one application to the next. |
| Hypothesis | A standard, a template of specifications and shared, versioned platform code let an application generate only its own business code, while the security-critical code stays the same across applications |
| Benefits | Decisions made and recorded once; platform fixes reach every application through an upgrade; a faster start for each new application |
| Measurable results | Every decision recorded as an ADR; applications consuming the platform code by version; the time from creating a repository from the template to an application's first local release |

## Epics

| Epic | Type | Pitch |
|---|---|---|
| [E01 Standard completion](e01-standard-completion/README.md) | Enabler | Every decision recorded as an ADR, and the checks the decisions still depend on made |
| [E02 Template specifications](e02-template-specifications/README.md) | Enabler | The template's specifications, repository settings and guides completed, pointed at the platform code and proven by a new application |
| [E03 Platform code](e03-platform-code/README.md) | Enabler | The code every application needs, built once in the first application from the template's specifications, then extracted and released by version |

## Sequence

E01 runs alongside the others. When a check changes a decision, the template specifications are changed first, and the platform code follows.

```mermaid
---
config:
  layout: elk
---
flowchart LR
  subgraph E01[E01 Standard completion]
    F011[F01.1 ADRs]
    F012[F01.2 Open checks]
  end
  subgraph E02[E02 Template specifications]
    F021[F02.1 to F02.3<br/>Baseline, settings, guides: done]
    F024[F02.4 Bootstrap network]
    F025[F02.5 Platform code<br/>references: done]
    F026[F02.6 Template proof]
  end
  subgraph E03[E03 Platform code]
    F031[F03.1 Platform code<br/>in the first application: done] --> F032[F03.2 Platform<br/>repository: done]
    F031 --> F033[F03.3 Infrastructure modules<br/>and workflows: done]
  end
  F021 --> F031
  F024 --> F033
  F032 --> F025
  F025 --> F026
  F033 --> F026
  F012 -. a changed decision .-> E02
  E02 -. a changed specification .-> E03
```

## Decisions needed

| # | Decision | Why it matters | Needed by | Recommendation |
|---|---|---|---|---|
| 1 | When is the platform code extracted from the first application into its own repository? | Extracting too early builds packages around one application's needs; too late and a second application copies the code instead | F03.2 | **Decided 2026-11-08:** now, after the first application's delivery plan settled the module boundaries, rather than when a second application starts. The first application's Epic E01 standardises its architecture, which includes consuming the platform code as packages (its adoption of the packages and of the infrastructure modules and workflows). The risk of packages shaped around one application is met by F01.12, the template specifications the packages are tested against, and the packages' own tests. The repository is `ai-app-platform`, public ([Decision 4](#decisions-needed)) |
| 2 | Should the first application be deployed to AWS as the template proof, or a new application created from the template? | The first application was not created from the template, so it does not test `TEMPLATE_USAGE.md` | F02.6 | A small new application created from the template, deployed end to end |
| 3 | How do the platform's tables (`auth_sessions`, `audit_records`) reach an application's database? | The package defines them, but each application has its own Alembic history, and the first application's already creates them | F03.2 S03.2.2 | **Decided 2026-11-08:** the application owns all its migrations. The package ships its models, and a new application's first migration creates the platform's tables from a migration the package documents. The first application's history is unchanged; it may later be replaced by a single baseline before its first AWS deployment, as the first application's own decision |
| 4 | How do an application's machines and pipelines install packages from the private `ai-app-platform`? | GitHub's per-run token cannot read another private repository's code, which uv needs to install the API platform from a git tag; npm packages and images in GitHub Packages can grant a repository's runs access instead | F03.2 S03.2.5 | **Decided 2026-11-08:** `ai-app-standard`, `ai-app-template` and `ai-app-platform` are public, under the Apache License 2.0; applications such as the first application may stay private. The API platform then installs from a public git tag and the mock identity provider image pulls anonymously, with no credential. The web platform is published to GitHub Packages, whose npm registry needs a token even for public packages: an application's pipelines use their own run token with `packages: read`, and a developer a token with `read:packages`. No GitHub secret is added. Each repository's history was scanned for secrets first, with none found. **Revisited 2026-12-13 by F03.14:** the web platform is published to the npm registry by trusted publishing, with provenance, and installs from there with no credential; GitHub Packages and the packed file on each `web-v` release stay beside it, and no developer holds a token |

## Dependencies

| Dependency | Needed by |
|---|---|
| The first application's rearchitecture, as it builds the platform code | F03.1 |
| An AWS account, a domain for the load balancer certificate and an identity provider tenant | F02.6, F03.3 applied |

## Risks

| Risk | Mitigation |
|---|---|
| The platform code takes the shape of the first application's needs | The platform code implements the template specifications, in modules kept separate from the first application's domain code. Code specific to the first application stays out of them. |
| AWS running costs while proving the template | Deploy only `dev`, and destroy it through the pipeline when the proof is done |
