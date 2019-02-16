# SwaggerAuthorizeAttribute

Annotation for different kinds of authorization. __NOTE: Annotation only! By itself
does not secure the method in any way!__

Sample usage:

```C#
[SwaggerAuthorize(AuthScheme.QueryApiKey)]
[FunctionName("SwaggerAuthorizeAttribute3")]
public static async Task<IActionResult> SwaggerAuthorizeAttribute3(
    [HttpTrigger(AuthorizationLevel.Anonymous, "get", Route = null)] HttpRequest req,
    ILogger log)
{
    return new OkResult();
}
```
