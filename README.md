# Ever Gauzy C# SDK

Official C# SDK for the [Ever Gauzy](https://gauzy.co) API, auto-generated using [Microsoft Kiota](https://learn.microsoft.com/en-us/openapi/kiota/).

## Installation

```bash
dotnet add package Ever.Gauzy.Sdk
```

## Quick Start

```csharp
using Ever.Gauzy.Sdk;
using Microsoft.Kiota.Http.HttpClientLibrary;
using Microsoft.Kiota.Abstractions.Authentication;

// Create the API client
var authProvider = new AnonymousAuthenticationProvider();
var adapter = new HttpClientRequestAdapter(authProvider)
{
    BaseUrl = "https://api.gauzy.co"
};
var client = new EverGauzyApiClient(adapter);

// Example: List employees
var employees = await client.Api.Employee.GetAsync();
```

## Authentication

The Gauzy API supports multiple authentication methods:

- **Bearer Token (JWT)**: For user-authenticated requests
- **API Key**: Via `X-API-Key` header
- **OAuth2**: Authorization code flow

## API Documentation

- **Swagger UI**: https://api.gauzy.co/swg
- **Scalar Docs**: https://api.gauzy.co/docs
- **OpenAPI Spec**: https://api.gauzy.co/swg-json

## Development

```bash
git clone https://github.com/ever-co/ever-gauzy-sdk-csharp.git
cd ever-gauzy-sdk-csharp
dotnet build
dotnet test
```

## SDK Generation

This SDK is auto-generated from the Ever Gauzy OpenAPI specification using Microsoft Kiota.
To regenerate, trigger the "Generate SDK" GitHub Action workflow.

## License

This project is licensed under the [AGPL-3.0](LICENSE) license.

## Links

- [Ever Gauzy](https://gauzy.co)
- [API Documentation](https://docs.gauzy.co)
- [GitHub](https://github.com/ever-co/ever-gauzy)
