
# Processing Information 69

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation69`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BinSource` | `string` | Optional | Bin Source File Identifier.<br>Possible values:<br><br>- itmx<br>- rupay |
| `IndustryDataType` | `string` | Optional | Indicates that the transaction includes industry-specific data.<br><br>Possible Values:<br><br>- `airline`<br>- `restaurant`<br>- `lodging`<br>- `auto_rental`<br>- `transit`<br>- `healthcare_medical`<br>- `healthcare_transit`<br>- `transit`<br><br>#### Card Present, Airlines and Auto Rental<br><br>You must set this field to `airline` in order for airline data to be sent to the processor. For example, if this<br>field is not set to `airline` or is not included in the request, no airline data is sent to the processor.<br><br>You must set this field to `restaurant` in order for restaurant data to be sent to the processor. When this field<br>is not set to `restaurant` or is not included in the request, no restaurant data is sent to the processor.<br><br>You must set this field to `auto_rental` in order for auto rental data to be sent to the processor. For example, if this<br>field is not set to `auto_rental` or is not included in the request, no auto rental data is sent to the processor.<br><br>Restaurant data is supported only on CyberSource through VisaNet.<br><br>**Constraints**: *Maximum Length*: `20` |
| `PaymentSolution` | `string` | Optional | Type of digital payment solution for the transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `CommerceIndicator` | `string` | Optional | Type of transaction. Some payment card companies use this information when determining discount rates.<br><br>#### Used by<br><br>**Authorization**<br>Required payer authentication transactions; otherwise, optional.<br>**Credit**<br>Required for standalone credits on Chase Paymentech solutions; otherwise, optional.<br><br>The list of valid values in this field depends on your processor.<br><br>#### Ingenico ePayments<br><br>When you omit this field for Ingenico ePayments, the processor uses the default transaction type they have on file for you instead of the default value<br><br>#### Card Present<br><br>You must set this field to `retail`. This field is required for a card-present transaction. Note that this should ONLY be<br>used when the cardholder and card are present at the time of the transaction.<br>For all keyed transactions originated from a POS terminal where the cardholder and card are not present, commerceIndicator<br>should be submitted as “moto"<br><br>**Constraints**: *Maximum Length*: `20` |
| `CommerceIndicatorLabel` | `string` | Optional | Type of transaction. Some payment card companies use this information when determining discount rates.<br><br>#### Used by<br><br>**Authorization**<br>Required payer authentication transactions; otherwise, optional.<br>**Credit**<br>Required for standalone credits on Chase Paymentech solutions; otherwise, optional.<br><br>The list of valid values in this field depends on your processor.<br><br>#### Ingenico ePayments<br><br>When you omit this field for Ingenico ePayments, the processor uses the default transaction type they have on file for you<br>instead of the default value<br><br>#### Card Present<br><br>You must set this field to `retail`. This field is required for a card-present transaction. Note that this should ONLY be<br>used when the cardholder and card are present at the time of the transaction.<br>For all keyed transactions originated from a POS terminal where the cardholder and card are not present, commerceIndicator<br>should be submitted as `moto`<br><br>**Constraints**: *Maximum Length*: `20` |
| `BusinessApplicationId` | `string` | Optional | Required for AFT and OCT transactions.<br><br>Given below is a list of all the BAI values available. However, the processors may support only few specific BAI values.<br><br>- AA : Account-to-account<br>- BB : Supplier Payments<br>- BI : Bank-Initiated P2P Money Transfer<br>- BP : Non-Card Bill Pay/Bill Pay<br>- CD : Cash Deposit<br>- CP : Credit card Bill Payment<br>- FD : Funds disbursement<br>- FT : Funds transfer<br>- GD : Government Disbursement<br>- GP : Gambling payout (non-online gambling)<br>- LO : Loyalty credits and rebates<br>- MD : Merchant Settlement<br>- OG : Online Gambling Payout<br>- PD : Payroll and pension disbursement<br>- PP : Person-to-Person or Peer-to-Peer<br>- TU : Top up, prepaid load<br>- WT : Digital wallet |
| `AuthorizationOptions` | [`AuthorizationOptions5`](../../doc/models/authorization-options-5.md) | Optional | - |
| `BankTransferOptions` | [`BankTransferOptions23`](../../doc/models/bank-transfer-options-23.md) | Optional | - |
| `CaptureOptions` | [`CaptureOptions3`](../../doc/models/capture-options-3.md) | Optional | - |
| `ReconciliationId` | `string` | Optional | Reference number for the transaction.<br>Depending on how your Cybersource account is configured, this value could either be provided in the API request or generated by CyberSource.<br>The actual value used in the request to the processor is provided back to you by Cybersource in the response.<br><br>**Constraints**: *Maximum Length*: `60` |
| `JapanPaymentOptions` | [`JapanPaymentOptions3`](../../doc/models/japan-payment-options-3.md) | Optional | - |
| `ValidationLevel` | `int?` | Optional | Enter 1 for routing and account number validation. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation69 processingInformation69 = new ProcessingInformation69
{
    BinSource = "binSource4",
    IndustryDataType = "industryDataType2",
    PaymentSolution = "paymentSolution0",
    CommerceIndicator = "commerceIndicator0",
    CommerceIndicatorLabel = "commerceIndicatorLabel8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

