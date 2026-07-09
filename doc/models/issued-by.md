
# Issued By

*This model accepts additional fields of type object.*

## Structure

`IssuedBy`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AdministrativeArea` | `string` | Optional | The State or province where the customer’s driver’s license was issued.<br><br>Use the two-character State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `20` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IssuedBy issuedBy = new IssuedBy
{
    AdministrativeArea = "administrativeArea4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

