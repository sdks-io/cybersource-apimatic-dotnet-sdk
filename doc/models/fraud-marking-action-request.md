
# Fraud Marking Action Request

*This model accepts additional fields of type object.*

## Structure

`FraudMarkingActionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RiskInformation` | [`RiskInformation9`](../../doc/models/risk-information-9.md) | Required | - |
| `ClientReferenceInformation` | [`ClientReferenceInformation49`](../../doc/models/client-reference-information-49.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

FraudMarkingActionRequest fraudMarkingActionRequest = new FraudMarkingActionRequest
{
    RiskInformation = new RiskInformation9
    {
        MarkingDetails = new MarkingDetails1
        {
            Notes = "notes4",
            Reason = "reason0",
            FieldsIncluded = new List<string>
            {
                "fieldsIncluded9",
                "fieldsIncluded0",
            },
            Action = "action8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ClientReferenceInformation = new ClientReferenceInformation49
    {
        Code = "code4",
        Comments = "comments2",
        Partner = new Partner16
        {
            DeveloperId = "developerId0",
            SolutionId = "solutionId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

