
# Order Information 45

*This model accepts additional fields of type object.*

## Structure

`OrderInformation45`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails43`](../../doc/models/amount-details-43.md) | Optional | - |
| `IsCryptoCurrencyPurchase` | `string` | Optional | This indicates that the funds transfer is for a crypto currency transaction.<br>Optional<br>Y/y, true<br>N/n, false<br><br>**Constraints**: *Maximum Length*: `5` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation45 orderInformation45 = new OrderInformation45
{
    AmountDetails = new AmountDetails43
    {
        TotalAmount = "totalAmount4",
        Currency = "currency0",
        ServiceFee = "serviceFee8",
        ForeignExchangeFee = "foreignExchangeFee4",
        Surcharge = new Surcharge2
        {
            Amount = "amount6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    IsCryptoCurrencyPurchase = "isCryptoCurrencyPurchase4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

