
# Amount Details 32

*This model accepts additional fields of type object.*

## Structure

`AmountDetails32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Grand total for the order. This value cannot be negative. You can include a decimal point (.), but you cannot include any other special characters. CyberSource truncates the amount to the correct number of decimal places<br><br>**Constraints**: *Maximum Length*: `32` |
| `Currency` | `string` | Optional | Currency used for the order<br><br>**Constraints**: *Maximum Length*: `3` |
| `DiscountAmount` | `string` | Optional | Discount amount for the transaction.<br><br>**Constraints**: *Maximum Length*: `32` |
| `ShippingAmount` | `string` | Optional | Aggregate shipping charges for the transactions.<br><br>**Constraints**: *Maximum Length*: `32` |
| `ShippingDiscountAmount` | `string` | Optional | Shipping discount amount for the transaction.<br><br>**Constraints**: *Maximum Length*: `32` |
| `TaxAmount` | `string` | Optional | Total tax amount.<br><br>**Constraints**: *Maximum Length*: `32` |
| `InsuranceAmount` | `string` | Optional | Amount being charged for the insurance fee.<br><br>**Constraints**: *Maximum Length*: `32` |
| `DutyAmount` | `string` | Optional | Amount being charged as duty amount.<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails32 amountDetails32 = new AmountDetails32
{
    TotalAmount = "totalAmount2",
    Currency = "currency8",
    DiscountAmount = "discountAmount0",
    ShippingAmount = "shippingAmount2",
    ShippingDiscountAmount = "shippingDiscountAmount8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

