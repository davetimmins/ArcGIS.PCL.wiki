Writing a new operation is pretty straightforward and if you need to do it then these are the steps I usually follow.

1. First, go to the official REST API [documentation](http://resources.arcgis.com/en/help/arcgis-rest-api/#/The_ArcGIS_REST_API/02r300000054000000/) and find the operation you want to call
2. There will usually be the request and response JSON in the API documentation but if not then you can use Fiddler and make the REST call either from a browser or application that you know already does it. With these request and response payloads you can use the Paste Special -> Paste JSON as classes command in Visual Studio. 
3. The serializer used will look at the `DataMember` names on the class properties so if you want to make your code look neater then add these and then rename the properties to something appropriate (if the JSON includes types that are already available such as `Geometry` then just reference the inbuilt ones).
4. Mark your request class as inheriting from `CommonParametrs` and implementing `IEndpoint`. For most calls you can just inherit from the `ArcGISServerOperation` class which already does this.
5. Mark your response class as implementing `IPortalResponse`. Again, you can usually just inherit from IPortalResponse`.
6. Now you will need to call the operation and to do so it will need to sit within a gateway so inherit from the gateway type you need and add the method in there. Usually it will be a function that takes the request type and returns the response type. Since you are inheriting from a gateway you can then access either the `Get` or `Post` method which will process the HTTP call.

That's it! Take a look at the [[attachment sample|SampleNewOperation]] for a working example