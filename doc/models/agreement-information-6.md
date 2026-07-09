
# Agreement Information 6

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Identifier for the mandate.<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `50` |
| `DateSigned` | `string` | Optional | Date the mandate has been signed.  Format YYYYMMdd<br><br>#### SEPA/BACS<br><br>Required for Import Mandate<br><br>**Constraints**: *Maximum Length*: `8` |
| `Type` | [`Type1?`](../../doc/models/type-1.md) | Optional | Identifies the type of schedule as either recurring, one-off, split or usage.<br><br>**Constraints**: *Maximum Length*: `25` |
| `Frequency` | [`Frequency?`](../../doc/models/frequency.md) | Optional | Regularity with which the event occurs.<br><br>**Constraints**: *Maximum Length*: `25` |
| `OccurrencesPerPeriod` | `int?` | Optional | Number of occurrences during the specified period. |
| `StartDate` | `string` | Optional | Start date of the schedule.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `EndDate` | `string` | Optional | End date of the schedule.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation6 agreementInformation6 = new AgreementInformation6
{
    Id = "id0",
    DateSigned = "dateSigned0",
    Type = Type1.Split,
    Frequency = Frequency.Annual,
    OccurrencesPerPeriod = 242,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

