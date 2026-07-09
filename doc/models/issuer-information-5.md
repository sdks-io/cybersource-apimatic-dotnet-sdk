
# Issuer Information 5

*This model accepts additional fields of type object.*

## Structure

`IssuerInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | Name of the card issuer provided by the processor.<br><br>**Constraints**: *Maximum Length*: `20` |
| `Code` | `string` | Optional | Unique code for card issuer provided by the processor.<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

IssuerInformation5 issuerInformation5 = new IssuerInformation5
{
    Name = "name4",
    Code = "code2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

