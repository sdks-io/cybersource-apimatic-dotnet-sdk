
# Reporting V3 Retrieval Details Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3RetrievalDetailsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrganizationId` | `string` | Optional | Organization Id |
| `StartTime` | `DateTime?` | Optional | Report Start Date (ISO 8601 Extended) |
| `EndTime` | `DateTime?` | Optional | Report Start Date (ISO 8601 Extended) |
| `RetrievalDetails` | [`List<RetrievalDetail>`](../../doc/models/retrieval-detail.md) | Optional | List of Retrieval Details list. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3RetrievalDetailsGet200Response reportingV3RetrievalDetailsGet200Response = new ReportingV3RetrievalDetailsGet200Response
{
    OrganizationId = "organizationId8",
    StartTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    RetrievalDetails = new List<RetrievalDetail>
    {
        new RetrievalDetail
        {
            ProcessorMerchantId = "processorMerchantId4",
            MerchantName = "merchantName4",
            TransactionReferenceNumber = "transactionReferenceNumber4",
            MerchantReferenceNumber = "merchantReferenceNumber4",
            NatureOfDispute = "natureOfDispute0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new RetrievalDetail
        {
            ProcessorMerchantId = "processorMerchantId4",
            MerchantName = "merchantName4",
            TransactionReferenceNumber = "transactionReferenceNumber4",
            MerchantReferenceNumber = "merchantReferenceNumber4",
            NatureOfDispute = "natureOfDispute0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

