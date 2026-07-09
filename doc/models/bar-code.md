
# Bar Code

*This model accepts additional fields of type object.*

## Structure

`BarCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MValue` | `string` | Optional | Delivery point bar code determined from the input address.<br><br>**Constraints**: *Maximum Length*: `255` |
| `CheckDigit` | `double?` | Optional | Check digit for the 11-digit delivery point bar code. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BarCode barCode = new BarCode
{
    MValue = "value4",
    CheckDigit = 77.52,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

