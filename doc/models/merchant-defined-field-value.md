
# Merchant Defined Field Value

*This model accepts additional fields of type object.*

## Structure

`MerchantDefinedFieldValue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DefinitionId` | `long?` | Optional | - |
| `MValue` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDefinedFieldValue merchantDefinedFieldValue = new MerchantDefinedFieldValue
{
    DefinitionId = 44L,
    MValue = "value0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

