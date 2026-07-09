
# Error Information 27

*This model accepts additional fields of type object.*

## Structure

`ErrorInformation27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | The reason of the status. Value can be<br><br>- `APARTMENT_NUMBER_NOT_FOUND`<br>- `INSUFFICIENT_ADDRESS_INFORMATION`<br>- `HOUSE_OR_BOX_NUMBER_NOT_FOUND`<br>- `MULTIPLE_ADDRESS_MATCHES`<br>- `BOX_NUMBER_NOT_FOUND`<br>- `ROUTE_SERVICE_NOT_FOUND`<br>- `STREET_NAME_NOT_FOUND`<br>- `POSTAL_CODE_NOT_FOUND`<br>- `UNVERIFIABLE_ADDRESS`<br>- `MULTIPLE_ADDRESS_MATCHES_INTERNATIONAL`<br>- `ADDRESS_MATCH_NOT_FOUND`<br>- `UNSUPPORTED_CHARACTER_SET`<br>- `INVALID_MERCHANT_CONFIGURATION` |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ErrorInformation27 errorInformation27 = new ErrorInformation27
{
    Reason = "reason6",
    Message = "message8",
    Details = new List<Detail>
    {
        new Detail
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Detail
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

