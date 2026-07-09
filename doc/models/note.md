
# Note

*This model accepts additional fields of type object.*

## Structure

`Note`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Time` | `DateTime?` | Optional | Time of the note added by reviewer |
| `AddedBy` | `string` | Optional | Note added by reviewer |
| `Comments` | `string` | Optional | Comments given by the reviewer |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

Note note = new Note
{
    Time = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    AddedBy = "addedBy4",
    Comments = "comments4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

