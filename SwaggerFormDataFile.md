# SwaggerFormDataFileAttribute

Indicates that the request body of this method is a file (multipart/form-data).

Example usage:

```C#
[SwaggerFormDataFile(true, "file", "Description")]
[SwaggerFormData("text", false, typeof(string), "Description")]
[SwaggerFormData("number", false, typeof(int), "Description")]
[Consumes("multipart/form-data")]
[FunctionName("MultipartFormUploadAnnotation")]
public static async Task<IActionResult> MultipartFormUploadAnnotation([HttpTrigger(
    AuthorizationLevel.Anonymous, "post", Route = null)] HttpRequest req,
    ILogger log)
{
    log.LogInformation("Triggered");

    var formData = await MultipartFormReader.Read(req);
    return new OkObjectResult(formData);

}
```
