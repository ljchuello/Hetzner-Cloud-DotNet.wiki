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

## Set rules
To establish the rules it is important to take into account that;

1. Rules are not removed, they are replaced
1. The rules cannot be obtained directly, the rules are obtained from the Rules property of the Firewall object
1. If there are no ingress rules, it will allow all incoming traffic
1. If there are no outbound rules, it will allow all outbound traffic

For the first example we are going to allow access to ports 80 and 22

```csharp
// Get the object
HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Get(647249);

// List rules
List<HetznerDotNet.Api.Firewall.Rule> listRules = new List<HetznerDotNet.Api.Firewall.Rule>();

// Enable port 80 / tcp / in / All traffic ipv4 and ipv6
listRules.Add(new HetznerDotNet.Api.Firewall.Rule
{
    Direction = "in",
    Protocol = "tcp",
    Port = "80",
    Description = "Port 80 for http",
    SourceIps = new List<string> { "0.0.0.0/0", "::/0" }
});

// Enable port 22 / tcp / in / All traffic ipv4 and ipv6
listRules.Add(new HetznerDotNet.Api.Firewall.Rule
{
    Direction = "in",
    Protocol = "tcp",
    Port = "22",
    Description = "Port 22 for https",
    SourceIps = new List<string> { "0.0.0.0/0", "::/0" }
});

// Send rules
await HetznerDotNet.Api.Firewall.Rule.SetRules(firewall, listRules);
```

Now, we are going to allow all outgoing traffic (although it is redundant because not specifying this will allow all traffic)

```csharp
// Get the object
HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Get(647249);

// Get pre-existing rules
List<HetznerDotNet.Api.Firewall.Rule> listRules = firewall.Rules;

//Add new rule
listRules.Add(new HetznerDotNet.Api.Firewall.Rule()
{
    Direction = "out",
    Protocol = "tcp",
    Port = "any",
    Description = "All port out open",
    DestinationIps = new List<string> { "0.0.0.0/0", "::/0" }
});

// Set rules
await HetznerDotNet.Api.Firewall.Rule.SetRules(firewall, listRules);
```

## Associate firewall to a server
This function assigns a firewall to a server
```csharp
// Get firewall
HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Get(647249);

// ServerID to which the firewall is to be assigned
long serverId = 26839334;

// Apply to resources
await HetznerDotNet.Api.Firewall.Targe.Add(firewall, serverId);
```

## Disassociate firewall from a server
This function will dissociate a firewall from a server
```csharp
// Get firewall
HetznerDotNet.Api.Firewall firewall = await HetznerDotNet.Api.Firewall.Get(647249);

// ServerID to which the firewall is to be unassigned
long serverId = 26839334;

// Apply to resources
await HetznerDotNet.Api.Firewall.Targe.Remove(firewall, serverId);
```