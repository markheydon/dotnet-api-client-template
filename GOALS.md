# Goals

**Project:** dotnet-api-client-template (HTTP API client SDK GitHub template)
**Owner:** Mark Heydon
**Last updated:** 2026-12-14

Forks should rename this file and replace the body with product goals. See [TEMPLATE.md](TEMPLATE.md).

---

## Why This Exists

Provide a repeatable starting point for unofficial **.NET HTTP API client** libraries: typed `HttpClient` and DI registration, multi-target SDK (`net8.0` and `net10.0`), tests, NuGet packaging with Trusted Publishing, GitHub Pages consumer docs, and agent-operable governance aligned with [csharp-oss-template](https://github.com/markheydon/csharp-oss-template).

---

## Documentation audience

| Reader | Primary entry |
| --- | --- |
| Evaluators and new contributors | [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md) |
| Teams forking the template | [TEMPLATE.md](TEMPLATE.md) |
| Library integrators (consumer site) | [`docs/`](docs/) on GitHub Pages |
| NuGet.org package page readers | `src/Acme.Client/README.md` (packed readme) |
| Coding agents | [AGENTS.md](AGENTS.md), [CONVENTIONS.md](CONVENTIONS.md) |
| Maintainers | [plan/](plan/) (HTTP map, release, PR policy) |
| Downstream repos aligning shared governance | [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md), [sync-from-oss-template](.cursor/commands/sync-from-oss-template.md) |

---

## Goals for this template

- **G1:** Keep a green sample SDK (`Acme.Client`, `Repo.slnx`) on .NET 8 and 10 with xUnit v3, example `Status` operation, and release workflow scaffolding.
- **G2:** Maintain agent-operable governance (skills including `extend-api-client` and `update-dependencies`, rules, verification commands in [AGENTS.md](AGENTS.md)).
- **G3:** Stay aligned with shared tiers from [csharp-oss-template](https://github.com/markheydon/csharp-oss-template) `main` and publish the downstream manifest in [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md).

---

## Success Looks Like

- CI passes on `main` for build, test, format, and documentation style checks.
- A new fork can follow [TEMPLATE.md](TEMPLATE.md), rename placeholders, and ship a NuGet package without restructuring the repo.
- Agents and humans find HTTP client rules in [AGENTS.md](AGENTS.md), [plan/API_HTTP_REFERENCE.md](plan/API_HTTP_REFERENCE.md), and ADRs.

---

## Kill Criteria

Not applicable for the template source repository. Fork owners define product kill criteria in their own `GOALS.md`.

---

## What This Is NOT For

(See also: [SCOPE.md](SCOPE.md))

- Generic application or Blazor scaffolds without a packable HTTP client ([csharp-oss-template](https://github.com/markheydon/csharp-oss-template)).
- Aspire, Spec Kit, or large product stacks as defaults ([csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full)).
- Implementing the upstream API server in this repository.

---

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-12-14 | Template-source goals and documentation audience | OSS governance port |
| (date) | Initial draft from dotnet-api-client-template | New repository |