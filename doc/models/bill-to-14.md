
# Bill to 14

*This model accepts additional fields of type object.*

## Structure

`BillTo14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Optional | Email address of the PayPal account holder.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `254` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillTo14 billTo14 = new BillTo14
{
    Email = "email8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

