
# Payment Information 33

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card121`](../../doc/models/card-121.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard15`](../../doc/models/tokenized-card-15.md) | Optional | - |
| `FluidData` | [`FluidData4`](../../doc/models/fluid-data-4.md) | Optional | - |
| `Customer` | [`Customer50`](../../doc/models/customer-50.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation33 paymentInformation33 = new PaymentInformation33
{
    Card = new Card121
    {
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Number = "number6",
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard15
    {
        TransactionType = "transactionType4",
        Type = "type0",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        Number = "number2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FluidData = new FluidData4
    {
        MValue = "value0",
        KeySerialNumber = "keySerialNumber4",
        Descriptor = "descriptor0",
        Encoding = "encoding0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer50
    {
        CustomerId = "customerId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

