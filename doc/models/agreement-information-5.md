
# Agreement Information 5

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AgreementId` | `string` | Optional | The identifier for the billing agreement. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation5 agreementInformation5 = new AgreementInformation5
{
    AgreementId = "agreementId6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

