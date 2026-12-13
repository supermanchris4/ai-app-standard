# F03.11 Terraform module inputs

Part of [E03 Platform code](README.md) in the [work plan](../README.md). An enabler Feature: four modules gain the inputs or changes an application needed and wrote around.

Raised as `ai-app-platform` issues [#64](https://github.com/supermanchris4/ai-app-platform/issues/64), [#79](https://github.com/supermanchris4/ai-app-platform/issues/79), [#80](https://github.com/supermanchris4/ai-app-platform/issues/80) and [#81](https://github.com/supermanchris4/ai-app-platform/issues/81).

## Benefits

- An application composes the released modules rather than copying one to change it, so it keeps receiving their fixes.

## Acceptance criteria

1. Each Story's change is in its module, with `terraform test` cases, and noted in the Terraform changelog at the version it needs.
2. The template's `12-aws-deployment.md` says what changed where it describes the module.

## Dependencies

- [F03.3](f03-3-infrastructure-modules-and-workflows.md), done.

## Stories

### S03.11.1 Pull images from another account

As an operator of an environment in another account, I want `dev`'s image repository to let my deploy role pull images, so that a release is copied without a policy written beside the module ([#64](https://github.com/supermanchris4/ai-app-platform/issues/64)).

**Builds on:** [ADR-0007](../../adrs/0007-deployment-pipeline-and-environment-promotion.md).

**Acceptance criteria:** an `ecr-repository` input naming other accounts' roles, granted image reads and nothing else.

### S03.11.2 No separate behaviour for built files

As an application developer, I want any address outside `/api/*` to reach the web interface, so that a page under `/assets/` is not refused by the bucket ([#79](https://github.com/supermanchris4/ai-app-platform/issues/79)).

**Acceptance criteria:** `cdn-distribution` drops its `/assets/*` behaviour, the default one keeping each file for the `max-age` it was uploaded with; or, if kept, its path pattern and `deploy-application`'s built-files folder become inputs.

### S03.11.3 Further database parameters

As an application owner, I want to set further PostgreSQL parameters, such as `shared_preload_libraries` for pgAudit, so that I need not write the database outside the module ([#80](https://github.com/supermanchris4/ai-app-platform/issues/80)).

**Acceptance criteria:** `rds-postgres` takes further parameter-group parameters, each with its apply method; the module's own four stay not overridable.

### S03.11.4 State bucket policy and encryption

As an operator, I want to add my own statements to the state bucket's policy and block SSE-C on both bucket modules, so that a write under another key can be refused ([#81](https://github.com/supermanchris4/ai-app-platform/issues/81)).

**Acceptance criteria:** `terraform-state-bucket` takes `policy_documents`, merged with its TLS-only rule; both bucket modules block SSE-C (AWS provider 6.22 or later); optionally, AWS's documented statement refusing a write under any other key.
