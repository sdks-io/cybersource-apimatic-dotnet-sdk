
# Rule

*This model accepts additional fields of type object.*

## Structure

`Rule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Description of the rule as it appears in the Profile Editor.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Decision` | `string` | Optional | Summarizes the result for the rule according to the setting that you chose in the Profile Editor.<br>This field can contain one of the following values:<br><br>- `IGNORE`<br>- `REVIEW`<br>- `REJECT`<br>- `ACCEPT`<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Rule rule = new Rule
{
    Name = "name0",
    Decision = "decision2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

