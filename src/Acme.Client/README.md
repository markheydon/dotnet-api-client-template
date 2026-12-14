# Acme.Client

Replace with your unofficial .NET API client summary.

## Install

```bash
dotnet add package Acme.Client
```

## Quick example

```csharp
using Acme.Client;
using Acme.Client.DependencyInjection;

builder.Services.AddAcmeClient(options => options.ApiKey = "your-api-key");

AcmeClient client = /* resolve from DI */;
var status = await client.Status.GetAsync();
```

## Documentation

Consumer guides: configure GitHub Pages from `docs/` and set `PackageProjectUrl` in the `.csproj`. While using this template, see the [docs scaffold](../../docs/) and [TEMPLATE.md](../../TEMPLATE.md).

Source (after fork): replace with your repository URL.
