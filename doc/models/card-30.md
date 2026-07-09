
# Card 30

*This model accepts additional fields of type object.*

## Structure

`Card30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Last4` | `string` | Optional | The new last 4 digits of the card number associated to the Tokenized Card.<br><br>**Constraints**: *Maximum Length*: `4` |
| `ExpirationMonth` | `string` | Optional | The new two-digit month of the card associated to the Tokenized Card.<br>Format: `MM`.<br>Possible Values: `01` through `12`.<br><br>**Constraints**: *Maximum Length*: `2` |
| `ExpirationYear` | `string` | Optional | The new four-digit year of the card associated to the Tokenized Card.<br>Format: `YYYY`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card30 card30 = new Card30
{
    Last4 = "last48",
    ExpirationMonth = "expirationMonth4",
    ExpirationYear = "expirationYear0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

