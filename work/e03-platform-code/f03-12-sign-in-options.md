# F03.12 Sign-in options

Part of [E03 Platform code](README.md) in the [work plan](../README.md). An enabler Feature: the API platform's sign-in and access carry the tenant, can keep a session for the browsing session only, and sign client assertions as Entra ID now describes.

Raised as `ai-app-platform` issues [#70](https://github.com/supermanchris4/ai-app-platform/issues/70), [#71](https://github.com/supermanchris4/ai-app-platform/issues/71), [#73](https://github.com/supermanchris4/ai-app-platform/issues/73) and [#74](https://github.com/supermanchris4/ai-app-platform/issues/74).

## Benefits

- An application that keys people on tenant and object ID, or that wants a non-persistent session cookie, uses the platform's sign-in as it is.
- The client assertion follows Microsoft's current guidance before the first sign-in against Entra ID.

## Acceptance criteria

1. `AuthContext` carries the validated issuer and the tenant (`tid`), for a bearer token and a session, and the mock identity provider issues `tid`.
2. A setting, off by default, sends the session cookie without `Max-Age` or `Expires`.
3. `ClientCertificate.client_assertion` can sign with PS256 and name the certificate by `x5t#S256`.
4. The template's `50-auth.md` and `20-api-scaffold.md` describe each, and the packages' changelogs note them.

## Dependencies

- S03.12.1 needs an API platform release and a mock identity provider release together.
- S03.12.3 is shown to work only at the first sign-in against Entra ID.

## Stories

### S03.12.1 The tenant in the caller

As an application developer, I want the caller's tenant from the validated token, so that I key people on tenant and object ID without a second setting ([#70](https://github.com/supermanchris4/ai-app-platform/issues/70), [#71](https://github.com/supermanchris4/ai-app-platform/issues/71)).

**Builds on:** [ADR-0004](../../adrs/0004-identity-and-authorisation-model.md).

**Acceptance criteria:** the Feature's acceptance criterion 1, the mock identity provider's tenant settable and in its issuer's path as Entra ID has it.

### S03.12.2 A cookie for the browsing session only

As an application owner, I want the option of a session cookie that the browser keeps only while it is open, so that a sign-in need not outlast the browser ([#73](https://github.com/supermanchris4/ai-app-platform/issues/73)).

**Acceptance criteria:** the Feature's acceptance criterion 2; the server's own idle timeout, longest life and sign-out are unchanged.

### S03.12.3 PS256 client assertions

As an application owner, I want the client assertion signed as Entra ID's certificate-credentials page describes, so that sign-in keeps working as Microsoft tightens it ([#74](https://github.com/supermanchris4/ai-app-platform/issues/74)).

**Acceptance criteria:** the Feature's acceptance criterion 3, at least as an option; `aud` and `typ` stay as they are until Microsoft's page changes.
