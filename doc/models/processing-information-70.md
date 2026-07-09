
# Processing Information 70

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation70`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentSolution` | `string` | Optional | Type of digital payment solution for the transaction. Possible Values:<br><br>- `visacheckout`: Visa Checkout. This value is required for Visa Checkout transactions. For details, see `payment_solution` field description in [Visa Checkout Using the REST API.](https://developer.cybersource.com/content/dam/docs/cybs/en-us/apifields/reference/all/rest/api-fields.pdf)<br>- `001`: Apple Pay.<br>- `004`: Cybersource In-App Solution.<br>- `005`: Masterpass. This value is required for Masterpass transactions on OmniPay Direct.<br>- `006`: Android Pay.<br>- `007`: Chase Pay.<br>- `008`: Samsung Pay.<br>- `012`: Google Pay.<br>- `013`: Cybersource P2PE Decryption<br>- `014`: Mastercard credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `015`: Visa credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `027`: Click to Pay.<br><br>**Constraints**: *Maximum Length*: `12` |
| `BusinessApplicationId` | `string` | Optional | Required for AFT and OCT transactions.<br><br>Given below is a list of all the BAI values available. However, the processors may support only few specific BAI values.<br><br>- AA : Account-to-account<br>- BB : Supplier Payments<br>- BI : Bank-Initiated P2P Money Transfer<br>- BP : Non-Card Bill Pay/Bill Pay<br>- CD : Cash Deposit<br>- CP : Credit card Bill Payment<br>- FD : Funds disbursement<br>- FT : Funds transfer<br>- GD : Government Disbursement<br>- GP : Gambling payout (non-online gambling)<br>- LO : Loyalty credits and rebates<br>- MD : Merchant Settlement<br>- OG : Online Gambling Payout<br>- PD : Payroll and pension disbursement<br>- PP : Person-to-Person or Peer-to-Peer<br>- TU : Top up, prepaid load<br>- WT : Digital wallet |
| `CommerceIndicator` | `string` | Optional | Type of transaction. Some payment card companies use this information when determining discount rates.<br><br>#### Used by<br><br>**Authorization**<br>Required payer authentication transactions; otherwise, optional.<br>**Credit**<br>Required for standalone credits on Chase Paymentech solutions; otherwise, optional.<br><br>The list of valid values in this field depends on your processor.<br><br>#### Ingenico ePayments<br><br>When you omit this field for Ingenico ePayments, the processor uses the default transaction type they have on file for you instead of the default value<br><br>#### Card Present<br><br>You must set this field to `retail`. This field is required for a card-present transaction. Note that this should ONLY be<br>used when the cardholder and card are present at the time of the transaction.<br>For all keyed transactions originated from a POS terminal where the cardholder and card are not present, commerceIndicator<br>should be submitted as “moto"<br><br>**Constraints**: *Maximum Length*: `20` |
| `CommerceIndicatorLabel` | `string` | Optional | Type of transaction. Some payment card companies use this information when determining discount rates.<br><br>#### Used by<br><br>**Authorization**<br>Required payer authentication transactions; otherwise, optional.<br>**Credit**<br>Required for standalone credits on Chase Paymentech solutions; otherwise, optional.<br><br>The list of valid values in this field depends on your processor.<br><br>#### Ingenico ePayments<br><br>When you omit this field for Ingenico ePayments, the processor uses the default transaction type they have on file for you<br>instead of the default value<br><br>#### Card Present<br><br>You must set this field to `retail`. This field is required for a card-present transaction. Note that this should ONLY be<br>used when the cardholder and card are present at the time of the transaction.<br>For all keyed transactions originated from a POS terminal where the cardholder and card are not present, commerceIndicator<br>should be submitted as `moto`<br><br>**Constraints**: *Maximum Length*: `20` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation70 processingInformation70 = new ProcessingInformation70
{
    PaymentSolution = "paymentSolution0",
    BusinessApplicationId = "businessApplicationId4",
    CommerceIndicator = "commerceIndicator0",
    CommerceIndicatorLabel = "commerceIndicatorLabel8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

