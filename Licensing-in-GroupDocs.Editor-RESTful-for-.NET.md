# Licensing in GroupDocs.Editor RESTful for .NET

After configuring file storage options in your GroupDocs.Editor RESTful service, the next crucial step is licensing. Proper licensing ensures that your application operates within the legal boundaries and unlocks the full potential of GroupDocs.Editor. In this article, we will discuss how to set up licensing in GroupDocs.Editor RESTful for .NET.

## Setting up Licensing

To begin, you need to obtain a license for GroupDocs.Editor. You can acquire a license from GroupDocs website or through authorized resellers. Once you have the license, you can proceed with configuring it in your application.

## Adding License Configuration to appsettings.json

To configure the license in your ASP.NET Core Web API project, add the following configuration to your `appsettings.json` file:

```json
{
  "LicenseOptions": {
    "Type": 1,
    "Source": "https://docs.groupdocs.com/editor/net/licensing-and-subscription/"
  }
}
```

In this configuration:

- `Type`: Specifies the type of license source. You have three options:
  - `0`: LocalPath - The license stored locally.
  - `1`: RemoteUrl - The license stored remotely, and you should read it by URL.
  - `2`: Base64 - The license stored as a base64 string.
- `Source`: Specifies the source from where the license should be obtained. In this example, it's a URL where you can find more information about licensing and subscription options.

## Applying the License

After adding the license configuration, you need to apply the license within your application. Depending on the type of license source specified in the configuration, you will apply the license accordingly.

### Conclusion

Configuring licensing in GroupDocs.Editor RESTful for .NET is essential for ensuring compliance with legal requirements and unlocking the full functionality of the API. By following the steps outlined in this article and obtaining a valid license, you can seamlessly integrate GroupDocs.Editor into your application and leverage its powerful document editing capabilities.

For more detailed information on licensing and subscription options, refer to the [GroupDocs.Editor documentation](https://docs.groupdocs.com/editor/net/licensing-and-subscription/).