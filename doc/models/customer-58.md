
# Customer 58

A GET link to the customer supplied in the AFT

*This model accepts additional fields of type object.*

## Structure

`Customer58`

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

Customer58 customer58 = new Customer58
{
    Href = "href4",
    Method = "method4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

