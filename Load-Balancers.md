## Get all Load Balancers
Gets all existing Load Balancers that you have available.
```csharp
// Get all Load Balancers
List<HetznerDotNet.Api.LoadBalancer> listLoadBalancer = await HetznerDotNet.Api.LoadBalancer.Get();
```

## Get a Load Balancer
Gets a specific Load Balancer object.
```csharp
// Load Balancer Id
long loadBalancerId = 999064;

// Get a Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(loadBalancerId);
```

## Create a Load Balancer
Creates a Load Balancer.
```csharp
// Set name
string name = "Load Balancer x1";

// Set location | For more information visit the Location section
int locationId = 4; // 4 == Ashburn, VA

// Size == 1 => Max Targets (Server) 25
// Size == 2 => Max Targets (Server) 75
// Size == 3 => Max Targets (Server) 150
int size = 1;

// Algorithm
// eLoadBalancerAlgorithm.round_robin or eLoadBalancerAlgorithm.least_connections | For more information https://docs.hetzner.cloud/#load-balancers-create-a-load-balancer
eLoadBalancerAlgorithm algorithm = eLoadBalancerAlgorithm.round_robin;

// Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancerAdd = await HetznerDotNet.Api.LoadBalancer.Create(name, locationId, size, algorithm);
```

## Update a Load Balancer
Updates a Load Balancer. You can update a Load Balancer’s name
```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(999064);

// Change name
loadBalancer.Name = "New Name";

// Update
loadBalancer = await HetznerDotNet.Api.LoadBalancer.Update(loadBalancer);
```

## Delete a Load Balancer
Deletes a Load Balancer.
```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(999064);

// Delete
await HetznerDotNet.Api.LoadBalancer.Delete(loadBalancer);
```

## Network | Attach to network
Associate a private network with a load balancer

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(999064);

// Get NetworkID
long networkID = 2336180;

// Associate
await HetznerDotNet.Api.LoadBalancer.Network.AttachToNetwork(loadBalancer, networkID);

// Associate | Optionally we can specify the private IP address that we want to assign
await HetznerDotNet.Api.LoadBalancer.Network.AttachToNetwork(loadBalancer, networkID, "192.168.12.125");
```

## Network | Detach from network
Disassociate a private network from a load balancer

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(999064);

// Get NetworkID
long networkID = 2336180;

// Disassociate
await HetznerDotNet.Api.LoadBalancer.Network.DetachFromNetwork(loadBalancer, networkID);
```

## Service | Add

Function that allows adding services or listening ports, where the Load Balancer will distribute among all the servers.

In this example we will create a service that listens on port 80 from the Internet and then the load balancer distributes the traffic among all the servers but redirecting the request to port 8080 of the servers.

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(999064);

// Protocol, can be http or tcp
string protocol = "http"; 

// It is the port of entry from the internet to the load balancer
int origin = 80;

// It is the destination port, this will be sent from the load balancer to the servers
int destiny = 8080;

// Add
await HetznerDotNet.Api.LoadBalancer.Service.Add(loadBalancer, protocol, origin, destiny);
```

In this example we will create a service where the load balancer listens to port 22, and the load balancer distributes the traffic to the servers through the same port 22 (without redirecting).

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(999064);

// Protocol, can be http or tcp
string protocol = "tcp"; 

// It is the port of entry from the internet to the load balancer
int origin = 22;

// It is the destination port, this will be sent from the load balancer to the servers
int destiny = 22;

// Add
await HetznerDotNet.Api.LoadBalancer.Service.Add(loadBalancer, protocol, origin, destiny);
```

## Service | Remove

In this example, we will see how to remove a listener from the load balancer.

In this case, we will assume that we have a service that listens from port 80 and redirects to port 8080, and this will be the one that we remove from the load balancer.

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(1003874);

// Set port to remove
int port = 80;

// Remove Service
await HetznerDotNet.Api.LoadBalancer.Service.Remove(loadBalancer, port);
```

NOTE: To remove the service, only the listening port must be specified. Although the service has a forwarding port, it is not necessary to specify it.

## Target | Add

The targets are the servers to which the load balancer will distribute the traffic.

Example of how to add a target

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(1005098);

// Server Id (target)
long serverId = 26996939;

// Add target
await HetznerDotNet.Api.LoadBalancer.Target.Add(loadBalancer, serverId);
```

In case of using a private network, we can specify that the target uses the private IP instead of the public IP. If not specified, it will be associated with the public IP address.

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(1005098);

// Server Id (target)
long serverId = 26996939;

// Add Target
await HetznerDotNet.Api.LoadBalancer.Target.Add(loadBalancer, serverId, true);
```

## Target | Remove

To remove a target, you must specify the load balancer and the Server ID that you want to remove as a target.

```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(1005098);

// Server Id (target)
long serverId = 26996939;

// Remove target
await HetznerDotNet.Api.LoadBalancer.Target.Remove(loadBalancer, serverId);
```