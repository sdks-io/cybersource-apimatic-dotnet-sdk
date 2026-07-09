
# Get Merchant Defined Fields Definitions Response

*This model accepts additional fields of type object.*

## Structure

`GetMerchantDefinedFieldsDefinitionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `long?` | Optional | - |
| `FieldType` | `string` | Optional | - |
| `Label` | `string` | Optional | - |
| `CustomerVisible` | `bool?` | Optional | - |
| `TextMinLength` | `int?` | Optional | - |
| `TextMaxLength` | `int?` | Optional | - |
| `PossibleValues` | `string` | Optional | - |
| `TextDefaultValue` | `string` | Optional | - |
| `MerchantId` | `string` | Optional | - |
| `ReferenceType` | `string` | Optional | - |
| `ReadOnly` | `bool?` | Optional | - |
| `MerchantDefinedDataIndex` | `int?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

GetMerchantDefinedFieldsDefinitionsResponse getMerchantDefinedFieldsDefinitionsResponse = new GetMerchantDefinedFieldsDefinitionsResponse
{
    Id = 146L,
    FieldType = "Text",
    Label = "Cup",
    CustomerVisible = true,
    TextMinLength = 1,
    TextMaxLength = 100,
    TextDefaultValue = "default text",
    ReadOnly = false,
    MerchantDefinedDataIndex = 15,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

