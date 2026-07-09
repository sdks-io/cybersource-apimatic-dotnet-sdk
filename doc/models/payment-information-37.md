
# Payment Information 37

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation37`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card125`](../../doc/models/card-125.md) | Optional | - |
| `Customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier2`](../../doc/models/instrument-identifier-2.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard`](../../doc/models/tokenized-card.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation37 paymentInformation37 = new PaymentInformation37
{
    Card = new Card125
    {
        Type = "type4",
        Number = "number6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        SourceAccountType = "sourceAccountType0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer
    {
        CustomerId = "customerId4",
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstrument = new PaymentInstrument
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InstrumentIdentifier = new InstrumentIdentifier2
    {
        Id = "id4",
        State = "state0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard
    {
        Number = "number2",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        Type = "type0",
        Cryptogram = "cryptogram0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

