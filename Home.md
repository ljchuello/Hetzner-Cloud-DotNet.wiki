# Welcome to Hetzner Cloud DotNet

This library allows you to manage all the resources in Hetzner Cloud, this library is developed for all those who want to automate processes on a personal or professional level, or simply for hobbyists who want to play with it.

## **Getting started**
The first thing to do is to install the library via [NuGet Package](https://www.nuget.org/packages/HetznerCloudApiDotNet/)

```
PM> Install-Package HetznerCloudApiDotNet
```

After installing the package, before making any API calls, you must set the generated API Token in the He console.

```csharp
// Set token
HetznerDotNet.ApiCore.ApiToken = "UltraPrivateSecretKeyHetzner";
```

## Example

Once the API key is assigned, you can start making API calls (you only need to set the API key once) as per your need.

```csharp
// Set token
HetznerDotNet.ApiCore.ApiToken = "UltraPrivateSecretKeyHetzner";

// Get SSH
HetznerDotNet.Api.SshKey sshKey = await HetznerDotNet.Api.SshKey.Get(123456789);

// Get location
HetznerDotNet.Api.Location location = await HetznerDotNet.Api.Location.Get(3);
```