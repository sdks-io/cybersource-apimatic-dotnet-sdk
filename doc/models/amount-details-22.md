
# Amount Details 22

*This model accepts additional fields of type object.*

## Structure

`AmountDetails22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RefundBalance` | `string` | Optional | The remaining amount which can be refunded.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails22 amountDetails22 = new AmountDetails22
{
    RefundBalance = "refundBalance6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

