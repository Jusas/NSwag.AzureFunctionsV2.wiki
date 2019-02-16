# SwaggerQueryParameterAttribute

Indicates that a query parameter with the given name must or can be present in
the request query parameters.

Example usage:

```C#
[SwaggerQueryParameter("queryParam", false, typeof(string), "A query parameter")]
[SwaggerResponse(200, typeof(string), Description = "OK result")]
[FunctionName("SwaggerQueryParamAttribute1")]
public static async Task<IActionResult> SwaggerQueryParamAttribute1(
    [HttpTrigger(AuthorizationLevel.Anonymous, "get", Route = null)] HttpRequest req,
    ILogger log)
{
    return new OkResult();
}
```