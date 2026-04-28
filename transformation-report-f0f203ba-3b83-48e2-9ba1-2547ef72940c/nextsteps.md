# Next Steps

## Issues resolved
- Transformed Bookstore.Domain.csproj to net8.0
- Transformed Bookstore.Data.csproj to net8.0
- Transformed Bookstore.Web.csproj to net8.0
- Transformed Bookstore.Cdk.csproj to net8.0
- Transformed Bookstore.Domain.Tests.csproj to net8.0

## Overview

The transformation appears to have completed successfully. No build errors were detected across any of the projects in the solution:

- `Bookstore.Data`
- `Bookstore.Domain.Tests`
- `Bookstore.Cdk`
- `Bookstore.Web`
- `Bookstore.Domain`

The following steps outline how to validate, test, and deploy the migrated solution.

---

## 1. Restore Dependencies

Run a full NuGet package restore to ensure all dependencies are resolved correctly in the new target framework.

```bash
dotnet restore
```

Review the output for any warnings related to package compatibility or deprecated packages that may need to be updated.

---

## 2. Build the Entire Solution

Perform a full solution build to confirm there are no compilation issues.

```bash
dotnet build --configuration Release
```

Address any warnings that surface during the build, particularly those related to nullable reference types or obsolete APIs, as these can indicate areas of the code that may behave differently under cross-platform .NET.

---

## 3. Run the Unit Tests

Execute the test project to verify that existing business logic behaves as expected after the migration.

```bash
dotnet test app/Bookstore.Domain.Tests/Bookstore.Domain.Tests.csproj --configuration Release --verbosity normal
```

- Review any failing tests carefully. Failures may indicate behavioral differences between .NET Framework and cross-platform .NET.
- Pay particular attention to tests covering data access logic in `Bookstore.Data` and domain logic in `Bookstore.Domain`, as these layers are most likely to be affected by framework differences.

---

## 4. Validate the Data Layer

Open `Bookstore.Data` and review the following:

- **Entity Framework or data access libraries**: Confirm that any ORM packages (e.g., Entity Framework Core) are the correct cross-platform versions. Legacy `System.Data.Entity` (EF6) references must be replaced with `Microsoft.EntityFrameworkCore` equivalents.
- **Connection strings**: Verify that connection strings in configuration files are compatible with the target database and environment.
- **Migrations**: If using Entity Framework Core, ensure migrations are up to date by running:

```bash
dotnet ef migrations list --project app/Bookstore.Data
```

---

## 5. Validate the Web Project

Run the `Bookstore.Web` project locally to confirm it starts and serves requests correctly.

```bash
dotnet run --project app/Bookstore.Web/Bookstore.Web.csproj --configuration Release
```

- Check that all middleware, routing, and configuration (e.g., `appsettings.json`) load correctly.
- If the project previously used `System.Web` or relied on `Global.asax`, confirm those have been fully replaced with ASP.NET Core equivalents such as `Program.cs` and `Startup.cs` (or the minimal hosting model).
- Test key application routes manually in a browser or via a tool such as `curl` to confirm expected responses.

---

## 6. Validate the CDK Project

Review `Bookstore.Cdk` to ensure any infrastructure definitions are consistent with the updated application configuration, such as environment variables, ports, and runtime targets.

---

## 7. Check for Platform-Specific Code

Search the solution for any APIs that are Windows-specific and may not function correctly on Linux or macOS if cross-platform support is required.

```bash
grep -rn "Registry\|System.Drawing\|System.Web\|PlatformInvoke\|DllImport" app/
```

Any matches should be reviewed and replaced with cross-platform alternatives where necessary.

---

## 8. Review Configuration Files

- Confirm `appsettings.json` and any environment-specific variants (`appsettings.Development.json`, etc.) contain the correct values.
- Ensure secrets are not hardcoded and are managed via environment variables or the .NET Secret Manager.

```bash
dotnet user-secrets list --project app/Bookstore.Web/Bookstore.Web.csproj
```

---

## 9. Publish the Application

Once validation is complete, publish the application to confirm the output is correct.

```bash
dotnet publish app/Bookstore.Web/Bookstore.Web.csproj --configuration Release --output ./publish
```

Review the contents of the `./publish` directory to ensure all required files, static assets, and configuration files are present before deploying to the target environment.