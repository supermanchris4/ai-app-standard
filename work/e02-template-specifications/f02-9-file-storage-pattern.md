# F02.9 Pattern for file storage

Part of [E02 Template specifications](README.md) in the [work plan](../README.md). An enabler Feature: the template says where an application's files are kept, how they are uploaded and downloaded, and the controls on them.

Raised as `ai-app-template` issue [#17](https://github.com/supermanchris4/ai-app-template/issues/17) by a team building on the template, which keeps files behind a storage port of its own for now.

## Benefits

- An application that takes uploads has a pattern that works with the platform's modules, rather than finding that neither route does.

## Acceptance criteria

1. The template's `21-api.md` and `12-aws-deployment.md` set one pattern, or say when to choose each:
   - uploads through the API, with the size limit, the web application firewall's body rule (the core rule set refuses a body over 8 KB), a scan before a file is released, and downloads as attachments; or
   - time-limited links to the bucket, with the Content Security Policy's `connect-src`, the bucket's CORS, a POST policy bounding size and type, an expiry of minutes, a scan before release (GuardDuty Malware Protection for S3 and its tag-based read rule), and a record of each link issued.
2. Where the pattern needs a module change, such as the web ACL's rule or a scanned bucket, it is planned in E03.

## Dependencies

- The platform's `web-acl`, `private-bucket` and `cdn-distribution` modules, as they are.

## Stories

### S02.9.1 Specify file storage

As an application owner whose users upload files, I want the template to say how files are stored and served, so that uploads work with the platform's modules and are scanned before anyone reads them ([#17](https://github.com/supermanchris4/ai-app-template/issues/17)).

**Builds on:** [ADR-0006](../../adrs/0006-ingress-and-exposure-model.md), [ADR-0019](../../adrs/0019-api-exposure.md).

**Acceptance criteria:** the Feature's acceptance criteria.
