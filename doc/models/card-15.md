
# Card 15

*This model accepts additional fields of type object.*

## Structure

`Card15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | The latest customer’s payment card number associated to the network token.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` |
| `ExpirationMonth` | `string` | Optional | Two-digit month in which the payment card expires.<br><br>Format: `MM`.<br><br>Possible Values: `01` through `12`.<br><br>**Constraints**: *Maximum Length*: `2` |
| `ExpirationYear` | `string` | Optional | Four-digit year in which the credit card expires.<br><br>Format: `YYYY`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `Type` | `string` | Optional | The type of card (Card Network).<br>Possible Values:<br><br>- 001: visa<br>- 002: mastercard<br>- 003: american express<br>- 007: jcb |
| `Suffix` | `string` | Optional, Read-only | The customer’s latest payment card number suffix. |
| `IssueDate` | `DateTime?` | Optional, Read-only | Card issuance date. XML date format: YYYY-MM-DD. |
| `ActivationDate` | `DateTime?` | Optional, Read-only | Card activation date. XML date format: YYYY-MM-DD |
| `ExpirationPrinted` | `bool?` | Optional, Read-only | Indicates if the expiration date is printed on the card. |
| `SecurityCodePrinted` | `bool?` | Optional, Read-only | Indicates if the Card Verification Number is printed on the card. |
| `TermsAndConditions` | [`TermsAndConditions`](../../doc/models/terms-and-conditions.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card15 card15 = new Card15
{
    Number = "number2",
    ExpirationMonth = "expirationMonth0",
    ExpirationYear = "expirationYear4",
    Type = "type0",
    Suffix = "suffix0",
    IssueDate = DateTime.Parse("2030-12-15"),
    ActivationDate = DateTime.Parse("2030-12-20"),
    ExpirationPrinted = true,
    SecurityCodePrinted = true,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

