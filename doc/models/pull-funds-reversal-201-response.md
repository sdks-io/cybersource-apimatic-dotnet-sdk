
# Pull Funds Reversal 201 Response

*This model accepts additional fields of type object.*

## Structure

`PullFundsReversal201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | A unique identification number to identify the submitted request. It is also appended to the endpoint of the resource.<br><br>**Constraints**: *Maximum Length*: `26` |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC.<br>Format: `YYYY-MM-DDThh:mm:ssZ`<br><br>**Example**<br>`2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time.<br>The `Z` indicates UTC.<br><br>**Constraints**: *Minimum Length*: `20`, *Maximum Length*: `20` |
| `Status` | `string` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- REVERSED<br>- DECLINED<br>- INVALID_REQUEST<br><br>**Constraints**: *Maximum Length*: `18` |
| `ErrorInformation` | [`ErrorInformation31`](../../doc/models/error-information-31.md) | Optional | - |
| `ProcessorInformation` | [`ProcessorInformation32`](../../doc/models/processor-information-32.md) | Optional | - |
| `Links` | [`Links224`](../../doc/models/links-224.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PullFundsReversal201Response pullFundsReversal201Response = new PullFundsReversal201Response
{
    Id = "6668886748826345201953",
    SubmitTimeUtc = "2022-10-27T16:37:55Z",
    Status = "REVERSED",
    ErrorInformation = new ErrorInformation31
    {
        Reason = "reason4",
        Message = "message8",
        Details = new List<Detail104>
        {
            new Detail104
            {
                Field = "field4",
                Reason = "reason6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessorInformation = new ProcessorInformation32
    {
        SystemTraceAuditNumber = "572474",
        ApprovalCode = "98765X",
        ResponseCode = "5",
        TransactionId = "858133930771324",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Links = new Links224
    {
        Self = new Self222
        {
            Href = "/pts/v1/pull-funds-transfer/6668886748826345201953",
            Method = "GET",
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

