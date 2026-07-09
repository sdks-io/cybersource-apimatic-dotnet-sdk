
# Payment Insights Information

*This model accepts additional fields of type object.*

## Structure

`PaymentInsightsInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ResponseInsights` | [`ResponseInsights`](../../doc/models/response-insights.md) | Optional | - |
| `Orchestration` | [`Orchestration`](../../doc/models/orchestration.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PaymentInsightsInformation paymentInsightsInformation = new PaymentInsightsInformation
{
    ResponseInsights = new ResponseInsights
    {
        Category = "category2",
        CategoryCode = "categoryCode4",
        ProcessorRawName = "processorRawName4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Orchestration = new Orchestration
    {
        InfoCodes = new List<string>
        {
            "infoCodes0",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

