
# Promotion Information

*This model accepts additional fields of type object.*

## Structure

`PromotionInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AdditionalCode` | `string` | Optional | Additional rental agency marketed coupons for consumers to discount the rate of the vehicle rental agreement.<br><br>**Constraints**: *Maximum Length*: `12` |
| `Code` | `string` | Optional | Code for a promotion or discount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PromotionInformation promotionInformation = new PromotionInformation
{
    AdditionalCode = "additionalCode4",
    Code = "code8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

