
# Payment Information 36

Contains the payment data for updating in List Management.

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation36`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card124`](../../doc/models/card-124.md) | Optional | - |
| `Bank` | [`Bank14`](../../doc/models/bank-14.md) | Optional | Customer's bank account details |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation36 paymentInformation36 = new PaymentInformation36
{
    Card = new Card124
    {
        Number = "number6",
        Type = "type4",
        Bin = "bin6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank14
    {
        AccountNumber = "accountNumber6",
        Code = "code6",
        Country = "country2",
        Iban = "iban2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

