
# Freight

Contains all of the shipping-related fields for the order.

*This model accepts additional fields of type object.*

## Structure

`Freight`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `string` | Optional | Total freight or shipping and handling charges for the order. When you include this field in your request, you<br>must also include the **totalAmount** field.<br><br>**Constraints**: *Maximum Length*: `13` |
| `Taxable` | `bool?` | Optional | Flag that indicates whether an order is taxable. This value must be true if the sum of all _lineItems[].taxAmount_ values > 0.<br><br>If you do not include any `lineItems[].taxAmount` values in your request, CyberSource does not include<br>`invoiceDetails.taxable` in the data it sends to the processor.<br><br>Possible values:<br><br>- **true**<br>- **false** |
| `TaxRate` | `string` | Optional | Shipping Tax rate applied to the freight amount.<br><br>**Visa**: Valid range is 0.01 to 0.99 (1% to 99%, with only whole percentage values accepted; values with additional<br>decimal places will be truncated).<br><br>**Mastercard**: Valid range is 0.00001 to 0.99999 (0.001% to 99.999%).<br><br>**Constraints**: *Maximum Length*: `7` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Freight freight = new Freight
{
    Amount = "amount8",
    Taxable = false,
    TaxRate = "taxRate6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

