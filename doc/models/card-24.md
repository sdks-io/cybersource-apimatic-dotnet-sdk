
# Card 24

*This model accepts additional fields of type object.*

## Structure

`Card24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | The customer’s payment card number, also known as the Primary Account Number (PAN). You<br>can also use this field for encoded account numbers.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` |
| `ExpirationMonth` | `string` | Optional | Two-digit month in which the payment card expires.<br>Format: `MM`.<br>Possible Values: `01` through `12`.<br><br>**Constraints**: *Maximum Length*: `2` |
| `ExpirationYear` | `string` | Optional | Four-digit year in which the credit card expires.<br>Format: `YYYY`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `Type` | `string` | Optional | The type of card (Card Network).<br>Possible Values:<br><br>- 001: visa<br>  **Required when source is ISSUER.** |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card24 card24 = new Card24
{
    Number = "number2",
    ExpirationMonth = "expirationMonth0",
    ExpirationYear = "expirationYear4",
    Type = "type0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

