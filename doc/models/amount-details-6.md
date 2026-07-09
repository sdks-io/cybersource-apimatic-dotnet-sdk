
# Amount Details 6

*This model accepts additional fields of type object.*

## Structure

`AmountDetails6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ServiceFeeAmount` | `string` | Optional | Service fee. Required for service fee transactions.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails6 amountDetails6 = new AmountDetails6
{
    ServiceFeeAmount = "serviceFeeAmount0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

