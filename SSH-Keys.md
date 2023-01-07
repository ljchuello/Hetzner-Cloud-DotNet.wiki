SSH keys are public keys you provide to the cloud system. They can be injected into Servers at creation time. We highly recommend that you use keys instead of passwords to manage your Servers.

## Get all SSH keys
Returns all SSH key objects.
```csharp
List<HetznerDotNet.Api.SshKey> listSshKey = await HetznerDotNet.Api.SshKey.Get();
```

## Get a SSH key
Returns a specific SSH key object.
```csharp
// Get ID
long id = 9424469;

// Get
HetznerDotNet.Api.SshKey sshKey = await HetznerDotNet.Api.SshKey.Get(id);
```

## Create an SSH key
Creates a new SSH key with the given name and public_key. Once an SSH key is created, it can be used in other calls such as creating Servers.
```csharp
// Tools - Generate Real SSH Pri/Pub
SshKeyGenerator.SshKeyGenerator sshKeyGenerator = new SshKeyGenerator.SshKeyGenerator(2048);
string clave = sshKeyGenerator.ToPrivateKey();
string valor = sshKeyGenerator.ToRfcPublicKey();

// Set public SSH
string publicKey = sshKeyGenerator.ToRfcPublicKey();
                    
// Create
HetznerDotNet.Api.SshKey sshKey = await HetznerDotNet.Api.SshKey.Create("name-ssh", publicKey);
```

## Update an SSH key
Updates an SSH key. You can update an SSH key name and an SSH key labels.
```csharp
// Get
HetznerDotNet.Api.SshKey sshKey = await HetznerDotNet.Api.SshKey.Get(9641826);

// Change name
sshKey.Name = "new-name-xd";

// Update
sshKey = await HetznerDotNet.Api.SshKey.Update(sshKey);
```

## Delete an SSH key
Deletes an SSH key. It cannot be used anymore.
```csharp
// Get
HetznerDotNet.Api.SshKey sshKey = await HetznerDotNet.Api.SshKey.Get(9641826);

// Delete
await HetznerDotNet.Api.SshKey.Delete(sshKey);
```