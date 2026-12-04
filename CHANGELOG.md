# Changelog

All notable changes to WsSecurityCore are documented here.

## [2.1.0] - 2026-12-04

### Security

- Escape usernames, passwords, and SOAP parameter values before building XML.
- Reject invalid action and parameter XML element names before sending a request.
- Update `System.Security.Cryptography.Xml` to a patched stable release and verify that the resolved dependency graph has no known vulnerabilities reported by NuGet.

### Changed

- Modernize GitHub Actions and use explicit semantic versions for NuGet releases.
- Add the MIT license, contribution guidelines, and a private security-reporting policy.
- Remove generated build outputs and bundled tooling from version control.

## [2.0.0] - 2025-05-17

- Target .NET 8.
- Add async requests, dependency injection, retry configuration, logging, X.509 signing, nonce, timestamp, and SAML-token support.

[2.1.0]: https://github.com/tayfunuyar/WsSecurityCore/compare/2.0.20250517.14...v2.1.0
[2.0.0]: https://github.com/tayfunuyar/WsSecurityCore/releases/tag/2.0.0

