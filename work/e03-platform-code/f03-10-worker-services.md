# F03.10 Worker services

Part of [E03 Platform code](README.md) in the [work plan](../README.md). An enabler Feature: the Terraform modules and the deployment support a worker, an ECS service from the API image that serves no requests, as the template's pattern for asynchronous work describes ([ADR-0012](../../adrs/0012-background-processing-pattern.md)).

Raised as `ai-app-platform` issues [#67](https://github.com/supermanchris4/ai-app-platform/issues/67) and [#68](https://github.com/supermanchris4/ai-app-platform/issues/68), sent together. A defect in the first release, found by an application, was raised as [#98](https://github.com/supermanchris4/ai-app-platform/issues/98).

## Benefits

- An application with background work uses the platform's modules and deployment for its worker rather than writing its own.

## Acceptance criteria

1. `ecs-service`, `service-security-groups` and `service-alarms` support a service with no load balancer: the target group optional, a security group with no ingress, and alarms on running tasks, CPU and memory.
2. `deploy-application` updates every named service in the environment to the release's revision after the migrations, and fails unless every rollout completes.

## Dependencies

- [F03.3](f03-3-infrastructure-modules-and-workflows.md), done.

## Stories

### S03.10.1 Modules for a service with no load balancer

As an application developer, I want to run a worker with the platform's modules, so that it is built and watched like the API ([#67](https://github.com/supermanchris4/ai-app-platform/issues/67)).

**Builds on:** [ADR-0012](../../adrs/0012-background-processing-pattern.md), [ADR-0016](../../adrs/0016-observability.md).

**Acceptance criteria:** the Feature's acceptance criterion 1, with a test holding the worker's security group to admitting nothing.

### S03.10.2 Deploy every service

As an application owner, I want one deployment to update every service in an environment, so that a worker never runs a different release from the API ([#68](https://github.com/supermanchris4/ai-app-platform/issues/68)).

**Acceptance criteria:** the Feature's acceptance criterion 2, as an optional input naming the further services and their task families, a minor version of the workflows.

### S03.10.3 Plan while the load balancer is being created

As an application developer, I want `service-alarms` to plan in the same plan that creates the load balancer, so that a new environment and a test with a mocked provider can plan ([#98](https://github.com/supermanchris4/ai-app-platform/issues/98)).

In `terraform-v0.3.0`, `service-alarms` counted its server-error and response-time alarms on the load balancer's ARN suffix. That value is not known until the load balancer exists, so such a plan failed with "Invalid count argument". An application found this when its `terraform test` failed. The module's own tests had passed, because they gave the suffix as a literal.

**Acceptance criteria:** the count is decided by a value known when the plan is made, with the module's inputs and alarm addresses unchanged. A test plans the module beside a load balancer whose suffix is unknown, and it fails when the old count is put back.
