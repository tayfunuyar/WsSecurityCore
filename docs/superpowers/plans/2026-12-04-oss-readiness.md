# WsSecurityCore OSS Readiness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship a secure, verifiable WsSecurityCore maintenance release and prepare truthful evidence for the Claude for Open Source application.

**Architecture:** Preserve the package API while hardening SOAP envelope construction at its single boundary. Repository, CI, dependency, and release hygiene are handled as separate reviewable tasks.

**Tech Stack:** .NET 8, C#, xUnit, GitHub Actions, NuGet

**Spec:** `docs/superpowers/specs/2026-12-04-oss-readiness-design.md`

## Global Constraints

- Keep `net8.0`, the `WsSecurityCore` package ID, and existing public interfaces.
- Use only verified GitHub and NuGet metrics in application copy.
- Do not change raw SAML-token behavior.

## Review Focus

- XML metacharacters in credentials and parameter values must remain data, not markup.
- Invalid action and parameter element names must fail before an HTTP request is sent.
- The dependency audit must report no known vulnerable package in the resolved graph.
- The release workflow must never publish on an ordinary push or pull request.
- The package must contain its README and expose the MIT license expression.

---

### Task 1: SOAP XML hardening

**Files:**
- Modify: `WsSecurityCore.Tests/SoapServiceTests.cs`
- Modify: `WsSecurityCore/SoapService.cs`

**Interfaces:**
- Consumes: existing `ISoapService.SendSoapRequestAsync(WsSoapRequest, CancellationToken)`.
- Produces: the same API with escaped text values and validated XML element names.

- [ ] Add tests proving credential and parameter values are escaped and invalid names are rejected.
- [ ] Run the focused tests and verify they fail for the unsafe behavior.
- [ ] Add minimal escaping and XML-name validation in `SoapService`.
- [ ] Run the focused tests and full suite with `DOTNET_ROLL_FORWARD=Major`.
- [ ] Commit the security fix.

### Task 2: Dependency and automation maintenance

**Files:**
- Modify: `WsSecurityCore/WsSecurityCore.csproj`
- Modify: `.github/workflows/dotnet.yml`

**Interfaces:**
- Consumes: NuGet restore and GitHub release events.
- Produces: a clean dependency audit and explicit semantic-version package publishing.

- [ ] Upgrade `System.Security.Cryptography.Xml` to a patched stable version compatible with `net8.0`.
- [ ] Modernize GitHub Actions and make releases use an explicit semantic version.
- [ ] Run restore, build, tests, package inspection, and vulnerable-package audit.
- [ ] Commit dependency and automation maintenance.

### Task 3: Open-source project hygiene

**Files:**
- Create: `LICENSE`
- Create: `CONTRIBUTING.md`
- Create: `SECURITY.md`
- Create: `CHANGELOG.md`
- Modify: `README.md`
- Delete: tracked `bin/`, `obj/`, `.nupkg`, and `nuget.exe` artifacts.

**Interfaces:**
- Consumes: existing repository and NuGet metadata.
- Produces: an MIT-licensed, contributor-ready repository and v2.1.0 release notes.

- [ ] Add MIT license and concise contribution/security policies.
- [ ] Update README with accurate scope, support status, badges, and links.
- [ ] Remove generated artifacts already covered by `.gitignore`.
- [ ] Run the full verification suite and package inspection.
- [ ] Commit OSS hygiene.

### Task 4: Publish and prepare application

**Files:**
- No source changes expected.

**Interfaces:**
- Consumes: verified branch, v2.1.0 release, GitHub and NuGet metrics.
- Produces: public release evidence and a completed-but-not-yet-submitted Anthropic form.

- [ ] Review the complete diff and address Critical/Important findings.
- [ ] Push the branch, merge it, and create `v2.1.0` only after verification.
- [ ] Confirm the NuGet publication and refresh verified download totals.
- [ ] Fill the Claude for Open Source form using only verified facts.
- [ ] Present the final application text and request confirmation immediately before Submit.

