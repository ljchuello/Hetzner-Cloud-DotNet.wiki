The images are blueprints for your VM disks. They can be of different types: system images, snapshot images, or backup images.

## Get all Images
Returns all Image objects. You can select specific Image types only and sort the results by using URI parameters.
```csharp
// Get all Images
List<HetznerDotNet.Api.Image> listImage = await HetznerDotNet.Api.Image.Get();
```

## Get an Image
Returns a specific Image object.
```csharp
// Get an image using the ID
long imageId = 123456789;
HetznerDotNet.Api.Image image = await HetznerDotNet.Api.Image.Get(imageId);
```