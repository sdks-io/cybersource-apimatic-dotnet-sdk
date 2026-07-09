
# Amount Details 34

*This model accepts additional fields of type object.*

## Structure

`AmountDetails34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TotalAmount` | `string` | Optional | Total amount for the order |
| `Currency` | `string` | Optional | Currency used for the order. Use an ISO 4217 numeric format currency code. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AmountDetails34 amountDetails34 = new AmountDetails34
{
    TotalAmount = "102.21",
    Currency = "978",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

