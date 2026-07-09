
# Payment Information 4

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `Card` | [`Card3`](../../doc/models/card-3.md) | Optional | - |
| `PaymentType` | [`PaymentType2`](../../doc/models/payment-type-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation4 paymentInformation4 = new PaymentInformation4
{
    Customer = new Customer
    {
        CustomerId = "customerId4",
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Card = new Card3
    {
        SourceAccountType = "sourceAccountType0",
        SourceAccountTypeDetails = "sourceAccountTypeDetails0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentType = new PaymentType2
    {
        Method = new Method2
        {
            Name = "name6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

