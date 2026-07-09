
# Processing Information 1

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BankTransferOptions` | [`BankTransferOptions1`](../../doc/models/bank-transfer-options-1.md) | Optional | - |
| `PaymentSolution` | `string` | Optional | Type of digital payment solution for the transaction. Possible Values:<br><br>- `visacheckout`: Visa Checkout. This value is required for Visa Checkout transactions. For details, see `payment_solution` field description in [Visa Checkout Using the REST API.](https://developer.cybersource.com/content/dam/docs/cybs/en-us/apifields/reference/all/rest/api-fields.pdf)<br>- `001`: Apple Pay.<br>- `004`: Cybersource In-App Solution.<br>- `005`: Masterpass. This value is required for Masterpass transactions on OmniPay Direct.<br>- `006`: Android Pay.<br>- `007`: Chase Pay.<br>- `008`: Samsung Pay.<br>- `012`: Google Pay.<br>- `013`: Cybersource P2PE Decryption<br>- `014`: Mastercard credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `015`: Visa credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `027`: Click to Pay.<br><br>**Constraints**: *Maximum Length*: `12` |
| `EnhancedDataEnabled` | `bool?` | Optional | The possible values for the reply field are:<br><br>- `true` : the airline data was included in the request to the processor.<br>- `false` : the airline data was not included in the request to the processor.<br><br>Returned by authorization, capture, or credit services. |
| `DigitalServiceIndicator` | `string` | Optional | Mastercard Digital Enablement Service (MDES) digital service indicators received in the authorization response message for MDES transactions.<br><br>This data is provided in the 0110 response in the Field 34—Acceptance Environment Data (TLV Format), Dataset ID 04—Additional Service Result Data, Tag DF1F—Mastercard Digital Enablement Service Indicator for Acquirer to acquirers.<br><br>This field is in ANS, EBCDIC format and flows in Field 34, DSID 04 Tag DF1F, mapped to Mastercard Data Element DE119, Sub-element 004.<br><br>This field is supported for all flavors of Authorization response only.<br><br>#### Used by<br><br>**Authorization Response**<br>Response field only.<br><br>**Constraints**: *Maximum Length*: `104` |
| `CaptureOptions` | [`CaptureOptions1`](../../doc/models/capture-options-1.md) | Optional | - |
| `AuthorizationOptions` | [`AuthorizationOptions1`](../../doc/models/authorization-options-1.md) | Optional | - |
| `PurchaseOptions` | [`PurchaseOptions1`](../../doc/models/purchase-options-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation1 processingInformation1 = new ProcessingInformation1
{
    BankTransferOptions = new BankTransferOptions1
    {
        SettlementMethod = "settlementMethod4",
        FraudScreeningLevel = "fraudScreeningLevel0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentSolution = "paymentSolution2",
    EnhancedDataEnabled = false,
    DigitalServiceIndicator = "digitalServiceIndicator2",
    CaptureOptions = new CaptureOptions1
    {
        FinalCapture = "finalCapture8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

