
# Reversal 6

A POST link for a reversal

*This model accepts additional fields of type object.*

## Structure

`Reversal6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional | This is the endpoint of the resource that was created by the successful request. |
| `Method` | `string` | Optional | `method` refers to the HTTP method that you can send to the `self` endpoint to retrieve details of the resource. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Reversal6 reversal6 = new Reversal6
{
    Href = "href4",
    Method = "method4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

