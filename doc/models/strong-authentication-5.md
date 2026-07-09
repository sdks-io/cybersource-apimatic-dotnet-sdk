
# Strong Authentication 5

*This model accepts additional fields of type object.*

## Structure

`StrongAuthentication5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LowValueExemptionIndicator` | `string` | Optional | This field will contain the low value exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  ( low value exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be a low value payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `RiskAnalysisExemptionIndicator` | `string` | Optional | This field will contain the transaction risk analysis exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (TRA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be low risk in accordance with the criteria defined by PSD2/RTS)<br><br>**Constraints**: *Maximum Length*: `1` |
| `TrustedMerchantExemptionIndicator` | `string` | Optional | Possible values:<br><br>- `0`  (Trusted merchant exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as it originated at a merchant trusted by the cardholder)<br><br>**Constraints**: *Maximum Length*: `1` |
| `SecureCorporatePaymentIndicator` | `string` | Optional | This field will contain the secure corporate payment exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (SCA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it as a secure corporate payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `DelegatedAuthenticationExemptionIndicator` | `string` | Optional | This field will contain the delegated authentication exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (delegated Authentication exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as authentication has been delegated to other provider (PSP,Acquirer))<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

StrongAuthentication5 strongAuthentication5 = new StrongAuthentication5
{
    LowValueExemptionIndicator = "lowValueExemptionIndicator2",
    RiskAnalysisExemptionIndicator = "riskAnalysisExemptionIndicator2",
    TrustedMerchantExemptionIndicator = "trustedMerchantExemptionIndicator2",
    SecureCorporatePaymentIndicator = "secureCorporatePaymentIndicator8",
    DelegatedAuthenticationExemptionIndicator = "delegatedAuthenticationExemptionIndicator8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

