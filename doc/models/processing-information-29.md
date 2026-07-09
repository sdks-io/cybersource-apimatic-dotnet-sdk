
# Processing Information 29

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation29`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationOptions` | [`TmsAuthorizationOptions`](../../doc/models/tms-authorization-options.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation29 processingInformation29 = new ProcessingInformation29
{
    AuthorizationOptions = new TmsAuthorizationOptions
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
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

