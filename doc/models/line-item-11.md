
# Line Item 11

*This model accepts additional fields of type object.*

## Structure

`LineItem11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Total amount for the item. Normally calculated as the unit price times quantity.<br><br>When `orderInformation.lineItems[].productCode` is "gift_card", this is the purchase amount total<br>for prepaid gift cards in major units.<br><br>Example: 123.45 USD = 123<br><br>**Constraints**: *Maximum Length*: `13` |
| `UnitPrice` | `string` | Optional | Per-item price of the product. If line items are present in the request, the unit price is a mandatory field.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Quantity` | `int?` | Optional | Number of units for this order. Must be a non-negative integer.<br><br>The default is `1`. For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of the other values<br>related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Default**: `1`<br><br>**Constraints**: `>= 1`, `<= 999999999` |
| `GiftCardCurrency` | `int?` | Optional | When `orderInformation.lineItems[].productCode` is "gift_card", this is the<br>currency used for the gift card purchase.<br><br>For the possible values, see the [ISO Standard Currency Codes.](http://apps.cybersource.com/library/documentation/sbc/quickref/currencies.pdf) |
| `ProductSku` | `string` | Optional | Product identifier code. Also known as the Stock Keeping Unit (SKU) code for the product.<br><br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is required when `orderInformation.lineItems[].productCode` is not set to **default** or one of the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is<br>required when `orderInformation.lineItems[].productCode` is not `default` or one of the values related to shipping and/or handling.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ProductRisk` | `string` | Optional | Indicates the level of risk for the product. This field can contain one of the following values:<br><br>- `low`: The product is associated with few chargebacks.<br>- `normal`: The product is associated with a normal number of chargebacks.<br>- `high`: The product is associated with many chargebacks.<br><br>**Constraints**: *Maximum Length*: `6` |
| `ProductDescription` | `string` | Optional | Brief description of item. |
| `ProductName` | `string` | Optional | For an authorization or capture transaction (`processingOptions.capture` is `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of<br>the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ProductCode` | `string` | Optional | Type of product. The value for this field is used to identify the product category (electronic, handling, physical,<br>service, or shipping). The default value is `default`.<br><br>If you are performing an authorization transaction (`processingOptions.capture` is set to `false`), and you set<br>this field to a value other than `default` or one of the values related to shipping and/or handling, then<br>`orderInformation.lineItems[].quantity`, `orderInformation.lineItems[].productName`, and<br>`orderInformation.lineItems[].productSku` fields are required.<br><br>Optional field.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>The Product Codes for the tax service are located in the Cybersource Tax Codes guide. Contact Customer Support to request the guide. If you don’t send a tax service Product Code in your tax request, product-based rules or exemptions will not be applied and the transaction will default to fully taxable in the locations where you’ve indicated you need to collect tax [by way of nexus, no nexus, or seller registration number fields].<br><br>**Constraints**: *Maximum Length*: `255` |
| `Gift` | `bool?` | Optional | This field is only used in DM service.<br><br>Determines whether to assign risk to the order if the billing and shipping addresses specify different cities,<br>states, or countries. This field can contain one of the following values:<br><br>- true: Orders are assigned only slight additional risk if billing and shipping addresses are different.<br>- false: Orders are assigned higher additional risk if billing and shipping addresses are different. |
| `DistributorProductSku` | `string` | Optional | Product’s identifier code. This field is inserted into the outgoing message without being parsed or formatted.<br>This field is included as Distributor product SKU (Offer) in the list of API fields with which you can create<br>custom rules.<br><br>**Constraints**: *Maximum Length*: `15` |
| `Passenger` | [`Passenger`](../../doc/models/passenger.md) | Optional | Contains travel-related passenger details used by DM service only. |
| `ShippingDestinationTypes` | `string` | Optional | Destination to where the item will be shipped. Example: Commercial, Residential, Store<br><br>**Constraints**: *Maximum Length*: `50` |
| `TaxAmount` | `string` | Optional | Total tax to apply to the product. This value cannot be negative. The tax amount and the offer amount must<br>be in the same currency. The tax amount field is additive.<br><br>The following example uses a two-exponent currency such as USD:<br><br>1. You include each line item in your request.<br>   ..- 1st line item has amount=10.00, quantity=1, and taxAmount=0.80<br>   ..- 2nd line item has amount=20.00, quantity=1, and taxAmount=1.60<br>2. The total amount authorized will be 32.40, not 30.00 with 2.40 of tax included.<br><br>Optional field.<br><br>#### Airlines processing<br><br>Tax portion of the order amount. This value cannot exceed 99999999999999 (fourteen 9s).<br>Format: English characters only.<br>Optional request field for a line item.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>Note if you send this field in your tax request, the value in the field will override the tax engine<br><br>**Constraints**: *Maximum Length*: `15` |
| `AllowedExportCountries` | `List<string>` | Optional | - |
| `RestrictedExportCountries` | `List<string>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

LineItem11 lineItem11 = new LineItem11
{
    TotalAmount = "totalAmount8",
    UnitPrice = "unitPrice0",
    Quantity = 1,
    GiftCardCurrency = 206,
    ProductSku = "productSKU2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

