# GroupDocs.Editor.UI Document Editor (Angular+ASP.NET Core+AWS)

This wiki page provides a guide for setting up the GroupDocs.Editor.UI Document Editor using Angular for the frontend, ASP.NET Core for the backend, and AWS for storage.

## Prerequisites
- Visual Studio or Visual Studio Code
- .NET SDK
- Node.js and npm
- AWS account

## Steps

### 1. Setup Angular project with ASP.NET Core
Follow the steps outlined in [ASP.NET Core SPA with Angular template](https://learn.microsoft.com/en-us/aspnet/core/client-side/spa/angular?view=aspnetcore-7.0&tabs=visual-studio) to create a new Angular project with ASP.NET Core.

### 2. Install GroupDocs.Editor.UI.Api package
Use the following command to add the GroupDocs.Editor.UI.Api package to your ASP.NET Core project:

```bash
dotnet add package GroupDocs.Editor.UI.Api
```

### 3. Modify appsettings.Development.json
Update your `appsettings.Development.json` file to include license options for GroupDocs.Editor.UI. Add the following configuration:

```json
{
  "LicenseOptions": {
    "Type": 1,
    "Source": "https://docs.groupdocs.com/editor/net/licensing-and-subscription/"
  }
}
```

where `LicenseOptions.Type` corresponds to the type of license source. In this case, it's `1` for a remote URL.

### 4. Add Controllers and Swagger
In your ASP.NET Core startup file (typically `Startup.cs`), add the following services for GroupDocs.Editor.UI:

```csharp
builder.Services.AddEditorControllers();
builder.Services.AddEditorSwagger();
builder.Services.AddEditor<AwsS3Storage>(builder.Configuration);
```

### 5. Configure AWS S3 Storage
Implement the `AwsS3Storage` class for storing documents in AWS S3. You'll need to configure AWS credentials and the S3 bucket to use for storage.

### 6. Integration with Angular
Integrate the backend APIs with your Angular frontend. Use HTTP requests to communicate with the backend for document editing functionalities.

### 7. Testing
Test the application thoroughly to ensure proper integration between the frontend, backend, and AWS S3 storage.

### 8. Deployment
Deploy your Angular+ASP.NET Core application to your preferred hosting environment. Ensure that AWS credentials are properly configured for accessing S3 storage in the production environment.

## Conclusion
By following these steps, you should have successfully set up the GroupDocs.Editor.UI Document Editor using Angular for the frontend, ASP.NET Core for the backend, and AWS for storage. Make sure to refer to the official documentation for more detailed information and troubleshooting tips.