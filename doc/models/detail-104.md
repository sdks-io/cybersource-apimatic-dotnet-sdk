
# Detail 104

*This model accepts additional fields of type object.*

## Structure

`Detail104`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Field` | `string` | Optional | This is the flattened JSON object field name/path that is either missing or invalid. |
| `Reason` | `string` | Optional | Possible reasons for the error.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA<br><br>**Constraints**: *Maximum Length*: `13` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail104 detail104 = new Detail104
{
    Field = "field4",
    Reason = "reason2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

