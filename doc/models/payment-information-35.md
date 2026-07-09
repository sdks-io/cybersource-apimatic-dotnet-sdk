
# Payment Information 35

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation35`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card123`](../../doc/models/card-123.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard17`](../../doc/models/tokenized-card-17.md) | Optional | - |
| `FluidData` | [`FluidData`](../../doc/models/fluid-data.md) | Optional | - |
| `Customer` | [`Customer51`](../../doc/models/customer-51.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation35 paymentInformation35 = new PaymentInformation35
{
    Card = new Card123
    {
        Type = "type4",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Number = "number6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard17
    {
        TransactionType = "transactionType4",
        Type = "type0",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        Number = "number2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FluidData = new FluidData
    {
        KeySerialNumber = "keySerialNumber4",
        Descriptor = "descriptor0",
        MValue = "value0",
        Encoding = "encoding0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer51
    {
        CustomerId = "customerId4",
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

