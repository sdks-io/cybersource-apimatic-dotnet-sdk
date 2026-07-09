
# Authorization Options 2

*This model accepts additional fields of type object.*

## Structure

`AuthorizationOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Initiator` | [`Initiator1`](../../doc/models/initiator-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AuthorizationOptions2 authorizationOptions2 = new AuthorizationOptions2
{
    Initiator = new Initiator1
    {
        StoredCredentialUsed = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

