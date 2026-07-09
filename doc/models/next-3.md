
# Next 3

*This model accepts additional fields of type object.*

## Structure

`Next3`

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

Next3 next3 = new Next3
{
    Href = "href6",
    Title = "title0",
    Method = "method8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

