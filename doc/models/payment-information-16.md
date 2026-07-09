
# Payment Information 16

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card8`](../../doc/models/card-8.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard6`](../../doc/models/tokenized-card-6.md) | Optional | - |
| `PaymentType` | [`PaymentType13`](../../doc/models/payment-type-13.md) | Optional | - |
| `Bank` | [`Bank7`](../../doc/models/bank-7.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation16 paymentInformation16 = new PaymentInformation16
{
    Card = new Card8
    {
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Number = "number6",
        SecurityCode = "securityCode2",
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard6
    {
        Cryptogram = "cryptogram0",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        Number = "number2",
        TransactionType = "transactionType4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentType = new PaymentType13
    {
        Method = new Method13
        {
            Name = "name6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Name = "name6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank7
    {
        Account = new Account9
        {
            Number = "number8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Iban = "iban2",
        SwiftCode = "swiftCode0",
        Scheme = "scheme8",
        AccountAlias = new AccountAlias1
        {
            Id = "id4",
            Type = Type2.Email,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

