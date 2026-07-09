
# Detail 43

*This model accepts additional fields of type object.*

## Structure

`Detail43`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional, Read-only | The name of the field that caused the error. |
| `Location` | `string` | Optional, Read-only | The location of the field that caused the error. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Detail43 detail43 = new Detail43
{
    Name = "address1",
    Location = "billTo",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

