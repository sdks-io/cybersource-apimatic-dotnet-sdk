
# Order Information 33

*This model accepts additional fields of type object.*

## Structure

`OrderInformation33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails34`](../../doc/models/amount-details-34.md) | Optional | - |
| `BillTo` | [`BillTo20`](../../doc/models/bill-to-20.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation33 orderInformation33 = new OrderInformation33
{
    AmountDetails = new AmountDetails34
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo20
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        Address1 = "address16",
        Locality = "locality8",
        AdministrativeArea = "administrativeArea4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

