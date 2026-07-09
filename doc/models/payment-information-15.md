
# Payment Information 15

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentType` | [`PaymentType12`](../../doc/models/payment-type-12.md) | Optional | - |
| `EWallet` | [`EWallet5`](../../doc/models/e-wallet-5.md) | Optional | - |
| `Customer` | [`Customer10`](../../doc/models/customer-10.md) | Optional | - |
| `Bank` | [`Bank6`](../../doc/models/bank-6.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation15 paymentInformation15 = new PaymentInformation15
{
    PaymentType = new PaymentType12
    {
        Method = new Method12
        {
            Type = "type4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    EWallet = new EWallet5
    {
        Name = "name4",
        FundingSource = "fundingSource2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer10
    {
        CustomerId = "customerId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank6
    {
        Account = new Account8
        {
            IbanSuffix = "ibanSuffix8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

