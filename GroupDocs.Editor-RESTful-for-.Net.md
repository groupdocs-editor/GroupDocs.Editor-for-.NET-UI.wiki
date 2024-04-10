**Creating GroupDocs.Editor RestFul Service with ASP.NET Core Web API**

GroupDocs.Editor is a powerful document editing and manipulation API that developers can integrate into their applications. This guide will walk you through the process of setting up a GroupDocs.Editor RestFul Service using ASP.NET Core Web API.

Here's the step-by-step guide to creating a GroupDocs.Editor RestFul Service with ASP.NET Core Web API.

## 1. Setting up the ASP.NET Core Web API

Begin by creating a new ASP.NET Core Web API project with .NET 6 framework. Open your terminal or command prompt and execute the following commands:

```bash
dotnet new webapi -n GroupDocsEditorService
cd GroupDocsEditorService
```

## 2. Installing GroupDocs.Editor.UI.Api package

To integrate GroupDocs.Editor into your project, install the GroupDocs.Editor.UI.Api package. Run the following command in your terminal:

```bash
dotnet add package GroupDocs.Editor.UI.Api
```

## 3. Adding Controllers and Swagger

Add controllers for handling document editing requests and Swagger for API documentation. Update your startup code as follows:

```csharp
builder.Services.AddEditorControllers();
builder.Services.AddEditorSwagger();
builder.Services.AddEditor<AwsS3Storage>(builder.Configuration);
```

## 4. Feature Management

Utilize FeatureManagement to enable or disable parts of the Family formats supported by GroupDocs.Editor. Configure it as follows in your `appsettings.json` file:

```json
"FeatureManagement": {
    "WordProcessing": true,
    "LocalFile": true,
    "Pdf": true,
    "Presentation": true,
    "Spreadsheet": true,
    "Email": true
}
```

## 5. Configure the HTTP request pipeline

Configure the HTTP request pipeline to include Swagger UI in the development environment and map controllers. Update your startup code as follows:

```csharp
if (app.Environment.IsDevelopment())
{
    app.UseEditorSwaggerUI();
}

app.MapControllers();
```

## Conclusion

In this guide, we've covered the process of creating a GroupDocs.Editor RestFul Service with ASP.NET Core Web API. By following these steps, you can integrate GroupDocs.Editor into your application, providing powerful document editing capabilities. Utilizing FeatureManagement allows you to customize the supported formats based on your application's requirements. Additionally, Swagger provides convenient API documentation for easier integration and testing.

Feel free to explore further functionalities and customization options provided by GroupDocs.Editor to optimize your document editing service.