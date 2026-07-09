
# Card 14

The expirationMonth, expirationYear and securityCode is sent to the issuer as part of network token enrollment and is not stored under the Instrument Identifier.

*This model accepts additional fields of type object.*

## Structure

`Card14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Number` | `string` | Optional | The customer’s payment card number, also known as the Primary Account Number (PAN). You can also use this field<br>for encoded account numbers.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` |
| `ExpirationMonth` | `string` | Optional | Two-digit month in which the payment card expires.<br><br>Format: `MM`.<br><br>Possible Values: `01` through `12`.<br><br>**Constraints**: *Maximum Length*: `2` |
| `ExpirationYear` | `string` | Optional | Four-digit year in which the credit card expires.<br><br>Format: `YYYY`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `SecurityCode` | `string` | Optional | Card Verification Code.<br>This value is sent to the issuer to support the approval of a network token provision.<br>It is not persisted against the Instrument Identifier.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card14 card14 = new Card14
{
    Number = "number0",
    ExpirationMonth = "expirationMonth8",
    ExpirationYear = "expirationYear6",
    SecurityCode = "securityCode8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

