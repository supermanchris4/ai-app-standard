# E03 Platform code

Part of the [work plan](../README.md). An enabler Epic: it builds the code every application built from the template needs, first inside the first application, then as shared, versioned packages.

## Pitch

Every application built from the template needs sign-in, an API platform with settings, logging, errors, health, database access and audit, a web shell, a local identity provider, Terraform modules and pipelines. The template specifies all of these but holds no code. This Epic builds them once, in the first application, in modules kept separate from its domain code ([ADR-0001](../../adrs/0001-shape-of-the-outcomes.md)). They then move to their own repository, `ai-app-platform` ([Decision 1](../README.md#decisions-needed)), tested against the template specifications and released by version tag.

## Benefits

- The security-critical platform code is written, reviewed and tested once.
- A fix reaches every application that upgrades.
- The template stays a set of specifications.

## Measurable results

- Template acceptance criteria met by the platform code's own tests.
- Applications consuming the platform code by version tag, once it is extracted.

## Acceptance criteria

1. The platform code meets each template specification it implements, shown by tests.
2. Once extracted, the platform repository has its own pull request checks, and each release carries a version tag.
3. The first application consumes the extracted packages by version tag.

## Dependencies

- The first application's rearchitecture, for F03.1, and its Terraform and workflows, for F03.3.
- [Decision 1](../README.md#decisions-needed), for F03.2.

## Features

| Feature | Type | Horizon | Detail |
|---|---|---|---|
| F03.1 Platform code in the first application | Enabler | Done | [f03-1-platform-code-in-the-first-application.md](f03-1-platform-code-in-the-first-application.md) |
| F03.2 Platform repository | Enabler | Done | [f03-2-platform-repository.md](f03-2-platform-repository.md) |
| F03.3 Infrastructure modules and workflows | Enabler | Done | [f03-3-infrastructure-modules-and-workflows.md](f03-3-infrastructure-modules-and-workflows.md) |
| F03.5 External users | Enabler | Later | External users in the API and web platform packages, as the template's `50-auth.md` specifies: the external issuer's sign-in, sessions and bearer tokens with the `external` actor type, and the web platform's sign-in for either provider. Version 0.1 has the external issuer's settings and discovery only; the first application has no external users. Found by F02.5 on 2026-11-12 |
| F03.4 Directory lookup | Enabler | Later | The optional directory lookup endpoint in the API platform, as the template's `20-api-scaffold.md` specifies ([ADR-0010](../../adrs/0010-directory-lookups.md)) |
| F03.6 Traceability check | Enabler | Done | A reusable workflow and its script in `ai-app-platform` for the template's Traceability pull request check (`13-delivery-pipeline.md`): every requirement ID a specification, a test or a register cites exists in `02-requirements.md`, every test names the requirements it verifies, and the generated requirements trace report is current. The template's `ci.yml` calls it once released. |
| F03.7 Platform releases from a second application | Enabler | Done | The package changes the same application found, released with the template naming each version: API platform 0.9.0 (`require_permission`, `RuntimeAccess`, audit records inserted in batches, `DecimalString`, lock waits answering 409 `RETRY`, stale saves answering 409 `CONFLICT`, the `filter-in-the-database` Semgrep rule), web platform 0.2.0 (`RequirePermission`), mock identity provider 0.3.0 (roles, and internal, external and system permissions) and workflows 0.5.0 (`TEST_RUNTIME_DATABASE_URL`, the Semgrep rules in `security-checks`) |
| F03.8 Fixes raised by a work team | Enabler | Done | Five issues a team building on the template raised, released 2026-12-12: API platform 0.11.0 (an inbound correlation ID bounded, [#65](https://github.com/supermanchris4/ai-app-platform/issues/65); a reason on every refusal, the `on_auth_refused` hook on threads of its own, and no 500 when the sign-in code exchange fails, [#69](https://github.com/supermanchris4/ai-app-platform/issues/69)), and API platform 0.12.0 with web platform 0.3.0 (the session's subject, [#72](https://github.com/supermanchris4/ai-app-platform/issues/72); the return path checked again at the callback, [#75](https://github.com/supermanchris4/ai-app-platform/issues/75); `DATABASE_CA_BUNDLE`, [#77](https://github.com/supermanchris4/ai-app-platform/issues/77); the provider's error logged only as a plain code) |
| F03.9 Build and release integrity | Enabler | Next | [f03-9-build-and-release-integrity.md](f03-9-build-and-release-integrity.md) |
| F03.10 Worker services | Enabler | Next | [f03-10-worker-services.md](f03-10-worker-services.md) |
| F03.11 Terraform module inputs | Enabler | Next | [f03-11-terraform-module-inputs.md](f03-11-terraform-module-inputs.md) |
| F03.12 Sign-in options | Enabler | Next | [f03-12-sign-in-options.md](f03-12-sign-in-options.md) |
| F03.13 Migration helpers for a named schema | Enabler | Next | [f03-13-migration-helpers-for-a-named-schema.md](f03-13-migration-helpers-for-a-named-schema.md) |
| F03.14 Web package without a credential | Enabler | Next | [f03-14-web-package-without-a-credential.md](f03-14-web-package-without-a-credential.md) |
| F03.15 Further platform releases from a second application | Enabler | Done | The package changes the same application found next, released with the template naming each version: API platform 0.14.0 (`schemas.Version`, a strict whole number for the version a change was made from, and `python -m ai_app_platform.rule_removal`, which checks that tests catch each removed rule) and web platform 0.4.0 (`everyPage`) |

## Extraction work found in the first application

Work F03.2 had to do beyond moving files, found while checking the first application's platform modules on 2026-11-01, and done in F03.2. The table describes the first application as it was then. The first application's delivery plan settles which code is platform code first; what is left is packaging.

| Area | In the first application on 2026-11-01 | Work in F03.2 |
|---|---|---|
| Import paths | The API's platform modules are top-level modules imported by bare name (`from settings import`, `from auth.context import`, `from database import`, `from middleware.correlation import`, `from logging_config import`) | Put them under one package namespace, and change the application's imports to match |
| Declarative base | `auth/sessions.py` declares `AuthSession` on the application's `database.Base`, so the platform and the application share one SQLAlchemy metadata | Decide how the package's tables join the application's metadata, so the application's Alembic still sees them, for example by the package owning `Base` and the application importing it |
| Migrations | The `auth_sessions` table is created by migration `0012_auth_sessions.py` in the application's Alembic history; migrations call `grant_runtime` from `migration_grants.py` | Decide how the package ships its tables' schema: its own Alembic version location that the application adds, or migrations the application writes from the package's models. `migration_grants.py` moves with the package if its tables need it |
| Tests | Platform tests sit among the application's in `apps/api/tests/unit/` (for example `test_auth_tokens.py`, `test_web_sign_in.py`, `test_settings.py`), and the test token issuer is `tests/issuer.py` | Move them to the package, run them in its pull request checks, and release the issuer as a test helper the application imports |
| Web platform | `apps/web/src/platform/` is a folder in the application's own web package | Build it as a library with `react` and `react-router` as peer dependencies, and publish it as a scoped package |
| Mock identity provider | `infra/local/mock-idp/` already has its own `pyproject.toml`, lock file, tests and `Dockerfile` | Publish the image; the first application first moves its roles and people into configuration |

