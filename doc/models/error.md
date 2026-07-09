
# Error

*This model accepts additional fields of type object.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | The type of error.<br><br>Possible Values:<br><br>- invalidHeaders<br>- missingHeaders<br>- invalidFields<br>- missingFields<br>- unsupportedPaymentMethodModification<br>- invalidCombination<br>- forbidden<br>- notFound<br>- instrumentIdentifierDeletionError<br>- tokenIdConflict<br>- conflict<br>- notAvailable<br>- serverError<br>- notAttempted<br><br>A "notAttempted" error type is returned when the request cannot be processed because it depends on the existence of another token that does not exist. For example, creating a shipping address token is not attempted if the required customer token is missing. |
| `Message` | `string` | Optional | The detailed message related to the type. |
| `Details` | [`List<Detail43>`](../../doc/models/detail-43.md) | Optional, Read-only | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Error error = new Error
{
    Type = "notAttempted",
    Message = "Creation not attempted due to customer token creation failure",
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

