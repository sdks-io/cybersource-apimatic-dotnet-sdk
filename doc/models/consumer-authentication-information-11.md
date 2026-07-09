
# Consumer Authentication Information 11

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthenticationInformation11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `EciRaw` | `string` | Optional | Raw electronic commerce indicator (ECI).<br><br>**Constraints**: *Maximum Length*: `2` |
| `Cavv` | `string` | Optional | Cardholder authentication verification value (CAVV).<br><br>**Constraints**: *Maximum Length*: `40` |
| `Xid` | `string` | Optional | Transaction identifier.<br><br>**Constraints**: *Maximum Length*: `40` |
| `TransactionId` | `string` | Optional | Payer auth Transaction identifier. |
| `StrongAuthentication` | [`StrongAuthentication5`](../../doc/models/strong-authentication-5.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthenticationInformation11 consumerAuthenticationInformation11 = new ConsumerAuthenticationInformation11
{
    EciRaw = "eciRaw4",
    Cavv = "cavv0",
    Xid = "xid2",
    TransactionId = "transactionId4",
    StrongAuthentication = new StrongAuthentication5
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

