
# Processing Information 7

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the payment to invoke bundled services along with payment status.<br><br>Possible values are one or more of follows:<br><br>- `AP_REFUND`: Use this when Alternative Payment Refund service is requested. |
| `PaymentSolution` | `string` | Optional | Type of digital payment solution for the transaction. Possible Values:<br><br>- `visacheckout`: Visa Checkout. This value is required for Visa Checkout transactions. For details, see `payment_solution` field description in [Visa Checkout Using the REST API.](https://developer.cybersource.com/content/dam/docs/cybs/en-us/apifields/reference/all/rest/api-fields.pdf)<br>- `001`: Apple Pay.<br>- `004`: Cybersource In-App Solution.<br>- `005`: Masterpass. This value is required for Masterpass transactions on OmniPay Direct.<br>- `006`: Android Pay.<br>- `007`: Chase Pay.<br>- `008`: Samsung Pay.<br>- `012`: Google Pay.<br>- `013`: Cybersource P2PE Decryption<br>- `014`: Mastercard credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `015`: Visa credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `027`: Click to Pay.<br><br>**Constraints**: *Maximum Length*: `12` |
| `ReconciliationId` | `string` | Optional | Please check with Cybersource customer support to see if your merchant account is configured correctly so you<br>can include this field in your request.<br><br>* For Payouts: max length for FDCCompass is String (22).<br><br>**Constraints**: *Maximum Length*: `60` |
| `LinkId` | `string` | Optional | Value that links the current authorization request to the original authorization request or previous declined Merchant Initiated Debt Recovery Transactions . Set this value<br>to the ID that was returned in the reply message from the original authorization request or previous declined Merchant Initiated Debt Recovery Transactions.<br><br>This value is used for:<br><br>- Partial authorizations<br>- Split shipments<br>- Merchant Initiated Debt Recovery Transactions for Visa Platform Connect and China Union Pay merchants<br><br>**Constraints**: *Maximum Length*: `26` |
| `ReportGroup` | `string` | Optional | Attribute that lets you define custom grouping for your processor reports. This field is supported only for **Worldpay VAP**.<br><br>**Constraints**: *Maximum Length*: `25` |
| `VisaCheckoutId` | `string` | Optional | Identifier for the **Visa Checkout** order. Visa Checkout provides a unique order ID for every transaction in<br>the Visa Checkout **callID** field.<br><br>**Constraints**: *Maximum Length*: `48` |
| `PurchaseLevel` | `string` | Optional | Set this field to 3 to indicate that the request includes Level III data.<br><br>**Constraints**: *Maximum Length*: `1` |
| `RecurringOptions` | [`RecurringOptions1`](../../doc/models/recurring-options-1.md) | Optional | - |
| `IndustryDataType` | `string` | Optional | Indicates that the transaction includes industry-specific data.<br><br>Possible Values:<br><br>- `airline`<br>- `restaurant`<br>- `lodging`<br>- `auto_rental`<br>- `transit`<br>- `healthcare_medical`<br>- `healthcare_transit`<br>- `transit`<br><br>#### Card Present, Airlines and Auto Rental<br><br>You must set this field to `airline` in order for airline data to be sent to the processor. For example, if this<br>field is not set to `airline` or is not included in the request, no airline data is sent to the processor.<br><br>You must set this field to `restaurant` in order for restaurant data to be sent to the processor. When this field<br>is not set to `restaurant` or is not included in the request, no restaurant data is sent to the processor.<br><br>You must set this field to `auto_rental` in order for auto rental data to be sent to the processor. For example, if this<br>field is not set to `auto_rental` or is not included in the request, no auto rental data is sent to the processor.<br><br>Restaurant data is supported only on CyberSource through VisaNet.<br><br>**Constraints**: *Maximum Length*: `20` |
| `PaymentType` | `string` | Optional | Identifier for the payment type |
| `RefundOptions` | [`RefundOptions`](../../doc/models/refund-options.md) | Optional | - |
| `TransactionTypeIndicator` | `string` | Optional | This field is used identify the type of payment transaction taking place. This field is applicable for MasterCard transactions only.<br>Possible values:<br><br>- 201- Mastercard Rebate<br>- 202- rePower Load Value<br>- 203- Gaming Re-pay<br>- 204- General Person-to-Person<br>- 205- General Transfer to Own Account<br>- 206- Agent Cash Out<br>- 207- Payment of Own Credit Card Bill<br>- 208- Business Disbursement<br>- 209- Government/Non-Profit Disbursement<br>- 210- Rapid Merchant Settlement<br>- 211- Cash in at ATM (Usage limited to specific countries)<br>- 212- Cash in at Point of Sale (Usage limited to specific countries)<br>- 213- General Business to Business Transfer<br>- 214- Mastercard Merchant Presented QR<br>- 215- Mastercard Merchant Presented QR Refund Payment<br>- 216- Utility Payments (for Brazil domestic use only)<br>- 217- Government Services (for Brazil domestic use only)<br>- 218- Mobile phone top-ups (for Brazil domestic use only)<br>- 219- Coupon booklet payments (for Brazil domestic use only)<br>- 220- General Person-to-Person Transfer<br>- 221- Person-to-Person Transfer to Card Account<br>- 222- General Transfer to Own Account<br>- 223- Agent Cash Out<br>- 224- Payment of Own Credit Card Bill<br>- 225- Business Disbursement<br>- 226- Transfer to Own Staged Digital Wallet Account<br>- 227- Transfer to Own Debit or Prepaid Account<br>- 228- General Business-to-Business Transfer<br>- 229- Installment-based repayment<br>- 230- Mastercard ATM Cash Pick-Up Transaction<br>- 231- Cryptocurrency<br>- 232- High-risk Securities<br><br>**Constraints**: *Maximum Length*: `3` |
| `MerchantVerificationValue` | `string` | Optional | The override value of the Merchant Verification Value (MVV) received by various card brands. MVV refers to the value assigned by the card brand/network to identify participation in select merchant programs.<br><br>Sample value for Visa: `101010`<br><br>**Constraints**: *Maximum Length*: `25` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessingInformation7 processingInformation7 = new ProcessingInformation7
{
    ActionList = new List<string>
    {
        "actionList9",
        "actionList0",
        "actionList1",
    },
    PaymentSolution = "paymentSolution0",
    ReconciliationId = "reconciliationId0",
    LinkId = "linkId4",
    ReportGroup = "reportGroup8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

