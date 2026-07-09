
# Processing Information 2

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationOptions` | [`AuthorizationOptions2`](../../doc/models/authorization-options-2.md) | Optional | - |
| `Network` | [`Network`](../../doc/models/network.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation2 processingInformation2 = new ProcessingInformation2
{
    AuthorizationOptions = new AuthorizationOptions2
    {
        Initiator = new Initiator1
        {
            StoredCredentialUsed = false,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Network = new Network
    {
        EconomicallyRelatedTxnId = "economicallyRelatedTxnId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

