
# Card 127

*This model accepts additional fields of type object.*

## Structure

`Card127`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Three-digit value that indicates the card type. Mandatory if not present in a token.<br><br>Possible values:<br><br>- `001`: Visa<br>- `002`: Mastercard, Eurocard, which is a European regional brand of Mastercard.<br>- `033`: Visa Electron<br>- `024`: Maestro<br><br>**Constraints**: *Pattern*: `^(\s{0,3}\|.{3})$` |
| `SecurityCode` | `string` | Optional | 3-digit value that indicates the cardCvv2Value. Values can be 0-9.<br><br>**Constraints**: *Pattern*: `^(\s{0,3}\|.{3})$` |
| `Number` | `string` | Optional | The customer’s payment card number, also known as the Primary Account Number (PAN).<br><br>Conditional: this field is required if not using tokens.<br><br>**Constraints**: *Pattern*: `^(\s{0,19}\|.{13,19})$` |
| `ExpirationMonth` | `string` | Optional | Two-digit month in which the payment card expires.<br><br>Format: `MM`.<br><br>Valid values: `01` through `12`. Leading 0 is required.<br><br>Conditional: this field is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `2` |
| `ExpirationYear` | `string` | Optional | Four-digit year in which the payment card expires.<br><br>Format: `YYYY`.<br><br>Conditional: this field is required if using neither a Customer nor Payment Instrument token.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card127 card127 = new Card127
{
    Type = "type2",
    SecurityCode = "securityCode4",
    Number = "number4",
    ExpirationMonth = "expirationMonth2",
    ExpirationYear = "expirationYear2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

