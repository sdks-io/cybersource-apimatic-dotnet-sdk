
# Order Information 2

*This model accepts additional fields of type object.*

## Structure

`OrderInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails3`](../../doc/models/amount-details-3.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation2 orderInformation2 = new OrderInformation2
{
    AmountDetails = new AmountDetails3
    {
        AdditionalAmount = "additionalAmount8",
        Currency = "currency0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

