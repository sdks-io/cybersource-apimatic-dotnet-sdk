
# Client Reference Information 42

*This model accepts additional fields of type object.*

## Structure

`ClientReferenceInformation42`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Optional | Client-generated order reference or tracking number.<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ClientReferenceInformation42 clientReferenceInformation42 = new ClientReferenceInformation42
{
    Code = "code6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

