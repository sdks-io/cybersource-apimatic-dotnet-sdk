
# Plan Information 5

*This model accepts additional fields of type object.*

## Structure

`PlanInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Plan code<br><br>**Constraints**: *Maximum Length*: `10` |
| `Status` | `string` | Optional | Plan Status:<br><br>- `DRAFT`<br>- `ACTIVE`<br>- `INACTIVE` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation5 planInformation5 = new PlanInformation5
{
    Code = "code8",
    Status = "status2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

