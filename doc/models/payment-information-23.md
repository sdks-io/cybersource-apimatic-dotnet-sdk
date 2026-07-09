
# Payment Information 23

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EWallet` | [`EWallet10`](../../doc/models/e-wallet-10.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation23 paymentInformation23 = new PaymentInformation23
{
    EWallet = new EWallet10
    {
        FundingSource = "fundingSource2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

