
# Reversal 5

This object includes the status of the action and link to the GET method to the following-on reversal transaction.

*This model accepts additional fields of type object.*

## Structure

`Reversal5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status of the reversal if the auth reversal is called. |
| `Links` | [`Links218`](../../doc/models/links-218.md) | Optional | The link to the GET method to the reversal transaction if the auth reversal is called. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Reversal5 reversal5 = new Reversal5
{
    Status = "REVERSED",
    Links = new Links218
    {
        Self = new Self216
        {
            Href = "href0",
            Method = "method8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

