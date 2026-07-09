
# Decision Information

*This model accepts additional fields of type object.*

## Structure

`DecisionInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Decision` | `string` | Optional | Decision that will be applied to the given case. Possible values are:<br><br>- `ACCEPT`<br>- `REJECT` |
| `Comments` | `string` | Optional | Notes from the reviewer about the decision made to this case.<br><br>**Constraints**: *Maximum Length*: `4000` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DecisionInformation decisionInformation = new DecisionInformation
{
    Decision = "decision2",
    Comments = "comments8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

