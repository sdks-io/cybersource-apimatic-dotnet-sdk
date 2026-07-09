
# Personal Identification 9

*This model accepts additional fields of type object.*

## Structure

`PersonalIdentification9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The value of the identification type.<br><br>**Constraints**: *Maximum Length*: `26` |
| `Type` | `string` | Optional | The type of the identification.<br><br>Possible Values:<br><br>- driver license |
| `IssuedBy` | [`IssuedBy`](../../doc/models/issued-by.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PersonalIdentification9 personalIdentification9 = new PersonalIdentification9
{
    Id = "id4",
    Type = "type6",
    IssuedBy = new IssuedBy
    {
        AdministrativeArea = "administrativeArea4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

