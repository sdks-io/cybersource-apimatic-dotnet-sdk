
# Merchant Defined Field Values with Definition

*This model accepts additional fields of type object.*

## Structure

`MerchantDefinedFieldValuesWithDefinition`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReferenceType` | `string` | Optional | - |
| `Label` | `string` | Optional | - |
| `FieldType` | `string` | Optional | - |
| `CustomerVisible` | `bool?` | Optional | - |
| `ReadOnly` | `bool?` | Optional | - |
| `TextMinLength` | `int?` | Optional | - |
| `TextMaxLength` | `int?` | Optional | - |
| `TextDefaultValue` | `string` | Optional | - |
| `PossibleValues` | `string` | Optional | - |
| `MValue` | `string` | Optional | - |
| `Position` | `int?` | Optional | - |
| `DefinitionId` | `int?` | Optional | - |
| `MerchantDefinedDataIndex` | `int?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantDefinedFieldValuesWithDefinition merchantDefinedFieldValuesWithDefinition = new MerchantDefinedFieldValuesWithDefinition
{
    ReferenceType = "referenceType8",
    Label = "Cup",
    FieldType = "Text",
    CustomerVisible = true,
    ReadOnly = false,
    TextMinLength = 1,
    TextMaxLength = 100,
    TextDefaultValue = "default text",
    MerchantDefinedDataIndex = 15,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

