Servers are virtual machines that can be provisioned.

## Get all server

Returns all existing Server objects

```csharp
// Get
List<HetznerDotNet.Api.Server> list = await HetznerDotNet.Api.Server.Get();
```

## Get server

Returns a specific Server object. The Server must exist inside the Project

```csharp
// Get
HetznerDotNet.Api.Server server = await HetznerDotNet.Api.Server.Get(34153042);
```

## Create server

Creates a new Server. Returns preliminary information about the Server as well as an Action that covers progress of creation.

```csharp
// Name |Server name
string name = "server-01";

// Ssh | Get all ssh 
List<long> listSshId = (await HetznerDotNet.Api.SshKey.Get()).Select(x => x.Id).ToList();

// Location | Get Ashburn
HetznerDotNet.Api.Location location = await HetznerDotNet.Api.Location.Get(4);

// Image | Get Debian 11
HetznerDotNet.Api.Image image = await HetznerDotNet.Api.Image.Get(45557056);

// Server Type | cpx11 | 2 vCores | 2 GB RAM | 40 GB SSD
HetznerDotNet.Api.ServerType serverType = await HetznerDotNet.Api.ServerType.Get(22);

// Ipv4 | ipv6
bool ip4 = true;
bool ip6 = true;

// Config
StringBuilder sb = new StringBuilder();
sb.AppendLine($"#cloud-config");
sb.AppendLine($"package_update: true");
sb.AppendLine($"package_upgrade: true");
sb.AppendLine($"runcmd:");
sb.AppendLine($"apt install unzip -y");
sb.AppendLine($"apt install nginx -y");

HetznerDotNet.Api.Server server = await HetznerDotNet.Api.Server.Create(
    name, // Server name
    listSshId, // List ssh
    location.Id, // Server location
    image.Id, // Image of the operating system to mount
    serverType.id, // server size id
    enableIpv4: ip4, // Enable ipv4
    enableIpv6: ip6, // Enable ipv6
    cloudConfig: sb.ToString()); // Config to autostart

Console.Write(server);
```