Placement groups are used to influence the location of interdependent virtual servers in our data centers. The distribution of the different instances within a group is based on a pattern specified in the type. By enforcing certain rules on the placement of instances within our infrastructure, availability can be influenced in a way that fits your needs best.

## Get all PlacementGroups
Returns all PlacementGroup objects.
```csharp
List<HetznerDotNet.Api.PlacementGroup> listPlacementGroup = await HetznerDotNet.Api.PlacementGroup.Get();
```

## Get a PlacementGroup
Gets a specific PlacementGroup object.
```csharp
long id = 1234;
HetznerDotNet.Api.PlacementGroup placementGroup = await HetznerDotNet.Api.PlacementGroup.Get(id);
```

## Create a PlacementGroup
Creates a new PlacementGroup.
```csharp
string des = "my placement group";
HetznerDotNet.Api.PlacementGroup placementGroup = await HetznerDotNet.Api.PlacementGroup.Create(des);
```

## Update a PlacementGroup
```csharp
// To update, we first get a PlacementGroup
HetznerDotNet.Api.PlacementGroup placementGroup = await HetznerDotNet.Api.PlacementGroup.Get(123);

// We change the description
placementGroup.Name = "new name";

// Update
await HetznerDotNet.Api.PlacementGroup.Update(placementGroup);
```

## Delete a PlacementGroup
```csharp
// To delete, we first get a PlacementGroup
HetznerDotNet.Api.PlacementGroup placementGroup = await HetznerDotNet.Api.PlacementGroup.Get(123);

// Delete
await HetznerDotNet.Api.PlacementGroup.Delete(placementGroup);
```

## Add a Server to a Placement Group
Adds a Server to a Placement Group.
```csharp
// Get the Placement Group
HetznerDotNet.Api.PlacementGroup placementGroup = await HetznerDotNet.Api.PlacementGroup.Get(123);

// Get the server
HetznerDotNet.Api.Server server = await HetznerDotNet.Api.Server.Get(123);

// Add to Placement Group
await HetznerDotNet.Api.PlacementGroup.Action.AddToPlacementGroup(placementGroup, server);
```

## Remove from Placement Group
Removes a Server from a Placement Group.
```csharp
// Get the Placement Group
HetznerDotNet.Api.PlacementGroup placementGroup = await HetznerDotNet.Api.PlacementGroup.Get(123);

// Get the server
HetznerDotNet.Api.Server server = await HetznerDotNet.Api.Server.Get(123);

// Remove from Placement Group
await HetznerDotNet.Api.PlacementGroup.Action.RemoveFromPlacementGroup(placementGroup, server);
```