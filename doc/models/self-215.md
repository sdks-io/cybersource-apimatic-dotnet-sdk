
# Self 215

The object holds http method and endpoint if the capture is called.

*This model accepts additional fields of type object.*

## Structure

`Self215`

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

Self215 self215 = new Self215
{
    Href = "/pts/v2/captures/4963015972176007901546",
    Method = "GET",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

