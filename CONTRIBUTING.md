# Contributing

This repository is the **HTTP API client SDK** GitHub template. Shared OSS governance aligns with [csharp-oss-template](https://github.com/markheydon/csharp-oss-template); see [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md).

The `scripts/remove-no-em-dash-ci.sh` script is **template scaffolding** for forks. Downstream product repos should delete it after use; see [scripts/README.md](scripts/README.md).

Read [GOALS.md](GOALS.md), [SCOPE.md](SCOPE.md), [CONVENTIONS.md](CONVENTIONS.md), and [VERSIONING.md](VERSIONING.md).

## Template maintainers (this repository)

Shared governance tiers and paths to port from [csharp-oss-template](https://github.com/markheydon/csharp-oss-template) `main` are listed in [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md). Product forks use [.cursor/commands/sync-from-oss-template.md](.cursor/commands/sync-from-oss-template.md).

## Development

```bash
bash scripts/verify-no-em-dash.sh
dotnet format Repo.slnx --verify-no-changes
dotnet build Repo.slnx -c Release -warnaserror
dotnet test Repo.slnx -c Release --no-build
```

For documentation-only or mixed changes, run `bash scripts/verify-no-em-dash.sh` to guard against em dashes in product-scope markdown.

## Pull requests

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

By participating, you agree to [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
