
# Risk Information 9

*This model accepts additional fields of type object.*

## Structure

`RiskInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MarkingDetails` | [`MarkingDetails1`](../../doc/models/marking-details-1.md) | Optional | Details for marking the transaction. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

RiskInformation9 riskInformation9 = new RiskInformation9
{
    MarkingDetails = new MarkingDetails1
    {
        Notes = "notes4",
        Reason = "reason0",
        FieldsIncluded = new List<string>
        {
            "fieldsIncluded9",
            "fieldsIncluded0",
        },
        Action = "action8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

