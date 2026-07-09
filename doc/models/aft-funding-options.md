
# Aft Funding Options

*This model accepts additional fields of type object.*

## Structure

`AftFundingOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Initiator` | [`Initiator30`](../../doc/models/initiator-30.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AftFundingOptions aftFundingOptions = new AftFundingOptions
{
    Initiator = new Initiator30
    {
        OriginatorInitiatedTransaction = new OriginatorInitiatedTransaction
        {
            OriginalTransactionId = "originalTransactionId0",
            Reason = "reason4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Type = "type4",
        StoredCredentialUsed = false,
        CredentialStoredOnFile = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

