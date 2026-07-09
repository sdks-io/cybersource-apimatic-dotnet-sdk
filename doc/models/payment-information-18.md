
# Payment Information 18

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EWallet` | [`EWallet6`](../../doc/models/e-wallet-6.md) | Optional | - |
| `Bank` | [`Bank9`](../../doc/models/bank-9.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation18 paymentInformation18 = new PaymentInformation18
{
    EWallet = new EWallet6
    {
        AccountId = "accountId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank9
    {
        Iban = "iban2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

