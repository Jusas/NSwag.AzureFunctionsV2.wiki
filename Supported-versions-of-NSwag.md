# NSwag Core version compatibility

NSwag.AzureFunctionsV2 is built as a Swagger Generator implementation on top of NSwag.Core and NSwag.SwaggerGeneration packages and it's important to note that these projects aren't necessarily updated in sync.

The shield on top of the main project readme tells you the version of NSwag that the current version of NSwag.AzureFunctionsV2 has been developed and tested with. Most of the time however the latest 12.0.xx patch versions should be compatible though, but it is possible that a public API change in the NSwag projects slips in to a patch version and breaks something.