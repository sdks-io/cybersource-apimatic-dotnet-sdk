
# Customer 15

*This model accepts additional fields of type object.*

## Structure

`Customer15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Customer. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer15 customer15 = new Customer15
{
    Href = "/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

