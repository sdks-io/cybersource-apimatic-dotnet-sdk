
# Response

*This model accepts additional fields of type object.*

## Structure

`Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Resource` | `string` | Optional | TMS token type associated with the response.<br><br>Possible Values:<br><br>- customer<br>- paymentInstrument<br>- instrumentIdentifier<br>- shippingAddress<br>- tokenizedCard |
| `HttpStatus` | `int?` | Optional | Http status associated with the response. |
| `Id` | `string` | Optional | TMS token id associated with the response. |
| `Errors` | [`List<Error>`](../../doc/models/error.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Response response = new Response
{
    Resource = "customer",
    HttpStatus = 201,
    Id = "351A67733325454AE0633F36CF0A9420",
    Errors = new List<Error>
    {
        new Error
        {
            Type = "type0",
            Message = "message0",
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
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

