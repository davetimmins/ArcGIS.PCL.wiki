If you have access to the admin REST API for your ArcGIS Server then you may want to take advantage of creating tokens using encrypted request parameters. This is automatically enabled for the `TokenProvider` and `ServerFederatedWithPortalTokenProvider` classes. This works by calling the `PublicKey` admin operation and using the response to encrypt the credentials sent when generating tokens.

If the call to get the `PublicKey` information fails then the token provider will not try again and token requests will be sent unencrypted.

You can pass in an `ICryptoProvider` to each `TokenProvider` or `ServerFederatedWithPortalTokenProvider` you create or if you don't then alternatively there is one wired up using the static `CryptoProviderFactory` by default. 

To disable the default `CryptoProviderFactory` just set

```c#
ArcGIS.ServiceModel.CryptoProviderFactory.Disabled = true;
```