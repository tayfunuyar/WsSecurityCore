# OSS Readiness Design

## Intent

Prepare WsSecurityCore for a genuine maintenance release and an honest Claude for Open Source application. The work must improve real user safety and project maintainability, not manufacture activity or engagement.

## Goals

- Publish the repository under the same MIT license already declared by the NuGet package.
- Remove known high-severity dependency advisories from the supported build.
- Prevent user-controlled SOAP values from producing malformed or injected XML.
- Make contribution, security reporting, CI, and release expectations clear.
- Publish a tested semantic release without inventing usage metrics.

## Non-goals

- Claiming Anthropic's numeric eligibility thresholds are met.
- Inflating stars, downloads, contributors, or dependent-project counts.
- Rewriting the public API or adding new WS-Security protocols.

## Constraints

- Keep `net8.0` as the target framework.
- Preserve the existing public API and NuGet package ID.
- Treat SAML token XML as an explicitly raw security token; escape ordinary credentials and parameter values.
- Validate action and parameter element names before envelope construction.

## Approach

Use a focused maintenance release: add regression tests first for XML escaping and invalid element names, then update the vulnerable XML cryptography dependency, modernize CI/release automation, add OSS governance documents, and remove tracked build artifacts. This is preferred over a documentation-only change because it delivers a substantive security improvement to existing NuGet users.

