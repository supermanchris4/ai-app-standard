# F02.10 Pattern for a security log

Part of [E02 Template specifications](README.md) in the [work plan](../README.md). An enabler Feature: the template says which security events an application records, with whom they concern, where they are kept apart from the application log, and how they are protected.

Raised as `ai-app-template` issue [#18](https://github.com/supermanchris4/ai-app-template/issues/18) by a team building on the template. The template keeps subject identifiers out of the logs, so a failed sign-in or refused permission names nobody, while OWASP's Logging Cheat Sheet and ASVS 5.0 (16.3.1, 16.3.2, 16.4.2, 16.4.3) ask for these events with the user's identity, protected from change and sent to a separate system.

## Benefits

- An application meets ASVS's security logging requirements the same way as every other, without putting personal identifiers in its application log.

## Acceptance criteria

1. The template's `20-api-scaffold.md` or a new specification sets:
   - the events (failed sign-in, refused permission, a change of roles), in OWASP's logging vocabulary;
   - their fields: who, by object ID alone; what; when; where;
   - where they are written in AWS: a log group of their own, since retention, key and access are set per log group;
   - who may read them, and for how long they are kept;
   - how they are kept from change: the task's role appends only, with an archive outside the account where the organisation has one.
2. It builds on the API platform's `on_auth_refused` hook (API 0.11.0), which gives each refusal's reason and caller.
3. What the platform's Terraform modules need for it, such as the log group and the task role's permission, is planned in E03.

## Dependencies

- API platform 0.11.0, done: `RefusalReason` and `on_auth_refused`.

## Stories

### S02.10.1 Specify the security log

As an application owner, I want the template to say how security events are recorded apart from the application log, so that they name who acted and cannot be changed ([#18](https://github.com/supermanchris4/ai-app-template/issues/18)).

**Builds on:** [ADR-0016](../../adrs/0016-observability.md), [ADR-0004](../../adrs/0004-identity-and-authorisation-model.md).

**Acceptance criteria:** the Feature's acceptance criteria.
