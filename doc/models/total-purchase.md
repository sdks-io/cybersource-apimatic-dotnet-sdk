
# Total Purchase

*This model accepts additional fields of type object.*

## Structure

`TotalPurchase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Currency` | `string` | Required | Valid ISO 4217 ALPHA-3 currency code |
| `MValue` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TotalPurchase totalPurchase = new TotalPurchase
{
    Currency = "currency4",
    MValue = "value6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

