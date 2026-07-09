
# Strong Authentication 4

*This model accepts additional fields of type object.*

## Structure

`StrongAuthentication4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LowValueExemptionIndicator` | `string` | Optional | This field will contain the low value exemption indicator with one of the following values:<br><br>Possible values:<br><br>- `0` ( low value exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be a low value payment)<br><br>Only applicable for SCA participants. Only one of the SCA flags (`senderInformation.consumerAuthentication.strongAuthentication.*`) may be supplied at once.<br><br>**Constraints**: *Maximum Length*: `1` |
| `RiskAnalysisExemptionIndicator` | `string` | Optional | This field will contain the transaction risk analysis exemption indicator with one of the following values:<br><br>Possible values:<br><br>- `0` (TRA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be low risk in accordance with the criteria defined by PSD2/RTS)<br><br>Only applicable for SCA participants. Only one of the SCA flags (`senderInformation.consumerAuthentication.strongAuthentication.*`) may be supplied at once.<br><br>**Constraints**: *Maximum Length*: `1` |
| `TrustedMerchantExemptionIndicator` | `string` | Optional | Possible values:<br><br>- `0` (Trusted merchant exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as it originated at a merchant trusted by the cardholder)<br><br>Only applicable for SCA participants. Only one of the SCA flags (`senderInformation.consumerAuthentication.strongAuthentication.*`) may be supplied at once.<br><br>**Constraints**: *Maximum Length*: `1` |
| `SecureCorporatePaymentIndicator` | `string` | Optional | This field will contain the secure corporate payment exemption indicator with one of the following values:<br><br>Possible values:<br><br>- `0` (SCA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it as a secure corporate payment)<br><br>Only applicable for SCA participants. Only one of the SCA flags (`senderInformation.consumerAuthentication.strongAuthentication.*`) may be supplied at once.<br><br>**Constraints**: *Maximum Length*: `1` |
| `DelegatedAuthenticationExemptionIndicator` | `string` | Optional | This field will contain the delegated authentication exemption indicator with one of the following values:<br><br>Possible values:<br><br>- `0` (delegated Authentication exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as authentication has been delegated to other provider (PSP,Acquirer))<br><br>Only applicable for SCA participants. Only one of the SCA flags (`senderInformation.consumerAuthentication.strongAuthentication.*`) may be supplied at once.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

StrongAuthentication4 strongAuthentication4 = new StrongAuthentication4
{
    LowValueExemptionIndicator = "lowValueExemptionIndicator4",
    RiskAnalysisExemptionIndicator = "riskAnalysisExemptionIndicator6",
    TrustedMerchantExemptionIndicator = "trustedMerchantExemptionIndicator6",
    SecureCorporatePaymentIndicator = "secureCorporatePaymentIndicator2",
    DelegatedAuthenticationExemptionIndicator = "delegatedAuthenticationExemptionIndicator2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

