
# Payment Information 8

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Bank` | [`Bank1`](../../doc/models/bank-1.md) | Optional | - |
| `Customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier2`](../../doc/models/instrument-identifier-2.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `AccountFeatures` | [`AccountFeatures2`](../../doc/models/account-features-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation8 paymentInformation8 = new PaymentInformation8
{
    Bank = new Bank1
    {
        Account = new Account2
        {
            CorrectedAccountNumber = "correctedAccountNumber4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        CorrectedRoutingNumber = "correctedRoutingNumber0",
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
    ShippingAddress = new ShippingAddress
    {
        Id = "id8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

