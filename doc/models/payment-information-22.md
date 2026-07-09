
# Payment Information 22

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card11`](../../doc/models/card-11.md) | Optional | - |
| `Bank` | [`Bank11`](../../doc/models/bank-11.md) | Optional | - |
| `EWallet` | [`EWallet9`](../../doc/models/e-wallet-9.md) | Optional | - |
| `Options` | [`Options1`](../../doc/models/options-1.md) | Optional | - |
| `PaymentType` | [`PaymentType`](../../doc/models/payment-type.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation22 paymentInformation22 = new PaymentInformation22
{
    Card = new Card11
    {
        Number = "number6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Type = "type4",
        SecurityCode = "securityCode2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank11
    {
        SwiftCode = "swiftCode0",
        Account = new Account12
        {
            Number = "number8",
            Iban = "iban4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    EWallet = new EWallet9
    {
        FundingSource = "fundingSource2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Options = new Options1
    {
        Id = "id2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentType = new PaymentType
    {
        Name = "name6",
        SubTypeName = "subTypeName0",
        Method = new Method
        {
            Name = "name6",
            Type = "type4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

