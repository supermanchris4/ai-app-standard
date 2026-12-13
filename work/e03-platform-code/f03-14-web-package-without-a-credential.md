# F03.14 Web package without a credential

Part of [E03 Platform code](README.md) in the [work plan](../README.md). An enabler Feature: the web platform package installs without a personal access token.

Raised as `ai-app-platform` issue [#78](https://github.com/supermanchris4/ai-app-platform/issues/78).

## Benefits

- No developer machine, local container or tool holds a long-lived token of someone's account to install the package, as is already true of the API package and the mock identity provider's image.

## Acceptance criteria

1. Each `web-v` release is installable with no credential: from the public npm registry by trusted publishing, which also gives provenance, or at least as the packed tarball on the GitHub release, installed by its address and held by the lock file's hash.
2. The template's `40-ui.md`, `TEMPLATE_USAGE.md` and the standard's developer setup guide say how to install it, and drop the token where it is no longer needed.

## Dependencies

None.

## Stories

### S03.14.1 Publish where it installs without a credential

As an application developer, I want to install the web platform package with no token, so that none is kept on my machine or in my containers ([#78](https://github.com/supermanchris4/ai-app-platform/issues/78)).

**Builds on:** [ADR-0015](../../adrs/0015-github-secrets-variables-and-leak-prevention.md).

**Acceptance criteria:** the Feature's acceptance criteria. GitHub Packages may stay beside it.
