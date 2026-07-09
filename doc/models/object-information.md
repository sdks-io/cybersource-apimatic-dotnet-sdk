
# Object Information

*This model accepts additional fields of type object.*

## Structure

`ObjectInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Title` | `string` | Optional | Name or title of the customer.<br><br>**Constraints**: *Maximum Length*: `60` |
| `Comment` | `string` | Optional | Comments that you can make about the customer.<br><br>**Constraints**: *Maximum Length*: `150` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ObjectInformation objectInformation = new ObjectInformation
{
    Title = "title0",
    Comment = "comment8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

