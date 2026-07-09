
# Processor Information Seller Protection

*This model accepts additional fields of type object.*

## Structure

`ProcessorInformationSellerProtection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | The kind of seller protection in force for the transaction. This field is<br>returned only when the protection eligibility value is set to<br>ELIGIBLE or PARTIALLY_ELIGIBLE.<br>Possible values<br><br>- ITEM_NOT_RECEIVED_ELIGIBLE: Sellers are protected<br>  against claims for items not received.<br>- UNAUTHORIZED_PAYMENT_ELIGIBLE: Sellers are<br>  protected against claims for unauthorized payments.<br>  One or both values can be returned. |
| `Eligibility` | `string` | Optional | Indicates whether the transaction is eligible for seller protection. The values returned are described below.<br>Possible values:<br><br>- `ELIGIBLE`<br>- `PARTIALLY_ELIGIBLE`<br>- `INELIGIBLE`<br>- `NOT_ELIGIBLE`<br><br>**Constraints**: *Maximum Length*: `36` |
| `DisputeCategories` | `List<string>` | Optional | An array of conditions that are covered for the transaction. |
| `EligibilityType` | `string` | Optional | The kind of seller protection in force for the transaction. This field is returned only when the protection_eligibility property is set to ELIGIBLE or PARTIALLY_ELIGIBLE.<br>Possible values:<br><br>- `ITEM_NOT_RECEIVED_ELIGIBLE: Sellers are protected against claims for items not received.`<br>- `UNAUTHORIZED_PAYMENT_ELIGIBLE: Sellers are protected against claims for unauthorized payments.`<br>  One or both values can be returned.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ProcessorInformationSellerProtection processorInformationSellerProtection = new ProcessorInformationSellerProtection
{
    Type = "type4",
    Eligibility = "eligibility0",
    DisputeCategories = new List<string>
    {
        "disputeCategories9",
    },
    EligibilityType = "eligibilityType4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

