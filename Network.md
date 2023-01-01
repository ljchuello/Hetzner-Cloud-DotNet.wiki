Networks is a private networks feature. These Networks are optional and they coexist with the public network that every Server has by default.

They allow Servers to talk to each other over a dedicated network interface using private IP addresses not available publicly.

The IP addresses are allocated and managed via the API, they must conform to [RFC1918](https://tools.ietf.org/html/rfc1918#section-3) standard. IPs and network interfaces defined under Networks do not provide public internet connectivity, you will need to use the already existing public network interface for that.

Each network has a user selected ip_range which defines all available IP addresses which can be used for Subnets within the Network.

To assign individual IPs to Servers you will need to create Network Subnets, described below.

Currently Networks support IPv4 only.

## Get all
```csharp
// Get All
List<HetznerDotNet.Api.Network> listNetwork = await HetznerDotNet.Api.Network.Get();
```

## Get
```csharp
// Get 
HetznerDotNet.Api.Network network = await HetznerDotNet.Api.Network.Get(2357308);
```

## Create
```csharp
// Name
string name = "networkPrivate";

// Range
string range = "192.168.0.0/16";

await HetznerDotNet.Api.Network.Create(name, range);
```

## Update
```csharp
// Get
HetznerDotNet.Api.Network network = await HetznerDotNet.Api.Network.Get(1);

// Change name
network.Name = "New Value";

// Update
network = await HetznerDotNet.Api.Network.Update(network);
```

## Delete
```csharp
// Get
HetznerDotNet.Api.Network network = await HetznerDotNet.Api.Network.Get(1);

// Delete
await HetznerDotNet.Api.Network.Delete(network);
```

## Subnet | Create
```csharp
// new range
string range = "192.168.32.0/20";

// zone
string networkZone = "us-east";

// Create Subnet
await HetznerDotNet.Api.Network.SubnetCreate(network, range, networkZone);
```

## Subnet | Delete
```csharp
// Get
HetznerDotNet.Api.Network network = await HetznerDotNet.Api.Network.Get(2357340);

// range
string range = "192.168.32.0/20";

// Create Subnet
await HetznerDotNet.Api.Network.SubnetDelete(network, range);
```