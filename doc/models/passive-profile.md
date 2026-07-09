
# Passive Profile

*This model accepts additional fields of type object.*

## Structure

`PassiveProfile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | The name of the profile. |
| `Decision` | `string` | Optional | Decision returned by the profile; this field contains one of these values:<br><br>- ACCEPT<br>- REJECT<br>- REVIEW |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PassiveProfile passiveProfile = new PassiveProfile
{
    Name = "name0",
    Decision = "decision8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

