
# Health Care Information

*This model accepts additional fields of type object.*

## Structure

`HealthCareInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`List<AmountDetails1>`](../../doc/models/amount-details-1.md) | Optional | array for Healthcare fields |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

HealthCareInformation healthCareInformation = new HealthCareInformation
{
    AmountDetails = new List<AmountDetails1>
    {
        new AmountDetails1
        {
            AmountType = "amountType2",
            Amount = "amount2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new AmountDetails1
        {
            AmountType = "amountType2",
            Amount = "amount2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new AmountDetails1
        {
            AmountType = "amountType2",
            Amount = "amount2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

