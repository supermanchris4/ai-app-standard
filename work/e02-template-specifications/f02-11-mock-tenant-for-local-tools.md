# F02.11 The mock's tenant for local tools

Part of [E02 Template specifications](README.md) in the [work plan](../README.md). An enabler Feature: the template says how anything outside Compose learns the local mock identity provider's tenant, so every application gets its tokens from the issuer its API trusts.

Raised as `ai-app-template` issue [#27](https://github.com/supermanchris4/ai-app-template/issues/27) by an application. Since the mock identity provider 0.4.0, the template gives a new application's `AUTH_INTERNAL_METADATA_URL` the tenant address, `/{issuer}/{tenant}/v2.0`, so the API trusts only that issuer. Tools on the host, such as end-to-end test setup, a sample-data loader and the documented token requests, then need the tenant too. The mock shows it only in the paths it serves and in the tokens it signs. Meanwhile the template's Bearer tokens bullet still gives `/{issuer}/test-token`, whose tokens carry the old issuer and are refused with 401.

## Benefits

- Every application sets the mock's tenant in one setting that Compose and its local tools share, rather than each working it out again or copying the GUID into each tool.

## Acceptance criteria

1. `11-local-development.md`:
   - makes `MOCK_IDP_TENANT_ID` a local setting in the Local settings table and `infra/local/.env.example`, with the mock's default GUID;
   - says that Compose passes it to `mock-idp` and builds the metadata URLs from it;
   - says that tools outside Compose read it from the instance's env file, the same file they read ports from, and call the tenant address;
   - gives the tenant address for `test-token` in the Bearer tokens bullet.
2. `TEMPLATE_USAGE.md`'s Compose example for the mock identity provider passes the setting.

## Dependencies

- Mock identity provider 0.4.0, done: the tenant and the tenant address (S03.12.1).

## Stories

### S02.11.1 Say how local tools learn the mock's tenant

As an application developer, I want the template to say where the mock's tenant is set and how local tools read it, so that my tests, loaders and examples ask the issuer my API trusts ([#27](https://github.com/supermanchris4/ai-app-template/issues/27)).

**Builds on:** [ADR-0004](../../adrs/0004-identity-and-authorisation-model.md).

**Acceptance criteria:** the Feature's acceptance criteria.
