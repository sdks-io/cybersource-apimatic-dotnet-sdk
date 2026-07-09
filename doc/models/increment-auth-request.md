
# Increment Auth Request

*This model accepts additional fields of type object.*

## Structure

`IncrementAuthRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation2`](../../doc/models/client-reference-information-2.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation2`](../../doc/models/processing-information-2.md) | Optional | - |
| `OrderInformation` | [`OrderInformation2`](../../doc/models/order-information-2.md) | Optional | - |
| `MerchantInformation` | [`MerchantInformation2`](../../doc/models/merchant-information-2.md) | Optional | - |
| `TravelInformation` | [`TravelInformation1`](../../doc/models/travel-information-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IncrementAuthRequest incrementAuthRequest = new IncrementAuthRequest
{
    ClientReferenceInformation = new ClientReferenceInformation2
    {
        Code = "TC50171_3",
        Partner = new Partner1
        {
            OriginalTransactionId = "originalTransactionId0",
            DeveloperId = "developerId0",
            SolutionId = "solutionId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ApplicationName = "applicationName2",
        ApplicationVersion = "applicationVersion6",
        ApplicationUser = "applicationUser8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation2
    {
        AuthorizationOptions = new AuthorizationOptions2
        {
            Initiator = new Initiator1
            {
                StoredCredentialUsed = true,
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
    },
    OrderInformation = new OrderInformation2
    {
        AmountDetails = new AmountDetails3
        {
            AdditionalAmount = "22.49",
            Currency = "USD",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    MerchantInformation = new MerchantInformation2
    {
        TransactionLocalDateTime = "20191002080000",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TravelInformation = new TravelInformation1
    {
        Duration = "4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

