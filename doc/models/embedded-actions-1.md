
# Embedded Actions 1

*This model accepts additional fields of type object.*

## Structure

`EmbeddedActions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ApCapture` | [`ApCapture`](../../doc/models/ap-capture.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

EmbeddedActions1 embeddedActions1 = new EmbeddedActions1
{
    ApCapture = new ApCapture
    {
        Reason = "reason2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

