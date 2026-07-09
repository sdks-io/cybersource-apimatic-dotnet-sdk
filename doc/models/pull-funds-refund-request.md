
# Pull Funds Refund Request

*This model accepts additional fields of type object.*

## Structure

`PullFundsRefundRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation64`](../../doc/models/client-reference-information-64.md) | Optional | - |
| `OrderInformation` | [`OrderInformation47`](../../doc/models/order-information-47.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PullFundsRefundRequest pullFundsRefundRequest = new PullFundsRefundRequest
{
    OrderInformation = new OrderInformation47
    {
        AmountDetails = new AmountDetails46
        {
            TotalAmount = "53.00",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ClientReferenceInformation = new ClientReferenceInformation64
    {
        Code = "code4",
        ApplicationName = "applicationName2",
        ApplicationVersion = "applicationVersion6",
        ApplicationUser = "applicationUser8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

