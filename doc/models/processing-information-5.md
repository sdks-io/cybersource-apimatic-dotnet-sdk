
# Processing Information 5

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentSolution` | `string` | Optional | Type of digital payment solution for the transaction. Possible Values:<br><br>- `visacheckout`: Visa Checkout. This value is required for Visa Checkout transactions. For details, see `payment_solution` field description in [Visa Checkout Using the REST API.](https://developer.cybersource.com/content/dam/docs/cybs/en-us/apifields/reference/all/rest/api-fields.pdf)<br>- `001`: Apple Pay.<br>- `004`: Cybersource In-App Solution.<br>- `005`: Masterpass. This value is required for Masterpass transactions on OmniPay Direct.<br>- `006`: Android Pay.<br>- `007`: Chase Pay.<br>- `008`: Samsung Pay.<br>- `012`: Google Pay.<br>- `013`: Cybersource P2PE Decryption<br>- `014`: Mastercard credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `015`: Visa credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `027`: Click to Pay.<br><br>**Constraints**: *Maximum Length*: `12` |
| `ReconciliationId` | `string` | Optional | Please check with Cybersource customer support to see if your merchant account is configured correctly so you<br>can include this field in your request.<br><br>* For Payouts: max length for FDCCompass is String (22).<br><br>**Constraints**: *Maximum Length*: `60` |
| `LinkId` | `string` | Optional | Value that links the current authorization request to the original authorization request or previous declined Merchant Initiated Debt Recovery Transactions . Set this value<br>to the ID that was returned in the reply message from the original authorization request or previous declined Merchant Initiated Debt Recovery Transactions.<br><br>This value is used for:<br><br>- Partial authorizations<br>- Split shipments<br>- Merchant Initiated Debt Recovery Transactions for Visa Platform Connect and China Union Pay merchants<br><br>**Constraints**: *Maximum Length*: `26` |
| `ReportGroup` | `string` | Optional | Attribute that lets you define custom grouping for your processor reports. This field is supported only for **Worldpay VAP**.<br><br>**Constraints**: *Maximum Length*: `25` |
| `VisaCheckoutId` | `string` | Optional | Identifier for the **Visa Checkout** order. Visa Checkout provides a unique order ID for every transaction in<br>the Visa Checkout **callID** field.<br><br>**Constraints**: *Maximum Length*: `48` |
| `PurchaseLevel` | `string` | Optional | Set this field to 3 to indicate that the request includes Level III data.<br><br>**Constraints**: *Maximum Length*: `1` |
| `IndustryDataType` | `string` | Optional | Indicates that the transaction includes industry-specific data.<br><br>Possible Values:<br><br>- `airline`<br>- `restaurant`<br>- `lodging`<br>- `auto_rental`<br>- `transit`<br>- `healthcare_medical`<br>- `healthcare_transit`<br>- `transit`<br><br>#### Card Present, Airlines and Auto Rental<br><br>You must set this field to `airline` in order for airline data to be sent to the processor. For example, if this<br>field is not set to `airline` or is not included in the request, no airline data is sent to the processor.<br><br>You must set this field to `restaurant` in order for restaurant data to be sent to the processor. When this field<br>is not set to `restaurant` or is not included in the request, no restaurant data is sent to the processor.<br><br>You must set this field to `auto_rental` in order for auto rental data to be sent to the processor. For example, if this<br>field is not set to `auto_rental` or is not included in the request, no auto rental data is sent to the processor.<br><br>Restaurant data is supported only on CyberSource through VisaNet.<br><br>**Constraints**: *Maximum Length*: `20` |
| `DigitalServiceIndicator` | `string` | Optional | Mastercard Digital Enablement Service (MDES) digital service indicators for force capture scenarios.<br><br>This field is used when the client is doing authorization with a different gateway and capture with CyberSource.<br><br>This field is in ANS, EBCDIC format and flows in Field 34, DSID 04 Tag DF1F, mapped to Mastercard Data Element DE119, Sub-element 004.<br><br>#### Used by<br><br>**Capture Request**<br>Request field for force capture support when auth is done with a different gateway.<br><br>**Constraints**: *Maximum Length*: `104` |
| `Issuer` | [`Issuer`](../../doc/models/issuer.md) | Optional | - |
| `AuthorizationOptions` | [`AuthorizationOptions3`](../../doc/models/authorization-options-3.md) | Optional | - |
| `CaptureOptions` | [`CaptureOptions2`](../../doc/models/capture-options-2.md) | Optional | - |
| `LoanOptions` | [`LoanOptions`](../../doc/models/loan-options.md) | Optional | - |
| `PayByPointsIndicator` | `bool?` | Optional | Flag that indicates if the transaction is pay by points transaction<br>true: Transaction uses loyalty points<br>false: Transaction does not use loyalty points<br>Default: false |
| `ActionList` | `List<string>` | Optional | Array of actions (one or more) to be included in the capture to invoke bundled services along with capture.<br><br>Possible values :<br><br>- `AP_CAPTURE`: Use this when Alternative Payment Capture service is requested. |
| `JapanPaymentOptions` | [`JapanPaymentOptions1`](../../doc/models/japan-payment-options-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation5 processingInformation5 = new ProcessingInformation5
{
    PaymentSolution = "paymentSolution2",
    ReconciliationId = "reconciliationId2",
    LinkId = "linkId2",
    ReportGroup = "reportGroup0",
    VisaCheckoutId = "visaCheckoutId0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

