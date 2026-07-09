
# Retrieval Summary

*This model accepts additional fields of type object.*

## Structure

`RetrievalSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Count` | `double?` | Optional | Chargeback summary list count |
| `Time` | `DateTime?` | Optional | Summary Date |
| `AccountId` | `string` | Optional | Account Id |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

RetrievalSummary retrievalSummary = new RetrievalSummary
{
    Count = 205.88,
    Time = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    AccountId = "accountId6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

