
# Line Item 15

*This model accepts additional fields of type object.*

## Structure

`LineItem15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UnitPrice` | `string` | Optional | Per-item price of the product. If line items are present in the request, the unit price is a mandatory field.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AllowedExportCountries` | `List<string>` | Optional | - |
| `RestrictedExportCountries` | `List<string>` | Optional | - |
| `Quantity` | `int?` | Optional | Number of units for this order. Must be a non-negative integer.<br><br>The default is `1`. For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of the other values<br>related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Default**: `1`<br><br>**Constraints**: `>= 1`, `<= 999999999` |
| `ProductSku` | `string` | Optional | Product identifier code. Also known as the Stock Keeping Unit (SKU) code for the product.<br><br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is required when `orderInformation.lineItems[].productCode` is not set to **default** or one of the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>For an authorization or capture transaction (`processingOptions.capture` is set to `true` or `false`), this field is<br>required when `orderInformation.lineItems[].productCode` is not `default` or one of the values related to shipping and/or handling.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ProductRisk` | `string` | Optional | Indicates the level of risk for the product. This field can contain one of the following values:<br><br>- `low`: The product is associated with few chargebacks.<br>- `normal`: The product is associated with a normal number of chargebacks.<br>- `high`: The product is associated with many chargebacks.<br><br>**Constraints**: *Maximum Length*: `6` |
| `ProductName` | `string` | Optional | For an authorization or capture transaction (`processingOptions.capture` is `true` or `false`),<br>this field is required when `orderInformation.lineItems[].productCode` is not `default` or one of<br>the other values that are related to shipping and/or handling.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ProductCode` | `string` | Optional | Type of product. The value for this field is used to identify the product category (electronic, handling, physical,<br>service, or shipping). The default value is `default`.<br><br>If you are performing an authorization transaction (`processingOptions.capture` is set to `false`), and you set<br>this field to a value other than `default` or one of the values related to shipping and/or handling, then<br>`orderInformation.lineItems[].quantity`, `orderInformation.lineItems[].productName`, and<br>`orderInformation.lineItems[].productSku` fields are required.<br><br>Optional field.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>The Product Codes for the tax service are located in the Cybersource Tax Codes guide. Contact Customer Support to request the guide. If you don’t send a tax service Product Code in your tax request, product-based rules or exemptions will not be applied and the transaction will default to fully taxable in the locations where you’ve indicated you need to collect tax [by way of nexus, no nexus, or seller registration number fields].<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

LineItem15 lineItem15 = new LineItem15
{
    UnitPrice = "unitPrice6",
    AllowedExportCountries = new List<string>
    {
        "allowedExportCountries2",
        "allowedExportCountries3",
        "allowedExportCountries4",
    },
    RestrictedExportCountries = new List<string>
    {
        "restrictedExportCountries4",
        "restrictedExportCountries5",
        "restrictedExportCountries6",
    },
    Quantity = 1,
    ProductSku = "productSKU8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

