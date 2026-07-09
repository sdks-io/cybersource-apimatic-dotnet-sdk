
# User Agent

The images to be used as background on Klarna’s payment page (the
image best matching the resolution will be used). This is a pass-through
field. Check Klarna’s documentation for more information about the correct
format. This value can also be set in the merchant configuration.

*This model accepts additional fields of type object.*

## Structure

`UserAgent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Url` | `string` | Optional | Url for the image<br><br>**Constraints**: *Maximum Length*: `255` |
| `Width` | `int?` | Optional | Width of the image |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

UserAgent userAgent = new UserAgent
{
    Url = "url0",
    Width = 200,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

