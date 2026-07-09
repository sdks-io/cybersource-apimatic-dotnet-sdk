
# Bill to 70

*This model accepts additional fields of type object.*

## Structure

`BillTo70`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FirstName` | `string` | Optional | Customer’s first name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `LastName` | `string` | Optional | Customer’s last name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillTo70 billTo70 = new BillTo70
{
    FirstName = "firstName0",
    LastName = "lastName8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

