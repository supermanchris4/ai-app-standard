# AI application standard

## Purpose

This is the standard for applications built with the help of AI coding assistants, such as Claude Code: the architecture, the decisions behind it and the development process. It suits the typical shape of these applications: a web user interface, an API running in a container and a PostgreSQL database, hosted on AWS with source code and deployment pipelines in GitHub.

The standard is implemented by a separate starter repository, `ai-app-template`. An application is created from the template and then owns its copy, with the structure, configuration, pipelines and instructions for the AI coding assistant already in place. The standard is kept here rather than in the template so that it is held once. If it lived in the template, every application would hold its own copy and the copies would drift apart. The template implements the standard and refers to it rather than repeating it. The platform code every application needs is released as versioned packages from a third repository, `ai-app-platform`, which applications install rather than copy ([ADR-0001](adrs/0001-shape-of-the-outcomes.md)).

## Documents

| Document | Contents |
|---|---|
| [docs/design.md](docs/design.md) | The architecture and development practices the template implements |
| [docs/configuration-defaults.md](docs/configuration-defaults.md) | The settings the template reads as configuration, with their defaults, and the remaining assumptions |
| [docs/developer-setup.md](docs/developer-setup.md) | Setting up a workstation to build applications from the template |
| [adrs/](adrs/) | The decisions behind the design, one architecture decision record (ADR) per decision with the options considered and the outcome, listed in the [index](adrs/README.md) |

The [work/](work/) folder holds the [work plan](work/README.md) for completing the standard and the template and building the shared platform code, with the status of each item in its [tracker](work/tracker.md). It is not part of the standard.

## Repository settings

The repository's ruleset is kept in [`.github/rulesets`](.github/rulesets), so a change to it is reviewed in a pull request like any other. GitHub does not read the file: once the change is merged, an administrator applies it from `main` (`gh` fills in `{owner}` and `{repo}` from the clone):

```bash
git switch main && git pull
gh api repos/{owner}/{repo}/rulesets --jq '.[] | "\(.id) \(.name)"'   # the live rulesets and their IDs
gh api -X PUT repos/{owner}/{repo}/rulesets/ID --input .github/rulesets/main.json   # change an existing one, by its ID
gh api -X POST repos/{owner}/{repo}/rulesets --input .github/rulesets/main.json   # create it, the first time
```

| Ruleset | What it does |
|---|---|
| [`main.json`](.github/rulesets/main.json) | Changes reach `main` only by pull request; `main` cannot be deleted or force-pushed. The repository has no pull request checks, so none is required |

The other settings, which have no file, are set by an administrator:

| Setting | Where | Value |
|---|---|---|
| Secret scanning and push protection | Settings → Advanced Security | On |
| Dependabot security updates | Settings → Advanced Security | On |
| Private vulnerability reporting, which [SECURITY.md](SECURITY.md) relies on | Settings → Advanced Security | On |

## Licence

Apache License 2.0: see [LICENSE](LICENSE).
