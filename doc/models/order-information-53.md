
# Order Information 53

*This model accepts additional fields of type object.*

## Structure

`OrderInformation53`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails51`](../../doc/models/amount-details-51.md) | Optional | - |
| `BillTo` | [`BillTo70`](../../doc/models/bill-to-70.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation53 orderInformation53 = new OrderInformation53
{
    AmountDetails = new AmountDetails51
    {
        Currency = "currency0",
        BillingAmount = "billingAmount4",
        SetupFee = "setupFee0",
        Surcharge = new Surcharge3
        {
            Amount = "amount6",
            Description = "description4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo70
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

