
# Rbs Authorization Options

*This model accepts additional fields of type object.*

## Structure

`RbsAuthorizationOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Initiator` | [`Initiator31`](../../doc/models/initiator-31.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RbsAuthorizationOptions rbsAuthorizationOptions = new RbsAuthorizationOptions
{
    Initiator = new Initiator31
    {
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

