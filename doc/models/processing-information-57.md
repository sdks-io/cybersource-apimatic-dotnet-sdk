
# Processing Information 57

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation57`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentSolution` | `string` | Optional | Type of digital payment solution for the transaction. Possible Values:<br><br>- `visacheckout`: Visa Checkout. This value is required for Visa Checkout transactions. For details, see `payment_solution` field description in [Visa Checkout Using the REST API.](https://developer.cybersource.com/content/dam/docs/cybs/en-us/apifields/reference/all/rest/api-fields.pdf)<br>- `001`: Apple Pay.<br>- `004`: Cybersource In-App Solution.<br>- `005`: Masterpass. This value is required for Masterpass transactions on OmniPay Direct.<br>- `006`: Android Pay.<br>- `007`: Chase Pay.<br>- `008`: Samsung Pay.<br>- `012`: Google Pay.<br>- `013`: Cybersource P2PE Decryption<br>- `014`: Mastercard credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `015`: Visa credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `027`: Click to Pay.<br><br>**Constraints**: *Maximum Length*: `12` |
| `VisaCheckoutId` | `string` | Optional | Identifier for the **Visa Checkout** order. Visa Checkout provides a unique order ID for every transaction in<br>the Visa Checkout **callID** field.<br><br>**Constraints**: *Maximum Length*: `48` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation57 processingInformation57 = new ProcessingInformation57
{
    PaymentSolution = "paymentSolution2",
    VisaCheckoutId = "visaCheckoutId0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

