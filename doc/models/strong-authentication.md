
# Strong Authentication

*This model accepts additional fields of type object.*

## Structure

`StrongAuthentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IssuerInformation` | [`IssuerInformation1`](../../doc/models/issuer-information-1.md) | Optional | - |
| `LowValueExemptionIndicator` | `string` | Optional | This field will contain the low value exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  ( low value exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be a low value payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `RiskAnalysisExemptionIndicator` | `string` | Optional | This field will contain the transaction risk analysis exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (TRA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be low risk in accordance with the criteria defined by PSD2/RTS)<br><br>**Constraints**: *Maximum Length*: `1` |
| `TrustedMerchantExemptionIndicator` | `string` | Optional | Possible values:<br><br>- `0`  (Trusted merchant exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as it originated at a merchant trusted by the cardholder)<br><br>**Constraints**: *Maximum Length*: `1` |
| `SecureCorporatePaymentIndicator` | `string` | Optional | This field will contain the secure corporate payment exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (SCA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it as a secure corporate payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `DelegatedAuthenticationExemptionIndicator` | `string` | Optional | This field will contain the delegated authentication exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (delegated Authentication exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as authentication has been delegated to other provider (PSP,Acquirer))<br><br>**Constraints**: *Maximum Length*: `1` |
| `OutageExemptionIndicator` | `string` | Optional | This field will contain the outage exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (Outage Authentication exemption does not apply to the transaction)<br>- `1` (Outage exempt from SCA as authentication could not be done due to outage)<br><br>**Constraints**: *Maximum Length*: `1` |
| `AuthenticationIndicator` | `string` | Optional | Indicates the type of Authentication request<br><br>01 - Payment transaction<br><br>02 - Recurring transaction<br><br>03 - Installment transaction<br><br>04 - Add card<br><br>05 - Maintain card<br><br>06 - Cardholder verification as part of EMV token ID and V<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

StrongAuthentication strongAuthentication = new StrongAuthentication
{
    IssuerInformation = new IssuerInformation1
    {
        ExemptionDataRaw = "exemptionDataRaw0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    LowValueExemptionIndicator = "lowValueExemptionIndicator0",
    RiskAnalysisExemptionIndicator = "riskAnalysisExemptionIndicator0",
    TrustedMerchantExemptionIndicator = "trustedMerchantExemptionIndicator0",
    SecureCorporatePaymentIndicator = "secureCorporatePaymentIndicator6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

