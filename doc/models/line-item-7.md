
# Line Item 7

List of the line items from the order, which are included in an invoice.

*This model accepts additional fields of type object.*

## Structure

`LineItem7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProductSku` | `string` | Optional | Product identifier code. Also known as the Stock Keeping Unit (SKU) code for the product.<br><br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is required when `orderInformation.lineItems[].productCode` is not set to **default** or one of the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is<br>required when `orderInformation.lineItems[].productCode` is not `default` or one of the values related to shipping and/or handling.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ProductName` | `string` | Optional | For an authorization or capture transaction (`processingOptions.capture` is `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of<br>the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Quantity` | `int?` | Optional | Number of units for this order. Must be a non-negative integer.<br><br>The default is `1`. For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of the other values<br>related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Default**: `1`<br><br>**Constraints**: `>= 1`, `<= 999999999` |
| `UnitPrice` | `string` | Optional | Per-item price of the product. This value for this field cannot be negative.<br><br>You must include either this field or the request-level field `orderInformation.amountDetails.totalAmount` in your request.<br><br>You can include a decimal point (.), but you cannot include any other special characters.<br>The value is truncated to the correct number of decimal places.<br><br>#### DCC with a Third-Party Provider<br><br>Set this field to the converted amount that was returned by the DCC provider. You must include either<br>the 1st line item in the order and this field, or the request-level field `orderInformation.amountDetails.totalAmount` in your request.<br><br>#### Tax Calculation<br><br>Required field for U.S., Canadian, international and value added taxes.<br><br>#### Zero Amount Authorizations<br><br>If your processor supports zero amount authorizations, you can set this field to 0 for the<br>authorization to check if the card is lost or stolen.<br><br>#### Maximum Field Lengths<br><br>For GPN and JCN Gateway: Decimal (10)<br>All other processors: Decimal (15)<br><br>**Constraints**: *Maximum Length*: `15` |
| `DiscountAmount` | `string` | Optional | Discount applied to the item.<br><br>**Constraints**: *Maximum Length*: `13` |
| `DiscountRate` | `string` | Optional | Rate the item is discounted. Maximum of 2 decimal places.<br><br>Example 5.25 (=5.25%)<br><br>**Constraints**: *Maximum Length*: `6` |
| `TaxAmount` | `string` | Optional | Total tax to apply to the product. This value cannot be negative. The tax amount and the offer amount must<br>be in the same currency. The tax amount field is additive.<br><br>The following example uses a two-exponent currency such as USD:<br><br>1. You include each line item in your request.<br>   ..- 1st line item has amount=10.00, quantity=1, and taxAmount=0.80<br>   ..- 2nd line item has amount=20.00, quantity=1, and taxAmount=1.60<br>2. The total amount authorized will be 32.40, not 30.00 with 2.40 of tax included.<br><br>Optional field.<br><br>#### Airlines processing<br><br>Tax portion of the order amount. This value cannot exceed 99999999999999 (fourteen 9s).<br>Format: English characters only.<br>Optional request field for a line item.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>Note if you send this field in your tax request, the value in the field will override the tax engine<br><br>**Constraints**: *Maximum Length*: `15` |
| `TaxRate` | `string` | Optional | Tax rate applied to the item.<br><br>**Visa**: Valid range is 0.01 to 0.99 (1% to 99%, with only whole percentage values accepted; values with additional<br>decimal places will be truncated).<br><br>**Mastercard**: Valid range is 0.00001 to 0.99999 (0.001% to 99.999%).<br><br>**Constraints**: *Maximum Length*: `7` |
| `TotalAmount` | `string` | Optional | Total amount for the item. Normally calculated as the unit price times quantity.<br><br>When `orderInformation.lineItems[].productCode` is "gift_card", this is the purchase amount total<br>for prepaid gift cards in major units.<br><br>Example: 123.45 USD = 123<br><br>**Constraints**: *Maximum Length*: `13` |
| `ProductCode` | `string` | Optional | Type of product. The value for this field is used to identify the product category (electronic, handling, physical,<br>service, or shipping). The default value is `default`.<br><br>If you are performing an authorization transaction (`processingOptions.capture` is set to `false`), and you set<br>this field to a value other than `default` or one of the values related to shipping and/or handling, then<br>`orderInformation.lineItems[].quantity`, `orderInformation.lineItems[].productName`, and<br>`orderInformation.lineItems[].productSku` fields are required.<br><br>Optional field.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>The Product Codes for the tax service are located in the Cybersource Tax Codes guide. Contact Customer Support to request the guide. If you don’t send a tax service Product Code in your tax request, product-based rules or exemptions will not be applied and the transaction will default to fully taxable in the locations where you’ve indicated you need to collect tax [by way of nexus, no nexus, or seller registration number fields].<br><br>**Constraints**: *Maximum Length*: `255` |
| `ProductDescription` | `string` | Optional | Brief description of item. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

LineItem7 lineItem7 = new LineItem7
{
    ProductSku = "productSku6",
    ProductName = "productName4",
    Quantity = 1,
    UnitPrice = "unitPrice0",
    DiscountAmount = "discountAmount6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

