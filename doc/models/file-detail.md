
# File Detail

*This model accepts additional fields of type object.*

## Structure

`FileDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FileId` | `string` | Optional | Unique identifier of a file |
| `Name` | `string` | Optional | Name of the file |
| `CreatedTime` | `DateTime?` | Optional | Date and time for the file in PST |
| `LastModifiedTime` | `DateTime?` | Optional | Date and time for the file in PST |
| `Date` | `DateTime?` | Optional | Date and time for the file in PST |
| `MimeType` | `string` | Optional | 'File extension'<br><br>Valid values:<br><br>- 'application/xml'<br>- 'text/csv'<br>- 'application/pdf'<br>- 'application/octet-stream' |
| `Size` | `double?` | Optional | Size of the file in bytes |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Globalization;

FileDetail fileDetail = new FileDetail
{
    FileId = "AC855F9F42C90361EC78202F47CDE98D70BEAA6FB00FB56AE83EE9A9DAEE077B",
    Name = "MyTransactionDetailreport.xml",
    CreatedTime = DateTime.ParseExact("2017-09-30T19:00:00+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    LastModifiedTime = DateTime.ParseExact("2017-09-30T19:00:00+00:00", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    Date = DateTime.Parse("2017-10-05"),
    MimeType = "application/xml",
    Size = 2245397,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

