
# Reporting V3 Chargeback Details Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3ChargebackDetailsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrganizationId` | `string` | Optional | Organization Id |
| `StartTime` | `DateTime?` | Optional | Report Start Date (ISO 8601 Extended) |
| `EndTime` | `DateTime?` | Optional | Report Start Date (ISO 8601 Extended) |
| `ChargebackDetails` | [`List<ChargebackDetail>`](../../doc/models/chargeback-detail.md) | Optional | List of Chargeback Details list. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3ChargebackDetailsGet200Response reportingV3ChargebackDetailsGet200Response = new ReportingV3ChargebackDetailsGet200Response
{
    OrganizationId = "organizationId2",
    StartTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    ChargebackDetails = new List<ChargebackDetail>
    {
        new ChargebackDetail
        {
            ProcessorMerchantId = "processorMerchantId2",
            MerchantName = "merchantName2",
            TransactionReferenceNumber = "transactionReferenceNumber2",
            MerchantReferenceNumber = "merchantReferenceNumber6",
            NatureOfDispute = "natureOfDispute2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

