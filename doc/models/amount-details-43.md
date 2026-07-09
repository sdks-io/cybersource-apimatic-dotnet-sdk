
# Amount Details 43

*This model accepts additional fields of type object.*

## Structure

`AmountDetails43`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Required | The total amount of the funds transfer including all fees.<br><br>This value cannot be negative.  <br>You can include a decimal point (.), but no other special characters.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Currency` | `string` | Required | Use a 3-character alpha currency code for currency of the sender.<br><br>ISO standard currencies: [http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf)<br><br>Currency must be supported by the processor.<br><br>**Constraints**: *Maximum Length*: `3` |
| `ServiceFee` | `string` | Optional | When present, this field contains the sender's surcharge as assessed by the originator. Values in this field must be in the same currency and format as defined in the amount field.<br><br>**Constraints**: *Maximum Length*: `8` |
| `ForeignExchangeFee` | `string` | Optional | When present, this field contains the sender's foreign exchange markup fee (markup above the wholesale or VisaNet exchange rate as assessed by the originator). Values in this field must be in the same currency and format as defined in the amount field.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Surcharge` | [`Surcharge2`](../../doc/models/surcharge-2.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails43 amountDetails43 = new AmountDetails43
{
    TotalAmount = "totalAmount6",
    Currency = "currency2",
    ServiceFee = "serviceFee0",
    ForeignExchangeFee = "foreignExchangeFee6",
    Surcharge = new Surcharge2
    {
        Amount = "amount6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

