
# Tms 400 Response Error

*This model accepts additional fields of type object.*

## Structure

`Tms400ResponseError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional, Read-only | The type of error.<br><br>Possible Values:<br><br>- invalidHeaders<br>- missingHeaders<br>- invalidFields<br>- missingFields<br>- unsupportedPaymentMethodModification<br>- invalidCombination |
| `Message` | `string` | Optional, Read-only | The detailed message related to the type. |
| `Details` | [`List<Detail43>`](../../doc/models/detail-43.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Tms400ResponseError tms400ResponseError = new Tms400ResponseError
{
    Type = "type6",
    Message = "message4",
    Details = new List<Detail43>
    {
        new Detail43
        {
            Name = "name0",
            Location = "location4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Detail43
        {
            Name = "name0",
            Location = "location4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

