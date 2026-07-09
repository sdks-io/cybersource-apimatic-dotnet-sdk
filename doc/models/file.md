
# File

*This model accepts additional fields of type object.*

## Structure

`File`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FileId` | `string` | Optional | Unique identifier for each file |
| `Href` | `string` | Optional | - |
| `Method` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Http.Client;
using CyberSourceMergedSpec.Standard.Utilities;
using System.IO;

File file = new File
{
    FileId = "AC855F9F42C90361EC78202F47CDE98D70BEAA6FB00FB56AE83EE9A9DAEE077B",
    Href = "/sfs/v1/files/AC855F9F42C90361EC78202F47CDE98D70BEAA6FB00FB56AE83EE9A9DAEE077B",
    Method = "GET",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

