# Upstream sync manifest (API client SDK template)

Canonical source for **shared OSS governance** alignment: [markheydon/csharp-oss-template](https://github.com/markheydon/csharp-oss-template) branch **`main`**. The [full template](https://github.com/markheydon/csharp-oss-template-full) refreshes the basic variant; this repository carries library-specific assets plus the same shared tiers for downstream HTTP client forks.

Use [`.cursor/commands/sync-from-oss-template.md`](../.cursor/commands/sync-from-oss-template.md) in a product repo to apply this manifest.

## Tier A - copy verbatim when present downstream

Replace with upstream `main` unless the path does not apply (ecosystem absent).

| Path |
| --- |
| `.cursor/commands/update-dependabot.md` |
| `.cursor/commands/sync-from-oss-template.md` |
| `.cursor/commands/loop-code-review.md` |
| `.agents/skills/update-dependencies/**` |
| `.cursor/rules/skills-location.mdc` |
| `scripts/verify-no-em-dash.sh` |
| `scripts/README.md` |
| `plan/LABEL_STRATEGY.md` |
| `plan/PULL_REQUEST_POLICY.md` |
| `plan/TEMPLATE_UPSTREAM.md` |

After copying commands that mention `Repo.slnx`, preserve the **downstream** solution file name. Merge this manifest's **Tier C** extensions into `plan/TEMPLATE_UPSTREAM.md` when syncing into an API-client fork.

## Tier B - merge selectively

Port template-shaped blocks; keep product-specific skills, prose, and extra plugins.

| Path | Merge focus |
| --- | --- |
| `AGENTS.md` | Skills tables, precedence, CPM, template scaffolding rules, PR workflow; **preserve** `extend-api-client` and HTTP-client precedence rows |
| `CONVENTIONS.md` | Shared sections only when downstream has not intentionally diverged; **preserve** library layout, multi-TFM, and NuGet readme placement |
| `.cursor/settings.json` | Add missing plugin bundles; do not remove product-only plugins |

## Tier C - do not overwrite

Report drift unless the user explicitly asks.

| Path |
| --- |
| `GOALS.md`, `SCOPE.md` |
| `README.md` (product body) |
| `src/`, `tests/`, `samples/` |
| Root solution and project names |
| `adr/` |
| `docs/` (consumer GitHub Pages content) |
| `plan/API_HTTP_REFERENCE.md`, `plan/RELEASE.md` |
| `.github/workflows/release.yml` and other library-specific workflows |
| Product-only `.agents/skills/` (`extend-api-client`, customised `code-review`, `implementation-guardrails`, `project-documentation`, `dotnet-inspect`) |

## Tier D - regenerate

| Path | Method |
| --- | --- |
| `.github/dependabot.yml` | Follow [update-dependabot](../.cursor/commands/update-dependabot.md); respect downstream ecosystems and `gh label list` |

## Tier E - hygiene (optional, user confirms)

When em-dash CI decisions are final in a product repo: delete `scripts/remove-no-em-dash-ci.sh` and trim doc references per [scripts/README.md](../scripts/README.md).