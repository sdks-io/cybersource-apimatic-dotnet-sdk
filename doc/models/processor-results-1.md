
# Processor Results 1

*This model accepts additional fields of type object.*

## Structure

`ProcessorResults1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RiskScore` | `string` | Optional | Risk score returned by the processor. Possible<br>values of 0-10. A value of 10 indicates a high risk.<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessorResults1 processorResults1 = new ProcessorResults1
{
    RiskScore = "riskScore0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

