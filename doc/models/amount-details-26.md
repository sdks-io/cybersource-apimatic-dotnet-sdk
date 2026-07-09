
# Amount Details 26

*This model accepts additional fields of type object.*

## Structure

`AmountDetails26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Grand total for the order. This value cannot be negative. You can include a decimal point (.), but you cannot include any other special characters. CyberSource truncates the amount to the correct number of decimal places<br><br>**Constraints**: *Maximum Length*: `10` |
| `Currency` | `string` | Optional | Currency used for the order<br><br>**Constraints**: *Maximum Length*: `5` |
| `SubTotalAmount` | `string` | Optional | Shipping discount amount for the transaction. If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `HandlingAmount` | `string` | Optional | Aggregate handling charges for the transaction. If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `ShippingAmount` | `string` | Optional | Aggregate shipping charges for the transaction If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `ShippingDiscountAmount` | `string` | Optional | Shipping discount amount for the transaction. If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `TaxAmount` | `string` | Optional | Total tax amount. When the purchaseTotals_ taxAmount and ap_subtotalAmount fields are included in the request, do not include the tax amount as part of the subtotal amount calculation.<br><br>**Constraints**: *Maximum Length*: `10` |
| `InsuranceAmount` | `string` | Optional | Amount being charged for the insurance fee. Only supported when the payment_method is set to paypal.<br><br>**Constraints**: *Maximum Length*: `15` |
| `GiftWrapAmount` | `string` | Optional | Amount being charged as gift wrap fee.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails26 amountDetails26 = new AmountDetails26
{
    TotalAmount = "totalAmount2",
    Currency = "currency8",
    SubTotalAmount = "subTotalAmount8",
    HandlingAmount = "handlingAmount4",
    ShippingAmount = "shippingAmount8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

