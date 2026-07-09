
# Account Features 2

*This model accepts additional fields of type object.*

## Structure

`AccountFeatures2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Category` | `string` | Optional | Card type category.<br>Type of card used in the transaction. Possible values:<br><br>- `B`: Business card.<br>- `O`: Noncommercial card.<br>- `R`: Corporate card.<br>- `S`: Purchase card.<br>- `X`: Visa B2B Virtual Payments<br>- `X1`: Flexible Rate B2B Virtual Program<br>- `Blank`: Purchase card not supported.<br><br>**Constraints**: *Maximum Length*: `7` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AccountFeatures2 accountFeatures2 = new AccountFeatures2
{
    Category = "category6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

