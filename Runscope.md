If you want to capture your requests using [Runscope](https://www.runscope.com/) then first follow [these steps](http://bizcoder.com/add-runscope-logging-to-your-asp-net-web-api-in-minutes) and then you can change the default `HttpClient` to

```c#
ArcGIS.ServiceModel.HttpClientFactory.Get = (() =>
{
    var httpClientHandler = new HttpClientHandler();
    if (httpClientHandler.SupportsAutomaticDecompression)
        httpClientHandler.AutomaticDecompression = DecompressionMethods.GZip | DecompressionMethods.Deflate;
    if (httpClientHandler.SupportsUseProxy()) httpClientHandler.UseProxy = true;
    if (httpClientHandler.SupportsAllowAutoRedirect()) httpClientHandler.AllowAutoRedirect = true;
    if (httpClientHandler.SupportsPreAuthenticate()) httpClientHandler.PreAuthenticate = true;

    var runscopeHandler = new RunscopeApiMessageHandler(authtoken: "", bucketKey: "")
    {
        InnerHandler = httpClientHandler
    };

    var httpClient = new HttpClient(runscopeHandler);
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/jsonp"));
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("text/html"));

    return httpClient;
});
```

Now when you make calls you can see them coming through in the bucket you configured

