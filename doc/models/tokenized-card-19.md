
# Tokenized Card 19

*This model accepts additional fields of type object.*

## Structure

`TokenizedCard19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Cryptogram` | `string` | Optional | This field contains token cryptogram information<br><br>**Constraints**: *Maximum Length*: `255` |
| `ExpirationMonth` | `string` | Optional | One of two possible meanings:<br><br>The two-digit month in which a token expires.<br>The two-digit month in which a card expires.<br><br>Format: `MM`<br><br>Possible values: 01 through 12<br><br>**Constraints**: *Maximum Length*: `2` |
| `ExpirationYear` | `string` | Optional | One of two possible meanings:<br><br>The four-digit year in which a token expires.<br>The four-digit year in which a card expires.<br><br>Format: `YYYY`<br><br>Possible values: 1900 through 3000<br><br>Data type: Non-negative integer<br><br>**Constraints**: *Maximum Length*: `4` |
| `Number` | `string` | Optional | Customer’s payment network token value.<br><br>**Constraints**: *Maximum Length*: `20` |
| `SecurityCode` | `string` | Optional | Card Verification Number (CVN).<br><br>**Constraints**: *Maximum Length*: `4` |
| `Type` | `string` | Optional | Three-digit value that indicates the card type. Mandatory if not present in a token.<br><br>Possible values:<br><br>- `001`: Visa<br>- `002`: Mastercard, Eurocard, which is a European regional brand of Mastercard.<br>- `033`: Visa Electron<br>- `024`: Maestro<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TokenizedCard19 tokenizedCard19 = new TokenizedCard19
{
    Cryptogram = "cryptogram2",
    ExpirationMonth = "expirationMonth2",
    ExpirationYear = "expirationYear6",
    Number = "number0",
    SecurityCode = "securityCode8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

