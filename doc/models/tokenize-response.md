
# Tokenize Response

*This model accepts additional fields of type object.*

## Structure

`TokenizeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Responses` | [`List<Response>`](../../doc/models/response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

TokenizeResponse tokenizeResponse = new TokenizeResponse
{
    Responses = new List<Response>
    {
        new Response
        {
            Resource = "resource6",
            HttpStatus = 108,
            Id = "id4",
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
        },
        new Response
        {
            Resource = "resource6",
            HttpStatus = 108,
            Id = "id4",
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
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

