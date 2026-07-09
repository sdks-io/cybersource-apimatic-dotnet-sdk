
# Processing Information 64

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation64`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubscriptionBillingOptions` | [`SubscriptionBillingOptions`](../../doc/models/subscription-billing-options.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation64 processingInformation64 = new ProcessingInformation64
{
    SubscriptionBillingOptions = new SubscriptionBillingOptions
    {
        ApplyTo = "applyTo6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

