
# Plan Information 1

*This model accepts additional fields of type object.*

## Structure

`PlanInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Plan code<br><br>**Constraints**: *Maximum Length*: `10` |
| `Status` | `string` | Optional | Plan Status:<br><br>- `DRAFT`<br>- `ACTIVE` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PlanInformation1 planInformation1 = new PlanInformation1
{
    Code = "code6",
    Status = "status0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

