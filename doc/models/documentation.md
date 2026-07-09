
# Documentation

*This model accepts additional fields of type object.*

## Structure

`Documentation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional | URI of the linked resource. |
| `Title` | `string` | Optional | Label of the linked resource. |
| `Method` | `string` | Optional | HTTP method of the linked resource. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Documentation documentation = new Documentation
{
    Href = "href4",
    Title = "title8",
    Method = "method6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

