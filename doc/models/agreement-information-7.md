
# Agreement Information 7

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Identifier for the mandate.<br><br>**Constraints**: *Maximum Length*: `50` |
| `DateSigned` | `string` | Optional | Date the mandate has been signed.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `DateCreated` | `string` | Optional | Date the mandate has been created.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `Type` | [`Type1?`](../../doc/models/type-1.md) | Optional | Identifies the type of schedule as either recurring, one-off, split or usage.<br><br>**Constraints**: *Maximum Length*: `25` |
| `Frequency` | [`Frequency?`](../../doc/models/frequency.md) | Optional | Regularity with which the event occurs.<br><br>**Constraints**: *Maximum Length*: `25` |
| `OccurrencesPerPeriod` | `int?` | Optional | Number of occurrences during the specified period. |
| `StartDate` | `string` | Optional | Start date of the schedule.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `EndDate` | `string` | Optional | End date of the schedule.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `EncodedHtml` | `string` | Optional | Base64 encoded html string |
| `EncodedHtmlPopup` | `string` | Optional | Base64 encoded popup html string |
| `Url` | `string` | Optional | URL for redirecting the customer for creating<br>the mandate.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation7 agreementInformation7 = new AgreementInformation7
{
    Id = "id4",
    DateSigned = "dateSigned4",
    DateCreated = "dateCreated4",
    Type = Type1.Split,
    Frequency = Frequency.Weekly,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

