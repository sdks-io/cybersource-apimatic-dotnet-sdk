
# Risk Information 8

*This model accepts additional fields of type object.*

## Structure

`RiskInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MarkingDetails` | [`MarkingDetails`](../../doc/models/marking-details.md) | Optional | Details for marking the transaction as either positive or negative. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RiskInformation8 riskInformation8 = new RiskInformation8
{
    MarkingDetails = new MarkingDetails
    {
        Notes = "notes4",
        Reason = "reason0",
        RecordName = "recordName8",
        Action = "action8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

