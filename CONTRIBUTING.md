# Contributing

Thank you for helping improve WsSecurityCore.

## Before opening a change

- Search existing issues and open a focused issue for behavioral changes.
- Never include production credentials, private certificates, or real SOAP payloads containing sensitive data.
- Keep the public API compatible unless the change is explicitly proposed as a major version.

## Development

Requirements: the .NET 8 SDK or newer.

```bash
dotnet restore
dotnet build --configuration Release
dotnet test --configuration Release
dotnet list WsSecurityCore/WsSecurityCore.csproj package --vulnerable --include-transitive
```

Add or update tests for every behavior change. Pull requests should explain the interoperability problem being solved, the WS-Security profile involved, and any compatibility implications.

By submitting a contribution, you agree that it is licensed under the repository's MIT License.

