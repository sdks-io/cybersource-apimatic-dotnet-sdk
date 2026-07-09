
# Field

Provide validation failed input field details

*This model accepts additional fields of type object.*

## Structure

`Field`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Path` | `string` | Optional | Path of the failed property |
| `Message` | `string` | Optional | Error description about validation failed field |
| `LocalizationKey` | `string` | Optional | Localized Key Name |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Field field = new Field
{
    Path = "path0",
    Message = "message6",
    LocalizationKey = "localizationKey6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

