
# Tms Issuer Life Cycle Event Simulation Metadata

*This model accepts additional fields of type object.*

## Structure

`TmsIssuerLifeCycleEventSimulationMetadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CardArt` | [`CardArt`](../../doc/models/card-art.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsIssuerLifeCycleEventSimulationMetadata tmsIssuerLifeCycleEventSimulationMetadata = new TmsIssuerLifeCycleEventSimulationMetadata
{
    CardArt = new CardArt
    {
        CombinedAsset = new CombinedAsset6
        {
            Update = "update6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

