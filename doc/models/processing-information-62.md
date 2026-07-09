
# Processing Information 62

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation62`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseOptions` | [`PurchaseOptions3`](../../doc/models/purchase-options-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation62 processingInformation62 = new ProcessingInformation62
{
    PurchaseOptions = new PurchaseOptions3
    {
        BenefitAmount = "benefitAmount8",
        BenefitType = "benefitType8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

