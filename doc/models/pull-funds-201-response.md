
# Pull Funds 201 Response

*This model accepts additional fields of type object.*

## Structure

`PullFunds201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | A unique identification number to identify the submitted request. It is also appended to the endpoint of the resource.<br><br>**Constraints**: *Maximum Length*: `26` |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC.<br>Format: `YYYY-MM-DDThh:mm:ssZ`<br><br>**Example**<br>`2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time.<br>The `Z` indicates UTC.<br><br>**Constraints**: *Minimum Length*: `20`, *Maximum Length*: `20` |
| `OrderInformation` | [`OrderInformation46`](../../doc/models/order-information-46.md) | Optional | - |
| `Status` | `string` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- AUTHORIZED<br>- DECLINED<br>- SERVER_ERROR<br>- INVALID_REQUEST<br>- PARTIAL_AUTHORIZED<br><br>**Constraints**: *Maximum Length*: `18` |
| `ErrorInformation` | [`ErrorInformation30`](../../doc/models/error-information-30.md) | Optional | - |
| `ProcessorInformation` | [`ProcessorInformation31`](../../doc/models/processor-information-31.md) | Optional | - |
| `Links` | [`Links223`](../../doc/models/links-223.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PullFunds201Response pullFunds201Response = new PullFunds201Response
{
    Id = "6668885718936344401953",
    SubmitTimeUtc = "2022-10-27T16:36:12Z",
    OrderInformation = new OrderInformation46
    {
        AmountDetails = new AmountDetails44
        {
            TotalAmount = "totalAmount4",
            Currency = "currency0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Status = "AUTHORIZED",
    ErrorInformation = new ErrorInformation30
    {
        Reason = "reason4",
        Message = "message8",
        Details = new List<Detail102>
        {
            new Detail102
            {
                Field = "field4",
                Reason = "reason6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessorInformation = new ProcessorInformation31
    {
        SystemTraceAuditNumber = "572474",
        ApprovalCode = "98765X",
        ResponseCode = "5",
        TransactionId = "393209441134856",
    },
    Links = new Links223
    {
        Self = new Self221
        {
            Href = "/pts/v1/pull-funds-transfer/6668885718936344401953",
            Method = "GET",
        },
        Reversal = new Reversal6
        {
            Href = "/pts/v1/pull-funds-transfer/6668885718936344401953/reversal",
            Method = "POST",
        },
        Refund = new Refund1
        {
            Href = "/pts/v1/pull-funds-transfer/6668885718936344401953/refund",
            Method = "POST",
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

