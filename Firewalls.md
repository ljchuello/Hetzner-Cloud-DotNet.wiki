Firewalls can limit the network access to or from your resources.

## Get all Firewalls
Returns all Firewall objects.
```csharp
// Get all Firewalls
List<HetznerDotNet.Api.Firewall> listFirewalls = await HetznerDotNet.Api.Firewall.Get();
```

## Get a Firewall
Gets a specific Firewall object.
```csharp
// Get all Images
 HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Get(123456789);
```

## Create a Firewall
Creates a new Firewall.
```csharp
// Create a Firewall
 HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Create("Des Firewall");
```

## Update a Firewall
Updates the Firewall.

Note that when updating labels, the Firewall's current set of labels will be replaced with the labels provided in the request body. So, for example, if you want to add a new label, you have to provide all existing labels plus the new label in the request body.

Note: if the Firewall object changes during the request, the response will be a “conflict” error.

```csharp
// Get the object
HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Get(647235);

// Change the name
firewall.Name = "New name";

// Update
firewall = await HetznerDotNet.Api.Firewall.Update(firewall);
```

## Delete a Firewall
Deletes a Firewall.
```csharp
// Get the object
HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Get(647235);

// Delete
await HetznerDotNet.Api.Firewall.Delete(firewall);
```