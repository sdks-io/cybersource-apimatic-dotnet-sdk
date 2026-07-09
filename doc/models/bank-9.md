
# Bank 9

*This model accepts additional fields of type object.*

## Structure

`Bank9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Iban` | `string` | Optional | International Bank Account Number (IBAN).<br><br>**Constraints**: *Maximum Length*: `34` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Bank9 bank9 = new Bank9
{
    Iban = "iban6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

