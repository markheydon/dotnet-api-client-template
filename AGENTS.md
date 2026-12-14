# Agent Instructions

Repository-specific operating rules for AI coding agents.

## Core Context

Read before non-trivial changes:

- `GOALS.md`
- `SCOPE.md`
- `CONVENTIONS.md`
- `plan/API_HTTP_REFERENCE.md`
- `adr/` - ADR-0001 typed HTTP; ADR-0002 scope

## Language

UK English in documentation, comments, and user-facing text. Do not use the em dash (U+2014); see `CONVENTIONS.md` (Documentation).

## Tech Stack

- Library targets **.NET 8.0 and .NET 10.0** (`TargetFrameworks` on the client project).
- xUnit v3 with Microsoft.Testing.Platform; NSubstitute when mocks are required; built-in asserts only.
- `AddAcmeClient` + `IHttpClientFactory` per [ADR-0001](adr/adr-0001-typed-http-client-and-di.md).

## Skills

### Configuration inventory

[`.cursor/settings.json`](.cursor/settings.json) enables Cursor plugin bundles for **dotnet-agent-skills** (`dotnet`, `dotnet-test`, `dotnet-nuget`). Plugin skills load from the Cursor plugin cache, **not** from `.agents/skills/`. Do not pin `gitRef` in settings unless the user explicitly asks; unpinned entries track current skills from official .NET plugin sources.

| Source | In this repo |
| --- | --- |
| Project skills | [`.agents/skills/`](.agents/skills/) (authored in git) |
| .NET plugin bundles | `dotnet`, `dotnet-test`, `dotnet-nuget` |
| `dotnet-inspect` companion | Vendored [`.agents/skills/dotnet-inspect/`](.agents/skills/dotnet-inspect/) ([richlander/dotnet-inspect](https://github.com/richlander/dotnet-inspect)); separate from the Microsoft plugin bundles |

### Project skills

| Skill | Use when |
| --- | --- |
| `extend-api-client` | Adding documented API operations (models, services, tests, docs) |
| `create-architectural-decision-record` | Creating or major-updating an ADR |
| `project-documentation` | Diátaxis and project-aware docs (README, `docs/`, NuGet readme, placement) |
| `update-dependencies` | Updating dependency versions while respecting pinned SDK/TFM and framework-aligned release trains |
| `code-review` | PR or branch review before merge (see `.cursor/commands/loop-code-review.md`) |
| `implementation-guardrails` | Non-trivial SDK work, refactors, analyzer/build fixes - root-cause and proportionality discipline |
| `dotnet-inspect` | Evidence-first .NET package and API investigation |

### Precedence (repository guidance wins)

| Topic | Use first | Plugin skill only when |
| --- | --- | --- |
| HTTP client surface | `extend-api-client` + ADRs | `csharp-refactoring`, `dotnet-breaking-changes` for mechanical API changes |
| Implementation / architecture | `implementation-guardrails` + ADRs | `csharp-refactoring`, `csharp-expert`, `msbuild` for mechanical or build-specific work |
| Pre-merge review | `code-review` | - |
| Tests | `CONVENTIONS.md`, `.cursor/rules/testing.mdc` | `run-tests`, `platform-detection`, `code-testing`, `test-gap-analysis`; not `writing-mstest-tests` |
| NuGet / CPM | Explicit user approval in this file for add/remove packages; version bumps follow `update-dependencies` | `convert-to-cpm` for CPM structure only |

### Curated plugin routing

| Skill or bundle | Use when |
| --- | --- |
| `run-tests` | Choosing correct `dotnet test` / MTP flags for this solution |
| `platform-detection` | Uncertain test platform before running or filtering |
| `code-testing` | Writing or repairing xUnit tests (respect repo assert and mock rules) |
| `test-gap-analysis` | Checking whether tests would catch a production change |
| `csharp-refactoring` | Behaviour-preserving refactors (pair with `dotnet-breaking-changes` if public API) |
| `msbuild` | Build failures, targets, binlogs (not routine feature work) |
| `convert-to-cpm` | Central package management changes |

### Central package management

Do not add or remove NuGet packages unless the user has explicitly instructed that work. When implementation **does** introduce packages, or when you are explicitly maintaining central versions:

- Add package versions only in `Directory.Packages.props`.
- Pin each newly introduced package at the **latest stable version** available when it is added, using the [`update-dependencies`](.agents/skills/update-dependencies/SKILL.md) skill for train-aware version selection (do not treat `dotnet package list --outdated` alone as sufficient; it reports feed-wide latest including incompatible trains).
- After version changes, run the full test suite and the pull request verification commands in this file.

## Task Routing

- **Code** (`src/`, `tests/`, `samples/`): `CONVENTIONS.md` and `extend-api-client` when adding API surface.
- **Documentation** (`**/*.md` except `adr/`): `project-documentation` skill.
- **ADRs** (`adr/*.md`): ADR skill only.
- **Template governance sync** (downstream forks only): [sync-from-oss-template.md](.cursor/commands/sync-from-oss-template.md) when aligning with [csharp-oss-template](https://github.com/markheydon/csharp-oss-template) `main`.

## Not allowed without explicit instruction

- Add or remove NuGet packages (except updating central versions in `Directory.Packages.props` when the user explicitly asks you to maintain dependencies).
- Modify CI/CD behaviour.
- Commit secrets or API keys.

## Pull request workflow

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).

Before opening a PR:

```bash
bash scripts/verify-no-em-dash.sh
dotnet format Repo.slnx --verify-no-changes
dotnet build Repo.slnx -c Release -warnaserror
dotnet test Repo.slnx -c Release --no-build
```

Title shape: `[Type] Imperative summary (#NNN)` with labels from [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

All agent-authored pull requests require human review before merge.

## Template variants

| Template | Repository |
| --- | --- |
| Generic C# OSS scaffold | [csharp-oss-template](https://github.com/markheydon/csharp-oss-template) |
| HTTP client SDK (this scaffold) | [dotnet-api-client-template](https://github.com/markheydon/dotnet-api-client-template) |

For optional AppHost or Spec Kit tooling, see [TEMPLATE.md](TEMPLATE.md); they are usually unnecessary for a thin SDK. Shared governance tiers: [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md).

## Optional workflow removal

The `scripts/remove-no-em-dash-ci.sh` script is **one-time fork scaffolding**. See [`scripts/README.md`](scripts/README.md) and [`TEMPLATE.md`](TEMPLATE.md).

**In a downstream product repo:** when the user does not want the em-dash CI workflow, run the script once, then delete it and trim doc references. Do not describe remove scripts in `GOALS.md`, `SCOPE.md`, or ADRs.

### Em dash CI rule

```bash
bash scripts/remove-no-em-dash-ci.sh
```

Or delete [`.github/workflows/no-em-dash.yml`](.github/workflows/no-em-dash.yml) manually.