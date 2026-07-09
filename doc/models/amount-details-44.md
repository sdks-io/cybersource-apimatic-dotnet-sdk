
# Amount Details 44

*This model accepts additional fields of type object.*

## Structure

`AmountDetails44`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Amount you requested for the payment.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Currency` | `string` | Optional | Currency used for the order. Use the three-character ISO Standard Currency Codes<br><br>**Constraints**: *Pattern*: `^(\s{0,3}\|.{3})$` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails44 amountDetails44 = new AmountDetails44
{
    TotalAmount = "totalAmount8",
    Currency = "currency4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

