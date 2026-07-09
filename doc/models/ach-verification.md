
# Ach Verification

*This model accepts additional fields of type object.*

## Structure

`AchVerification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResultCode` | `string` | Optional | Results from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `2` |
| `ResultCodeRaw` | `string` | Optional | Raw results from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AchVerification achVerification = new AchVerification
{
    ResultCode = "resultCode0",
    ResultCodeRaw = "resultCodeRaw8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

