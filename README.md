# drug-dictionary-api
NCI Drug Dictionary API

## Prerequisites

- .NET 10 SDK to build and test locally. `global.json` allows newer .NET 10 SDK feature bands.
- Access to the NCI GitHub NuGet feed; see [integration test setup](integration-tests/README.md).
- Docker for the integration test environment.

Deployment hosts must have the .NET 10 ASP.NET Core runtime installed before deploying this API. IIS hosts require the .NET 10 Hosting Bundle.
