
# Metadata 4

*This model accepts additional fields of type object.*

## Structure

`Metadata4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Creator` | `string` | Optional, Read-only | The creator of the Shipping Address. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Metadata4 metadata4 = new Metadata4
{
    Creator = "creator4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

