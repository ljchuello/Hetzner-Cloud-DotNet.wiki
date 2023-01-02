Un volumen es un almacenamiento en bloque de alta disponibilidad, escalable y basado en SSD para servidores.

El precio de los volúmenes depende del tamaño y la ubicación del volumen, no del almacenamiento real utilizado.

Consulte [Hetzner Docs](https://docs.hetzner.com/cloud/#Volumes) para obtener más detalles sobre los volúmenes.

## Get all Volumes

Gets all existing Volumes that you have available

```csharp
// Get
List<HetznerDotNet.Api.Volume> list = await HetznerDotNet.Api.Volume.Get();
```

## Get Volume

Gets a specific Volume object.

```csharp
// Set ID
long volumeId = 26176307;

// Get
HetznerDotNet.Api.Volume volume = await HetznerDotNet.Api.Volume.Get(volumeId);
```

## Create

The minimum Volume size is 10GB and the maximum size is 10TB (10240GB).

A volume’s name can consist of alphanumeric characters, dashes, underscores, and dots, but has to start and end with an alphanumeric character. The total length is limited to 64 characters. Volume names must be unique per Project.

```csharp
// Name
string name = "new-ssd";

// Size (in GiB)
int size = 256;

// Format
var format = HetznerDotNet.Api.Volume.VolumeFormat.ext4;

// Location
int locationId = 4;

// Create
HetznerDotNet.Api.Volume volume = await HetznerDotNet.Api.Volume.Create(name, size, format, locationId);
```

## Update a Volume

Updates the Volume properties.

Note that when updating labels, the volume’s current set of labels will be replaced with the labels provided in the request body. So, for example, if you want to add a new label, you have to provide all existing labels plus the new label in the request body.

```csharp
// Set ID
long volumeId = 26176307;

// Get
HetznerDotNet.Api.Volume volume = await HetznerDotNet.Api.Volume.Get(volumeId);

// Change name
volume.Name = "new-name-ssd";

// Update
volume = await HetznerDotNet.Api.Volume.Update(volume);
```

## Attach Volume to a Server

Attaches a Volume to a Server. Works only if the Server is in the same Location as the Volume.

```csharp
// Set ID
long volumeId = 26176307;

// Set server ID
long serverId = 27064180;

// Get
HetznerDotNet.Api.Volume volume = await HetznerDotNet.Api.Volume.Get(volumeId);

// Attach
await HetznerDotNet.Api.Volume.Action.Attach(volume, serverId, true);
```

## Detach Volume

Detaches a Volume from the Server it’s attached to. You may attach it to a Server again at a later time.

```csharp
// Set ID
long volumeId = 26176307;

// Get
HetznerDotNet.Api.Volume volume = await HetznerDotNet.Api.Volume.Get(volumeId);

// Detach
await HetznerDotNet.Api.Volume.Action.Detach(volume);
```

## Resize Volume
Changes the size of a Volume. Note that downsizing a Volume is not possible.
```csharp
// Set ID
long volumeId = 26176307;

// Get
HetznerDotNet.Api.Volume volume = await HetznerDotNet.Api.Volume.Get(volumeId);

// new size
int newSize = 480;

// Action
await HetznerDotNet.Api.Volume.Action.Resize(volume, newSize);
```