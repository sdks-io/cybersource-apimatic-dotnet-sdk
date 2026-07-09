
# Order Information 43

*This model accepts additional fields of type object.*

## Structure

`OrderInformation43`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails41`](../../doc/models/amount-details-41.md) | Optional | - |
| `BillTo` | [`BillTo69`](../../doc/models/bill-to-69.md) | Optional | - |
| `IsCryptocurrencyPurchase` | `string` | Optional | #### Visa Platform Connect :<br><br>This API will contain the Flag that specifies whether the payment is for the purchase of cryptocurrency.<br>Additional values to add :<br>This API will contain the Flag that specifies whether the payment is for the purchase of cryptocurrency.<br>valid values are<br><br>- Y/y, true<br>- N/n, false |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation43 orderInformation43 = new OrderInformation43
{
    AmountDetails = new AmountDetails41
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        Surcharge = new Surcharge1
        {
            Amount = "amount6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo69
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        Address1 = "address16",
        Address2 = "address20",
        Country = "country2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IsCryptocurrencyPurchase = "isCryptocurrencyPurchase6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

