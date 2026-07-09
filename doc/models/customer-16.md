
# Customer 16

*This model accepts additional fields of type object.*

## Structure

`Customer16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional, Read-only | Link to the Customer |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer16 customer16 = new Customer16
{
    Href = "/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

