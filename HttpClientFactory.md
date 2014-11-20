There are a couple of platform specific classes used by the `PortalGateway` that can be overridden if you want to (I use a poor mans DI). The first is the `HttpClient`. This gets resolved by calling the `Get` function of the `HttpClientFactory`. So you can alter this by setting that function to return whatever you want instead (yes this was 'borrowed' from ModernHttpClient :smile: ).

The default is

```c#
Get = (() =>
{
    var httpClientHandler = new HttpClientHandler();
    if (httpClientHandler.SupportsAutomaticDecompression)
        httpClientHandler.AutomaticDecompression = DecompressionMethods.GZip | DecompressionMethods.Deflate;
    if (httpClientHandler.SupportsUseProxy()) httpClientHandler.UseProxy = true;
    if (httpClientHandler.SupportsAllowAutoRedirect()) httpClientHandler.AllowAutoRedirect = true;
    if (httpClientHandler.SupportsPreAuthenticate()) httpClientHandler.PreAuthenticate = true;

    var httpClient = new HttpClient(httpClientHandler);
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/jsonp"));
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("text/html"));

    return httpClient;
});
```

and an example of why / how you can change it may be for access via a secure proxy

```c#
HttpClientFactory.Get = (() =>
{
    var httpClientHandler = new HttpClientHandler();
    if (httpClientHandler.SupportsAutomaticDecompression)
        httpClientHandler.AutomaticDecompression = DecompressionMethods.GZip | DecompressionMethods.Deflate;

    if (httpClientHandler.SupportsUseProxy())
    {
        httpClientHandler.Proxy = new WebProxy(proxyUrl) { UseDefaultCredentials = true };
        httpClientHandler.UseProxy = true;
    }
    if (httpClientHandler.SupportsAllowAutoRedirect()) httpClientHandler.AllowAutoRedirect = true;
    if (httpClientHandler.SupportsPreAuthenticate()) httpClientHandler.PreAuthenticate = true;

    var httpClient = new HttpClient(httpClientHandler) { Timeout = TimeSpan.FromMinutes(5) };
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/jsonp"));
    httpClient.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("text/html"));

    return httpClient;
});
```
