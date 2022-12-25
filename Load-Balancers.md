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
long loadBalancerId = 123456789;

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
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(123456789);

// Change name
loadBalancer.Name = "New Name";

// Update
loadBalancer = await HetznerDotNet.Api.LoadBalancer.Update(loadBalancer);
```

## Delete a Load Balancer
Deletes a Load Balancer.
```csharp
// Get Load Balancer
HetznerDotNet.Api.LoadBalancer loadBalancer = await HetznerDotNet.Api.LoadBalancer.Get(123456789);

// Delete
await HetznerDotNet.Api.LoadBalancer.Delete(loadBalancer);
```