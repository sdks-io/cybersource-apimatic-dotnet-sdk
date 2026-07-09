
# Line Item 12

*This model accepts additional fields of type object.*

## Structure

`LineItem12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Total amount for the item. Normally calculated as the unit price times quantity.<br><br>When `orderInformation.lineItems[].productCode` is "gift_card", this is the purchase amount total<br>for prepaid gift cards in major units.<br><br>Example: 123.45 USD = 123<br><br>**Constraints**: *Maximum Length*: `13` |
| `UnitPrice` | `string` | Required | Per-item price of the product. This value for this field cannot be negative.<br><br>You must include either this field or the request-level field `orderInformation.amountDetails.totalAmount` in your request.<br><br>You can include a decimal point (.), but you cannot include any other special characters.<br>The value is truncated to the correct number of decimal places.<br><br>#### DCC with a Third-Party Provider<br><br>Set this field to the converted amount that was returned by the DCC provider. You must include either<br>the 1st line item in the order and this field, or the request-level field `orderInformation.amountDetails.totalAmount` in your request.<br><br>#### Tax Calculation<br><br>Required field for U.S., Canadian, international and value added taxes.<br><br>#### Zero Amount Authorizations<br><br>If your processor supports zero amount authorizations, you can set this field to 0 for the<br>authorization to check if the card is lost or stolen.<br><br>#### Maximum Field Lengths<br><br>For GPN and JCN Gateway: Decimal (10)<br>All other processors: Decimal (15)<br><br>**Constraints**: *Maximum Length*: `15` |
| `Quantity` | `int?` | Optional | Number of units for this order. Must be a non-negative integer.<br><br>The default is `1`. For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of the other values<br>related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Default**: `1`<br><br>**Constraints**: `>= 1`, `<= 999999999` |
| `GiftCardCurrency` | `int?` | Optional | When `orderInformation.lineItems[].productCode` is "gift_card", this is the<br>currency used for the gift card purchase.<br><br>For the possible values, see the [ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf) |
| `ProductSku` | `string` | Optional | Product identifier code. Also known as the Stock Keeping Unit (SKU) code for the product.<br><br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is required when `orderInformation.lineItems[].productCode` is not set to **default** or one of the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is<br>required when `orderInformation.lineItems[].productCode` is not `default` or one of the values related to shipping and/or handling.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ProductDescription` | `string` | Optional | Brief description of item. |
| `ProductName` | `string` | Optional | For an authorization or capture transaction (`processingOptions.capture` is `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of<br>the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Passenger` | [`Passenger`](../../doc/models/passenger.md) | Optional | Contains travel-related passenger details used by DM service only. |
| `ShippingDestinationTypes` | `string` | Optional | Destination to where the item will be shipped. Example: Commercial, Residential, Store<br><br>**Constraints**: *Maximum Length*: `50` |
| `TaxAmount` | `string` | Optional | Total tax to apply to the product. This value cannot be negative. The tax amount and the offer amount must<br>be in the same currency. The tax amount field is additive.<br><br>The following example uses a two-exponent currency such as USD:<br><br>1. You include each line item in your request.<br>   ..- 1st line item has amount=10.00, quantity=1, and taxAmount=0.80<br>   ..- 2nd line item has amount=20.00, quantity=1, and taxAmount=1.60<br>2. The total amount authorized will be 32.40, not 30.00 with 2.40 of tax included.<br><br>Optional field.<br><br>#### Airlines processing<br><br>Tax portion of the order amount. This value cannot exceed 99999999999999 (fourteen 9s).<br>Format: English characters only.<br>Optional request field for a line item.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>Note if you send this field in your tax request, the value in the field will override the tax engine<br><br>**Constraints**: *Maximum Length*: `15` |
| `ShippingAddress1` | `string` | Optional | Address where item will be shipped<br><br>**Constraints**: *Maximum Length*: `50` |
| `ShippingAddress2` | `string` | Optional | Address where item will be shipped<br><br>**Constraints**: *Maximum Length*: `50` |
| `ShippingCity` | `string` | Optional | City where item will be shipped<br><br>**Constraints**: *Maximum Length*: `20` |
| `ShippingCountryCode` | `string` | Optional | Country where item will be shipped<br><br>**Constraints**: *Maximum Length*: `10` |
| `ShippingFirstName` | `string` | Optional | Customer's first name<br><br>**Constraints**: *Maximum Length*: `20` |
| `ShippingLastName` | `string` | Optional | Customer's last name<br><br>**Constraints**: *Maximum Length*: `20` |
| `ShippingMiddleName` | `string` | Optional | Customer's middle name<br><br>**Constraints**: *Maximum Length*: `20` |
| `ShippingPhone` | `int?` | Optional | Phone number where item will be shipped |
| `ShippingPostalCode` | `int?` | Optional | Postal code where item will be shipped |
| `ShippingState` | `string` | Optional | State where item will be shipped<br><br>**Constraints**: *Maximum Length*: `20` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

LineItem12 lineItem12 = new LineItem12
{
    UnitPrice = "unitPrice0",
    TotalAmount = "totalAmount8",
    Quantity = 1,
    GiftCardCurrency = 170,
    ProductSku = "productSKU2",
    ProductDescription = "productDescription2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

