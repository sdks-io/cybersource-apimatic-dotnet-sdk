
# Agreement Information 1

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AgreementId` | `string` | Optional | Value of the returned in the billing agreement service response.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation1 agreementInformation1 = new AgreementInformation1
{
    AgreementId = "agreementId2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

