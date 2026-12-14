# Getting started

## Install

```bash
dotnet add package Acme.Client
```

## Register the client

In applications using dependency injection:

```csharp
using Acme.Client;
using Acme.Client.DependencyInjection;
using Acme.Client.Models;

HostApplicationBuilder builder = Host.CreateApplicationBuilder(args);

builder.Services.AddAcmeClient(options =>
{
    options.ApiKey = builder.Configuration["Acme:ApiKey"];
    // Optional: override https://api.example.com/v1/
    options.BaseAddress = new Uri("https://api.example.com/v1/");
});

// Resolve AcmeClient from DI (for example in a hosted service or minimal API endpoint).
```

For console tools, build a small `ServiceCollection`, call `AddAcmeClient`, and resolve `AcmeClient` from the provider. See [`samples/Acme.Console`](../samples/Acme.Console/Program.cs).

### Tests and advanced scenarios

Inject a test `HttpClient` backed by a custom `HttpMessageHandler`:

```csharp
using HttpClient httpClient = new(handler);
AcmeClient client = new(httpClient, apiKey: "test-api-key");
```

The repository's unit tests use an internal `QueuedHttpMessageHandler` in `tests/Acme.Client.Tests/TestSupport/` as a reference pattern.

## Example calls

```csharp
StatusResponse status = await client.Status.GetAsync();
Console.WriteLine(status.Status ?? "(null)");
```

See [authentication.md](authentication.md) for API keys and [api-coverage.md](api-coverage.md) for the operation list. Maintainer mapping lives in [plan/API_HTTP_REFERENCE.md](../plan/API_HTTP_REFERENCE.md).