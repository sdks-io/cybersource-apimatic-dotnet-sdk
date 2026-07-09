
# Payment Information 21

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EWallet` | [`EWallet8`](../../doc/models/e-wallet-8.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation21 paymentInformation21 = new PaymentInformation21
{
    EWallet = new EWallet8
    {
        AccountId = "accountId4",
        FundingSource = "fundingSource2",
        FundingSourceSale = "fundingSourceSale0",
        UserName = "userName6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

