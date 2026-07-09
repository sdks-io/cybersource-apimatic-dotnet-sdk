
# Invoice Details 4

*This model accepts additional fields of type object.*

## Structure

`InvoiceDetails4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PurchaseOrderNumber` | `string` | Optional | Value used by your customer to identify the order. This value is typically a purchase order number. CyberSource<br>recommends that you do not populate the field with all zeros or nines.<br><br>**Constraints**: *Maximum Length*: `50` |
| `PurchaseOrderDate` | `string` | Optional | Date the order was processed. `Format: YYYY-MM-DD`.<br><br>**Constraints**: *Maximum Length*: `10` |
| `PurchaseContactName` | `string` | Optional | The name of the individual or the company contacted for company authorized purchases.<br><br>**Constraints**: *Maximum Length*: `36` |
| `Taxable` | `bool?` | Optional | Flag that indicates whether an order is taxable. This value must be true if the sum of all _lineItems[].taxAmount_ values > 0.<br><br>If you do not include any `lineItems[].taxAmount` values in your request, CyberSource does not include<br>`invoiceDetails.taxable` in the data it sends to the processor.<br><br>Possible values:<br><br>- **true**<br>- **false** |
| `VatInvoiceReferenceNumber` | `string` | Optional | VAT invoice number associated with the transaction.<br><br>**Constraints**: *Maximum Length*: `15` |
| `CommodityCode` | `string` | Optional | International description code of the overall order’s goods or services or the Categorizes purchases for VAT<br>reporting. Contact your acquirer for a list of codes.<br><br>**Constraints**: *Maximum Length*: `4` |
| `TransactionAdviceAddendum` | [`List<TransactionAdviceAddendum>`](../../doc/models/transaction-advice-addendum.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceDetails4 invoiceDetails4 = new InvoiceDetails4
{
    PurchaseOrderNumber = "purchaseOrderNumber6",
    PurchaseOrderDate = "purchaseOrderDate2",
    PurchaseContactName = "purchaseContactName2",
    Taxable = false,
    VatInvoiceReferenceNumber = "vatInvoiceReferenceNumber2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

