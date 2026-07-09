
# Request

*This model accepts additional fields of type object.*

## Structure

`Request`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ProcessingInformation` | [`ProcessingInformation27`](../../doc/models/processing-information-27.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation29`](../../doc/models/payment-information-29.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Request request = new Request
{
    ProcessingInformation = new ProcessingInformation27
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation29
    {
        PaymentType = new PaymentType11
        {
            Name = "name6",
            Method = new Method2
            {
                Name = "name6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        TokenizedPaymentMethod = new TokenizedPaymentMethod
        {
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

