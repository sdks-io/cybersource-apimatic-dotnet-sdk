
# Reporting V3 Interchange Clearing Level Details Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3InterchangeClearingLevelDetailsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartDate` | `DateTime?` | Optional | Valid report Start Date in **ISO 8601 format**.<br>Please refer the following link to know more about ISO 8601 format.<br><br>- https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14<br><br>**Example:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZZ |
| `EndDate` | `DateTime?` | Optional | Valid report Start Date in **ISO 8601 format**. |
| `InterchangeClearingLevelDetails` | [`List<InterchangeClearingLevelDetail>`](../../doc/models/interchange-clearing-level-detail.md) | Optional | List of InterchangeClearingLevelDetail |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3InterchangeClearingLevelDetailsGet200Response reportingV3InterchangeClearingLevelDetailsGet200Response = new ReportingV3InterchangeClearingLevelDetailsGet200Response
{
    StartDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndDate = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    InterchangeClearingLevelDetails = new List<InterchangeClearingLevelDetail>
    {
        new InterchangeClearingLevelDetail
        {
            RequestId = "requestId4",
            OrganizationId = "organizationId8",
            AccountId = "accountId2",
            ProcessorMerchantId = "processorMerchantId2",
            TransactionReferenceNumber = "transactionReferenceNumber2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

