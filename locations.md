Datacenters are organized by Locations. Datacenters in the same Location are connected with very low latency links.

## Get all Locations
Returns all Location objects.
```csharp
List<HetznerDotNet.Api.Location> locationList = await HetznerDotNet.Api.Location.Get();
```

## Get a Location
Returns a specific Location object.
```csharp
HetznerDotNet.Api.Location location = await HetznerDotNet.Api.Location.Get(1);
```