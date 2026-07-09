
# Pull Funds Reversal Request

*This model accepts additional fields of type object.*

## Structure

`PullFundsReversalRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation64`](../../doc/models/client-reference-information-64.md) | Optional | - |
| `ReversalInformation` | [`ReversalInformation2`](../../doc/models/reversal-information-2.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PullFundsReversalRequest pullFundsReversalRequest = new PullFundsReversalRequest
{
    ReversalInformation = new ReversalInformation2
    {
        AmountDetails = new AmountDetails45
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

