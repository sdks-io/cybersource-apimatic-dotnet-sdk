
# Funding Options

*This model accepts additional fields of type object.*

## Structure

`FundingOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Initiator` | [`Initiator29`](../../doc/models/initiator-29.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

FundingOptions fundingOptions = new FundingOptions
{
    Initiator = new Initiator29
    {
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

