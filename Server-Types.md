Server types define kinds of Servers offered. Each type has an hourly and a monthly cost. You will pay whichever cost is lower for your usage of this specific Server. Costs may differ between Locations.

Currency for all amounts is €. All prices exclude VAT.

## Get all Server Types
Gets all Server type objects.
```csharp
// Get All
List<HetznerDotNet.Api.ServerType> listServerTypes = await HetznerDotNet.Api.ServerType.Get();
```

## Get a Server Type
Gets a specific Server type object.
```csharp
// Set ID
int serverTypeId = 15,

// Get
HetznerDotNet.Api.ServerType serverType = await HetznerDotNet.Api.ServerType.Get(serverTypeId);
```

### This is how a JSON format is displayed
```json
{
  "id": 15,
  "name": "ccx51",
  "description": "CCX51 Dedicated CPU",
  "cores": 32,
  "memory": 128.0,
  "disk": 600,
  "prices": [
    {
      "location": "fsn1",
      "price_hourly": {
        "net": "0.5275000000",
        "gross": "0.5275000000000000"
      },
      "price_monthly": {
        "net": "296.4000000000",
        "gross": "296.4000000000000000"
      }
    },
    {
      "location": "hel1",
      "price_hourly": {
        "net": "0.5275000000",
        "gross": "0.5275000000000000"
      },
      "price_monthly": {
        "net": "296.4000000000",
        "gross": "296.4000000000000000"
      }
    },
    {
      "location": "nbg1",
      "price_hourly": {
        "net": "0.5275000000",
        "gross": "0.5275000000000000"
      },
      "price_monthly": {
        "net": "296.4000000000",
        "gross": "296.4000000000000000"
      }
    }
  ],
  "storage_type": "local",
  "cpu_type": "dedicated"
}
```