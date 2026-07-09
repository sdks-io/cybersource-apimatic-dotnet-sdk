
# Conversion Detail

*This model accepts additional fields of type object.*

## Structure

`ConversionDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantReferenceNumber` | `string` | Optional | Merchant reference number of a merchant |
| `ConversionTime` | `DateTime?` | Optional | Date of conversion |
| `RequestId` | `string` | Optional | Cybersource Transation request id |
| `OriginalDecision` | `string` | Optional | Original decision |
| `NewDecision` | `string` | Optional | New decision |
| `Reviewer` | `string` | Optional | User name of the reviewer |
| `ReviewerComments` | `string` | Optional | Comments of the reviewer |
| `Queue` | `string` | Optional | Name of the queue |
| `Profile` | `string` | Optional | Name of the profile |
| `Notes` | [`List<Note>`](../../doc/models/note.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

ConversionDetail conversionDetail = new ConversionDetail
{
    MerchantReferenceNumber = "merchantReferenceNumber6",
    ConversionTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    RequestId = "requestId6",
    OriginalDecision = "originalDecision6",
    NewDecision = "newDecision8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

