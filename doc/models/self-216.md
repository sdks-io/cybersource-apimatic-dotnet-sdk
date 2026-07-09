
# Self 216

The object holds http method and endpoint if the reversal is called.

*This model accepts additional fields of type object.*

## Structure

`Self216`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional | This is the endpoint of the resource that was created by the successful request. |
| `Method` | `string` | Optional | This refers to the HTTP method that you can send to the self endpoint to retrieve details of the resource. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Self216 self216 = new Self216
{
    Href = "/pts/v2/reversals/4963015972176007901547",
    Method = "GET",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

