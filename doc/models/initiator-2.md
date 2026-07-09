
# Initiator 2

*This model accepts additional fields of type object.*

## Structure

`Initiator2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantInitiatedTransaction` | [`MerchantInitiatedTransaction1`](../../doc/models/merchant-initiated-transaction-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Initiator2 initiator2 = new Initiator2
{
    MerchantInitiatedTransaction = new MerchantInitiatedTransaction1
    {
        PreviousTransactionId = "previousTransactionId8",
        OriginalAuthorizedAmount = "originalAuthorizedAmount2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

