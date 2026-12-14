# Scope

**Project:** dotnet-api-client-template
**Last updated:** 2026-12-14

Fork owners replace this file with product scope after renaming placeholders ([TEMPLATE.md](TEMPLATE.md)).

---

## In Scope - template maintenance

- Packable sample SDK (`src/Acme.Client/`, `net8.0;net10.0`), tests, and optional `samples/Acme.Console/`.
- HTTP client patterns: `RestClient`, resource services, `AddAcmeClient` DI; skill `extend-api-client` for new operations.
- Consumer documentation scaffold under `docs/` and packed NuGet readme beside the client project.
- Governance and agent assets: `AGENTS.md`, `.agents/skills/`, `.cursor/rules/`, `.cursor/commands/`, `.cursor/settings.json`.
- CI, Dependabot, issue/PR templates, NuGet Trusted Publishing workflow, and long-lived scripts under `scripts/` (see [scripts/README.md](scripts/README.md)).
- Dev Container definition for .NET 10 with agent-oriented tooling.
- Optional em-dash CI workflow and one-time `scripts/remove-no-em-dash-ci.sh` scaffolding for forks.
- Maintainer runbooks under `plan/` (HTTP reference, release, PR policy, upstream manifest).
- Documentation that explains fork setup, contributing, and template sync (root markdown).

---

## Out of Scope

Do not implement without an explicit scope change.

- Server-side API implementation or undocumented upstream behaviour.
- Product features in the sample SDK beyond placeholders used to prove the template builds and packs.
- Default Aspire App Host or Spec Kit assets (forks may add per [TEMPLATE.md](TEMPLATE.md) optional sections).
- Ongoing maintenance of downstream product repositories (document sync paths only).
- Documenting remove scripts in `GOALS.md`, `SCOPE.md`, or ADRs (fork hygiene only; see [AGENTS.md](AGENTS.md)).

---

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-12-14 | Scope for API-client template maintenance vs fork product work | OSS governance port |
| (date) | Initial draft from dotnet-api-client-template | New repository |