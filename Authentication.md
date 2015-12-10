ArcGIS.PCL supports token based authentication for ArcGIS Server directly, via Portal for ArcGIS and also with ArcGIS Online. Additionally there is an OAuth application login provider for ArcGIS Online. If you want to user an OAuth user login with ArcGIS Online then I recommend using an existing solution such as [AspNet.Security.OAuth.Providers](https://github.com/aspnet-contrib/AspNet.Security.OAuth.Providers)

In most cases you will pass your token provider into the gateway being used to calls server resources / operations and the token will be automagically generated and appended to each request.

If you want though you can also create tokens yourself by creating a token provider and calling `CheckGenerateToken` directly. This token can be added to a request operation and will be used for subsequent calls for that request rather than generating a new token.

Since each token generated has an expiration associated with it, a new token will only be generated if there is no token present, or the token has expired. 