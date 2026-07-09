
# Agreement Information 8

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Identifier for the mandate.<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `50` |
| `ESignIndicator` | `string` | Optional | **Constraints**: *Maximum Length*: `1` |
| `Type` | [`Type1?`](../../doc/models/type-1.md) | Optional | Identifies the type of schedule as either recurring, one-off, split or usage.<br><br>**Constraints**: *Maximum Length*: `25` |
| `Frequency` | [`Frequency?`](../../doc/models/frequency.md) | Optional | Regularity with which the event occurs.<br><br>**Constraints**: *Maximum Length*: `25` |
| `DateRevoked` | `string` | Optional | Date the agreement was revoked (YYYYMMDD)<br><br>**Constraints**: *Maximum Length*: `8` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation8 agreementInformation8 = new AgreementInformation8
{
    Id = "id6",
    ESignIndicator = "eSignIndicator0",
    Type = Type1.Recurring,
    Frequency = Frequency.Daily,
    DateRevoked = "dateRevoked4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

