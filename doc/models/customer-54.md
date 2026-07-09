
# Customer 54

*This model accepts additional fields of type object.*

## Structure

`Customer54`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PersonalIdResult` | `string` | Optional | Personal identifier validation result.<br><br>Valid values:<br><br>- '1': Verified<br>- '2': Failed<br>- '3': Not performed<br>- '4': Issuer does not support id verification<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer54 customer54 = new Customer54
{
    PersonalIdResult = "personalIdResult8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

