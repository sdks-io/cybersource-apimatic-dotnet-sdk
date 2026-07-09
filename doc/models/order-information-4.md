
# Order Information 4

*This model accepts additional fields of type object.*

## Structure

`OrderInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails6`](../../doc/models/amount-details-6.md) | Optional | - |
| `LineItems` | [`List<LineItem1>`](../../doc/models/line-item-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

OrderInformation4 orderInformation4 = new OrderInformation4
{
    AmountDetails = new AmountDetails6
    {
        ServiceFeeAmount = "serviceFeeAmount2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LineItems = new List<LineItem1>
    {
        new LineItem1
        {
            Quantity = 132,
            UnitPrice = "unitPrice8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new LineItem1
        {
            Quantity = 132,
            UnitPrice = "unitPrice8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

