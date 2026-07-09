
# Processor Information 29

Contains information related to the payment processor.

*This model accepts additional fields of type object.*

## Structure

`ProcessorInformation29`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Avs` | [`Avs3`](../../doc/models/avs-3.md) | Optional | Address Verification Service |
| `CardVerification` | [`CardVerification2`](../../doc/models/card-verification-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessorInformation29 processorInformation29 = new ProcessorInformation29
{
    Avs = new Avs3
    {
        Code = "code8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CardVerification = new CardVerification2
    {
        ResultCode = "resultCode4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

