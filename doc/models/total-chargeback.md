
# Total Chargeback

*This model accepts additional fields of type object.*

## Structure

`TotalChargeback`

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

TotalChargeback totalChargeback = new TotalChargeback
{
    Currency = "currency8",
    MValue = "value0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

