
# Tms Authorization Options

*This model accepts additional fields of type object.*

## Structure

`TmsAuthorizationOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Initiator` | [`Initiator2`](../../doc/models/initiator-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsAuthorizationOptions tmsAuthorizationOptions = new TmsAuthorizationOptions
{
    Initiator = new Initiator2
    {
        MerchantInitiatedTransaction = new MerchantInitiatedTransaction1
        {
            PreviousTransactionId = "previousTransactionId8",
            OriginalAuthorizedAmount = "originalAuthorizedAmount2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

