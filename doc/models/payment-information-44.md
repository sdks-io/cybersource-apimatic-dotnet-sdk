
# Payment Information 44

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation44`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentType` | [`PaymentType23`](../../doc/models/payment-type-23.md) | Optional | - |
| `Customer` | [`Customer10`](../../doc/models/customer-10.md) | Optional | - |
| `Card` | [`Card132`](../../doc/models/card-132.md) | Optional | - |
| `Bank` | [`Bank16`](../../doc/models/bank-16.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation44 paymentInformation44 = new PaymentInformation44
{
    PaymentType = new PaymentType23
    {
        Type = "type6",
        Method = "method0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer10
    {
        CustomerId = "customerId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Card = new Card132
    {
        Suffix = "suffix4",
        Prefix = "prefix4",
        Type = "type4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank16
    {
        Account = new Account19
        {
            Suffix = "suffix0",
            Prefix = "prefix8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

