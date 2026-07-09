
# Embedded 56

*This model accepts additional fields of type object.*

## Structure

`Embedded56`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionSummaries` | [`List<TransactionSummary>`](../../doc/models/transaction-summary.md) | Optional | transaction search summary |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

Embedded56 embedded56 = new Embedded56
{
    TransactionSummaries = new List<TransactionSummary>
    {
        new TransactionSummary
        {
            Id = "id8",
            SubmitTimeUtc = "submitTimeUtc2",
            MerchantId = "merchantId4",
            Status = "status0",
            ApplicationInformation = new ApplicationInformation1
            {
                ReasonCode = "reasonCode2",
                RCode = "rCode2",
                RFlag = "rFlag2",
                Applications = new List<Application1>
                {
                    new Application1
                    {
                        Name = "name8",
                        ReasonCode = "reasonCode8",
                        Status = "status0",
                        Reason = "reason6",
                        RCode = "rCode8",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                    new Application1
                    {
                        Name = "name8",
                        ReasonCode = "reasonCode8",
                        Status = "status0",
                        Reason = "reason6",
                        RCode = "rCode8",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                },
                ReturnCode = 248,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new TransactionSummary
        {
            Id = "id8",
            SubmitTimeUtc = "submitTimeUtc2",
            MerchantId = "merchantId4",
            Status = "status0",
            ApplicationInformation = new ApplicationInformation1
            {
                ReasonCode = "reasonCode2",
                RCode = "rCode2",
                RFlag = "rFlag2",
                Applications = new List<Application1>
                {
                    new Application1
                    {
                        Name = "name8",
                        ReasonCode = "reasonCode8",
                        Status = "status0",
                        Reason = "reason6",
                        RCode = "rCode8",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                    new Application1
                    {
                        Name = "name8",
                        ReasonCode = "reasonCode8",
                        Status = "status0",
                        Reason = "reason6",
                        RCode = "rCode8",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                },
                ReturnCode = 248,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new TransactionSummary
        {
            Id = "id8",
            SubmitTimeUtc = "submitTimeUtc2",
            MerchantId = "merchantId4",
            Status = "status0",
            ApplicationInformation = new ApplicationInformation1
            {
                ReasonCode = "reasonCode2",
                RCode = "rCode2",
                RFlag = "rFlag2",
                Applications = new List<Application1>
                {
                    new Application1
                    {
                        Name = "name8",
                        ReasonCode = "reasonCode8",
                        Status = "status0",
                        Reason = "reason6",
                        RCode = "rCode8",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                    new Application1
                    {
                        Name = "name8",
                        ReasonCode = "reasonCode8",
                        Status = "status0",
                        Reason = "reason6",
                        RCode = "rCode8",
                        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                    },
                },
                ReturnCode = 248,
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

