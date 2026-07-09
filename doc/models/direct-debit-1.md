
# Direct Debit 1

*This model accepts additional fields of type object.*

## Structure

`DirectDebit1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reference` | `string` | Optional | Mandate reference as returned on the first transaction in the<br>sequence<br><br>**Constraints**: *Maximum Length*: `255` |
| `SignatureDate` | `string` | Optional | Date of the initial transaction, format is YYYY-MM-DD. Date<br>can be taken from the finaltimestamp of the SUCCEEDED<br>notification for the first transaction in the sequence.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Url` | `string` | Optional | Valid URL pointing to the SEPA mandate, needs to be accessible<br>by our risk and compliance department.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Type` | `string` | Optional | Sequence type of the direct debit, defaults to “oneOff”. Valid<br>values:<br>oneOff The direct debit is executed once.<br>first First direct debit in a series of recurring ones.<br><br>**Constraints**: *Maximum Length*: `255` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

DirectDebit1 directDebit1 = new DirectDebit1
{
    Reference = "reference6",
    SignatureDate = "signatureDate2",
    Url = "url2",
    Type = "type2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

