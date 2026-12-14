# .NET API client SDK template

GitHub template for unofficial **HTTP API client** packages: typed `HttpClient`, `AddAcmeClient`, `RestClient` invariants, NuGet readme beside the `.csproj`, GitHub Pages docs, sample console, and Trusted Publishing release workflow.

**Generic OSS repo (Blazor, libraries without NuGet)?** Use [csharp-oss-template](https://github.com/markheydon/csharp-oss-template).

**Setup:** [TEMPLATE.md](TEMPLATE.md)

## Quick start

In a dev environment with the .NET 10 SDK (and .NET 8 for multi-target builds), or inside the [Dev Container](.devcontainer/devcontainer.json):

```bash
dotnet build Repo.slnx -c Release -warnaserror
dotnet test Repo.slnx -c Release --no-build
```

## Repository layout

| Path | Purpose |
|------|---------|
| `GOALS.md`, `SCOPE.md`, `CONVENTIONS.md` | Context for this template (forks replace goals/scope for their product) |
| `AGENTS.md` | Operating rules for coding agents |
| `CONTRIBUTING.md` | Verify commands and pull request expectations |
| `TEMPLATE.md` | Post-fork setup checklist |
| `.agents/skills/` | Agent Skills (`SKILL.md` per folder), including `extend-api-client` and `update-dependencies` |
| `.cursor/rules/`, `.cursor/commands/` | Cursor rules and commands (`update-dependabot`, `sync-from-oss-template` for downstream alignment) |
| `.devcontainer/` | Dev Container for local VS Code / GitHub Codespaces |
| `scripts/verify-no-em-dash.sh`, `scripts/README.md` | Documentation style check; script scaffolding notes |
| `plan/TEMPLATE_UPSTREAM.md` | Downstream sync manifest (shared governance from [csharp-oss-template](https://github.com/markheydon/csharp-oss-template)) |
| `src/Acme.Client/` | Packable SDK (`net8.0` + `net10.0`) |
| `samples/Acme.Console/` | Optional live smoke sample |
| `docs/` | Consumer documentation scaffold ([index](docs/README.md), GitHub Pages) |
| `plan/` | Maintainer HTTP map, release, and PR policy |
| `adr/` | Architectural decision records |

Private repositories can use the same layout; see [TEMPLATE.md](TEMPLATE.md) (section 9).

## Reference implementation

[dns-check-dotnet](https://github.com/markheydon/dns-check-dotnet) - production client built from these patterns.

## Licence

MIT - see [LICENSE](LICENSE).
