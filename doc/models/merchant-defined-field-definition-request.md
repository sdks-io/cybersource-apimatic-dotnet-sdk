
# Merchant Defined Field Definition Request

*This model accepts additional fields of type object.*

## Structure

`MerchantDefinedFieldDefinitionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FieldType` | [`FieldType`](../../doc/models/field-type.md) | Required | - |
| `Label` | `string` | Required | **Constraints**: *Maximum Length*: `100` |
| `CustomerVisible` | `bool?` | Optional | **Default**: `false` |
| `TextMinLength` | `int?` | Optional | Should be used only if fieldType = "text"<br><br>**Default**: `0` |
| `TextMaxLength` | `int?` | Optional | Should be used only if fieldType = "text"<br><br>**Default**: `100` |
| `TextDefaultValue` | `string` | Optional | Should be used only if fieldType = "text"<br><br>**Constraints**: *Maximum Length*: `100` |
| `PossibleValues` | `string` | Optional | Should be mandatory and used only if fieldType = "select"<br><br>**Constraints**: *Maximum Length*: `600` |
| `ReadOnly` | `bool?` | Optional | **Default**: `false` |
| `MerchantDefinedDataIndex` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDefinedFieldDefinitionRequest merchantDefinedFieldDefinitionRequest = new MerchantDefinedFieldDefinitionRequest
{
    FieldType = FieldType.Text,
    Label = "label0",
    MerchantDefinedDataIndex = 234,
    CustomerVisible = false,
    TextMinLength = 0,
    TextMaxLength = 100,
    TextDefaultValue = "textDefaultValue0",
    PossibleValues = "possibleValues6",
    ReadOnly = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

