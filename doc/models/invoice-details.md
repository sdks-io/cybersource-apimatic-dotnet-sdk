
# Invoice Details

*This model accepts additional fields of type object.*

## Structure

`InvoiceDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InvoiceNumber` | `string` | Optional | Invoice Number. |
| `BarcodeNumber` | `string` | Optional | Barcode Number. |
| `ExpirationDate` | `string` | Optional | Expiration Date. |
| `PurchaseOrderNumber` | `string` | Optional | Value used by your customer to identify the order. This value is typically a purchase order number. CyberSource<br>recommends that you do not populate the field with all zeros or nines.<br><br>**Constraints**: *Maximum Length*: `50` |
| `PurchaseOrderDate` | `string` | Optional | Date the order was processed. `Format: YYYY-MM-DD`.<br><br>**Constraints**: *Maximum Length*: `10` |
| `PurchaseContactName` | `string` | Optional | The name of the individual or the company contacted for company authorized purchases.<br><br>**Constraints**: *Maximum Length*: `36` |
| `Taxable` | `bool?` | Optional | Flag that indicates whether an order is taxable. This value must be true if the sum of all _lineItems[].taxAmount_ values > 0.<br><br>If you do not include any `lineItems[].taxAmount` values in your request, CyberSource does not include<br>`invoiceDetails.taxable` in the data it sends to the processor.<br><br>Possible values:<br><br>- **true**<br>- **false** |
| `VatInvoiceReferenceNumber` | `string` | Optional | VAT invoice number associated with the transaction.<br><br>**Constraints**: *Maximum Length*: `15` |
| `CommodityCode` | `string` | Optional | International description code of the overall order’s goods or services or the Categorizes purchases for VAT<br>reporting. Contact your acquirer for a list of codes.<br><br>**Constraints**: *Maximum Length*: `4` |
| `MerchandiseCode` | `int?` | Optional | Identifier for the merchandise. This field is supported only on the processors listed in this field description.<br><br>#### American Express Direct<br><br>Possible value:<br><br>- 1000: Gift card<br><br>#### CyberSource through VisaNet<br><br>This value must be right justified. In Japan, this value is called a _goods code_.<br><br>#### JCN Gateway<br><br>This value must be right justified. In Japan, this value is called a _goods code_. |
| `TransactionAdviceAddendum` | [`List<TransactionAdviceAddendum>`](../../doc/models/transaction-advice-addendum.md) | Optional | - |
| `ReferenceDataCode` | `string` | Optional | Code that identifies the value of the `referenceDataNumber` field.<br><br>This field is a pass-through, which means that CyberSource does not verify the value or modify it in any way<br>before sending it to the processor.<br><br>**Constraints**: *Maximum Length*: `3` |
| `ReferenceDataNumber` | `string` | Optional | Reference number. The meaning of this value is identified by the value of the `referenceDataCode` field.<br><br>This field is a pass-through, which means that CyberSource does not verify the value or modify it in any way<br>before sending it to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `SalesSlipNumber` | `int?` | Optional | Transaction identifier that is generated. You have the option of printing the sales slip number on the receipt.<br>This field is supported only on Cybersource through Visanet and JCN gateway.<br><br>Optional field.<br><br>#### Card Present processing message<br><br>If you included this field in the request, the returned value is the value that you sent in the request.<br>If you did not include this field in the request, the system generated this value for you.<br><br>The difference between this reply field and the `processorInformation.systemTraceAuditNumber` field is that the<br>system generates the system trace audit number (STAN), and you must print the receipt number on the receipt;<br>whereas you can generate the sales slip number, and you can choose to print the sales slip number on the receipt.<br><br>**Constraints**: `<= 99999` |
| `InvoiceDate` | `string` | Optional | Date of the tax calculation. Use format YYYYMMDD. You can provide a date in the past if you are calculating tax for a refund and want to know what the tax was on the date the order was placed.<br>You can provide a date in the future if you are calculating the tax for a future date, such as an upcoming tax holiday.<br><br>The default is the date, in Pacific time, that the bank receives the request.<br>Keep this in mind if you are in a different time zone and want the tax calculated with the rates that are applicable on a specific date.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Constraints**: *Maximum Length*: `8` |
| `CostCenter` | `string` | Optional | Cost centre of the merchant<br><br>**Constraints**: *Maximum Length*: `25` |
| `IssuerMessage` | `string` | Optional | Text message from the issuer. If you give the customer a receipt, display this value on the receipt.<br><br>**Constraints**: *Maximum Length*: `41` |
| `ProductDescription` | `string` | Optional | Brief description of item. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

InvoiceDetails invoiceDetails = new InvoiceDetails
{
    InvoiceNumber = "invoiceNumber8",
    BarcodeNumber = "barcodeNumber8",
    ExpirationDate = "expirationDate2",
    PurchaseOrderNumber = "purchaseOrderNumber8",
    PurchaseOrderDate = "purchaseOrderDate4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

