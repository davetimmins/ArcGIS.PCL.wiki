Do you want to convert ArcGIS Features into their GeoJSON equivalent, go for it.

Using your collection of `List<Feature<IGeometry>>` you can just call the extension method `ToFeatureCollection` and you will get back a corresponding `FeatureCollection<IGeoJsonGeometry>`.

If you want to go the other way and convert a GeoJSON feature collection into ArcGIS Features then just use `ToFeatures`.

It's as easy as that.

If you have individual GeoJSON features then you can use the `ToGeometry` method that is part of the `IGeoJsonGeometry` interface.

And for individual ArcGIS features there is the `ToGeoJson` on the `IGeometry` interface.

To see it in action you can try http://arcgisgeojson.azurewebsites.net/Features 