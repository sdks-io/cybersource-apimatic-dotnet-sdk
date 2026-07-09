
# Strong Authentication 1

*This model accepts additional fields of type object.*

## Structure

`StrongAuthentication1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IssuerInformation` | [`PaymentsStrongAuthIssuerInformation`](../../doc/models/payments-strong-auth-issuer-information.md) | Optional | - |
| `OutageExemptionIndicator` | `string` | Optional | This field will contain the outage exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (Outage Authentication exemption does not apply to the transaction)<br>- `1` (Outage exempt from SCA as authentication could not be done due to outage)<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

StrongAuthentication1 strongAuthentication1 = new StrongAuthentication1
{
    IssuerInformation = new PaymentsStrongAuthIssuerInformation
    {
        RiskAnalysisExemptionResult = "riskAnalysisExemptionResult6",
        TrustedMerchantExemptionResult = "trustedMerchantExemptionResult0",
        LowValueExemptionResult = "lowValueExemptionResult8",
        SecureCorporatePaymentResult = "secureCorporatePaymentResult2",
        TransactionRiskAnalysisExemptionResult = "transactionRiskAnalysisExemptionResult2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OutageExemptionIndicator = "outageExemptionIndicator2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

