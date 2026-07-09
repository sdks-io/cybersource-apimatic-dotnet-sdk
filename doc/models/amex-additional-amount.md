
# Amex Additional Amount

*This model accepts additional fields of type object.*

## Structure

`AmexAdditionalAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Additional amount type. This field is supported only for **American Express Direct**.<br><br>**Constraints**: *Maximum Length*: `3` |
| `Amount` | `string` | Optional | Additional amount. This field is supported only for **American Express Direct**.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmexAdditionalAmount amexAdditionalAmount = new AmexAdditionalAmount
{
    Code = "code6",
    Amount = "amount0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

