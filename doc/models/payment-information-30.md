
# Payment Information 30

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TokenizedPaymentMethod` | [`TokenizedPaymentMethod4`](../../doc/models/tokenized-payment-method-4.md) | Optional | - |
| `EWallet` | [`EWallet13`](../../doc/models/e-wallet-13.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation30 paymentInformation30 = new PaymentInformation30
{
    TokenizedPaymentMethod = new TokenizedPaymentMethod4
    {
        Id = "id0",
        UsageType = "usageType0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    EWallet = new EWallet13
    {
        AccountId = "accountId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

