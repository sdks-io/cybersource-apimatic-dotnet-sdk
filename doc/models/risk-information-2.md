
# Risk Information 2

*This model accepts additional fields of type object.*

## Structure

`RiskInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessorResults` | [`ProcessorResults1`](../../doc/models/processor-results-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RiskInformation2 riskInformation2 = new RiskInformation2
{
    ProcessorResults = new ProcessorResults1
    {
        RiskScore = "riskScore4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

