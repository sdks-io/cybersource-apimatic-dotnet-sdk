
# Payment Information 34

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card121`](../../doc/models/card-121.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard16`](../../doc/models/tokenized-card-16.md) | Optional | - |
| `FluidData` | [`FluidData4`](../../doc/models/fluid-data-4.md) | Optional | - |
| `Customer` | [`Customer51`](../../doc/models/customer-51.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation34 paymentInformation34 = new PaymentInformation34
{
    Card = new Card121
    {
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Number = "number6",
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard16
    {
        TransactionType = "transactionType4",
        Type = "type0",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        Cryptogram = "cryptogram0",
        SecurityCode = "securityCode6",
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
    Customer = new Customer51
    {
        CustomerId = "customerId4",
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

