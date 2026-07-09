
# Bonuse

*This model accepts additional fields of type object.*

## Structure

`Bonuse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Month` | `string` | Optional | This value is a 2-digit code indicating the first bonus month. Valid value from 1 to 12.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Amount` | `string` | Optional | This value contains the bonus amount of the first month. Maximum value without decimal 99999999.<br><br>**Constraints**: *Maximum Length*: `8` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bonuse bonuse = new Bonuse
{
    Month = "month8",
    Amount = "amount0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

