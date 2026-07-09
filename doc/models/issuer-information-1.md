
# Issuer Information 1

*This model accepts additional fields of type object.*

## Structure

`IssuerInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ExemptionDataRaw` | `string` | Optional | Payer authentication exemption indicator for Carte Bancaire exemptions.<br>This is used with unbundled authentication and authorizations calls, for example: "low fraud merchant program".<br>The value for this field maps to the value returned in the payer authentication API response field -<br>`consumerAuthenticationInformation.exemptionDataRaw`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IssuerInformation1 issuerInformation1 = new IssuerInformation1
{
    ExemptionDataRaw = "exemptionDataRaw0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

