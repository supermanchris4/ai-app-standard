# F03.9 Build and release integrity

Part of [E03 Platform code](README.md) in the [work plan](../README.md). An enabler Feature: the image an application deploys is the image its checks ran on, built where no cloud credential is held, labelled with the commit it was built from, and with evidence of how it was built that the deployment verifies.

Raised as `ai-app-platform` issues [#62](https://github.com/supermanchris4/ai-app-platform/issues/62), [#63](https://github.com/supermanchris4/ai-app-platform/issues/63), [#66](https://github.com/supermanchris4/ai-app-platform/issues/66) and [#82](https://github.com/supermanchris4/ai-app-platform/issues/82) by a team building on the template, which works around each in its own application for now.

## Benefits

- A dependency's install script or a build plugin never runs while the deploy role's credentials are available.
- What is deployed is exactly what was tested and scanned (build once, [ADR-0007](../../adrs/0007-deployment-pipeline-and-environment-promotion.md)).
- A release reports, and is tagged with, the commit it was built from, and a second deployment of the same commit cannot collide with the first.

## Acceptance criteria

1. `build-application` builds in a job with no cloud permissions and publishes in a job that runs no application or dependency code.
2. `build-application` can publish an image and web files the calling run already built and checked, and scans what it builds before pushing it.
3. A release carries the commit it was built from into the image's labels, the task's `APP_VERSION` and its tags, and a copy into another account keeps the image's digest.
4. Optionally, provenance and a software bill of materials are attached to the pushed image and verified at deployment.
5. Each change is noted in the workflows' changelog at the version it needs, and the template's `13-delivery-pipeline.md` describes it.

## Dependencies

- [F03.3](f03-3-infrastructure-modules-and-workflows.md), done: the workflows.
- S03.9.1, S03.9.2 and S03.9.3 are three steps of one change to `build-application`, in that order.

## Stories

### S03.9.1 Build with no cloud permissions

As an application owner, I want the build to run without the deploy role's credentials, so that no dependency or build tool can use them ([#63](https://github.com/supermanchris4/ai-app-platform/issues/63)).

**Builds on:** [ADR-0007](../../adrs/0007-deployment-pipeline-and-environment-promotion.md), [ADR-0015](../../adrs/0015-github-secrets-variables-and-leak-prevention.md).

**Acceptance criteria:** the Feature's acceptance criterion 1. The build job holds `contents: read` (and `packages: read`) and no `id-token` permission, and uploads the image and web files as artifacts; the publish job assumes the role, loads and pushes them, and writes the release. Install scripts are skipped or allow-listed as a second layer.

### S03.9.2 Publish the image that was checked

As an application owner, I want the image I deploy to be the one my checks scanned, so that nothing untested reaches an environment ([#66](https://github.com/supermanchris4/ai-app-platform/issues/66)).

**Acceptance criteria:** the Feature's acceptance criterion 2: inputs naming the calling run's image archive and web files, which are then published unbuilt; a `build-args` input; and `image-checks`' scan run on any image `build-application` builds itself.

### S03.9.3 Provenance and a bill of materials

As an application owner, I want evidence of how an image was built, verified before it is deployed, so that a substituted image is refused ([#82](https://github.com/supermanchris4/ai-app-platform/issues/82)).

**Acceptance criteria:** the Feature's acceptance criterion 4: off by default; GitHub's artifact attestations or Sigstore signing as an input; stored as OCI referrers of the image and verified by `deploy-application` against the platform workflow's identity, and carried with a copy into another account.

### S03.9.4 Label a release with its commit

As an operator, I want a release to report the commit it was built from, so that I know what is running and can redeploy a release safely ([#62](https://github.com/supermanchris4/ai-app-platform/issues/62)).

**Acceptance criteria:** the Feature's acceptance criterion 3: `APP_VERSION` and the copied image's tag come from the commit the release was built from, not the deploying run's; the cross-account copy is registry to registry, keeps the digest, skips an image already there and checks it is there before the task definition names it.
