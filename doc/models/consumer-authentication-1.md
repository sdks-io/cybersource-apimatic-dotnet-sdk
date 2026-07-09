
# Consumer Authentication 1

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthentication1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Cavv` | `string` | Optional | Cardholder authentication verification value (CAVV).<br><br>Conditional: this field is mandatory if the transaction is using either a Visa or Visa Electron card, and if the commerce indicator is = `VBV`.<br><br>If in hexabinary format, length of field value must be =40.  <br>If in base64 format, length of field must be =28.<br><br>**Constraints**: *Maximum Length*: `40` |
| `StrongAuthentication` | [`StrongAuthentication4`](../../doc/models/strong-authentication-4.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthentication1 consumerAuthentication1 = new ConsumerAuthentication1
{
    Cavv = "cavv2",
    StrongAuthentication = new StrongAuthentication4
    {
        LowValueExemptionIndicator = "lowValueExemptionIndicator0",
        RiskAnalysisExemptionIndicator = "riskAnalysisExemptionIndicator0",
        TrustedMerchantExemptionIndicator = "trustedMerchantExemptionIndicator0",
        SecureCorporatePaymentIndicator = "secureCorporatePaymentIndicator6",
        DelegatedAuthenticationExemptionIndicator = "delegatedAuthenticationExemptionIndicator6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

