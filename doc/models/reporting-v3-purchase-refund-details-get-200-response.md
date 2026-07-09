
# Reporting V3 Purchase Refund Details Get 200 Response

PurchaseAndRefundDetails

*This model accepts additional fields of type object.*

## Structure

`ReportingV3PurchaseRefundDetailsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Offset` | `int?` | Optional | - |
| `Limit` | `int?` | Optional | - |
| `PageResults` | `int?` | Optional | - |
| `RequestDetails` | [`List<RequestDetail>`](../../doc/models/request-detail.md) | Optional | List of Request Info values |
| `Settlements` | [`List<Settlement>`](../../doc/models/settlement.md) | Optional | List of Settlement Info values |
| `Authorizations` | [`List<Authorization>`](../../doc/models/authorization.md) | Optional | List of Authorization Info values |
| `FeeAndFundingDetails` | [`List<FeeAndFundingDetail>`](../../doc/models/fee-and-funding-detail.md) | Optional | List of Fee Funding Info values |
| `Others` | [`List<Other>`](../../doc/models/other.md) | Optional | List of Other Info values |
| `SettlementStatuses` | [`List<SettlementStatus>`](../../doc/models/settlement-status.md) | Optional | List of Settlement Status Info values |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3PurchaseRefundDetailsGet200Response reportingV3PurchaseRefundDetailsGet200Response = new ReportingV3PurchaseRefundDetailsGet200Response
{
    Offset = 104,
    Limit = 8,
    PageResults = 182,
    RequestDetails = new List<RequestDetail>
    {
        new RequestDetail
        {
            RequestId = "requestId4",
            CybersourceMerchantId = "cybersourceMerchantId6",
            ProcessorMerchantId = "processorMerchantId2",
            GroupName = "groupName2",
            TransactionReferenceNumber = "transactionReferenceNumber2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new RequestDetail
        {
            RequestId = "requestId4",
            CybersourceMerchantId = "cybersourceMerchantId6",
            ProcessorMerchantId = "processorMerchantId2",
            GroupName = "groupName2",
            TransactionReferenceNumber = "transactionReferenceNumber2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new RequestDetail
        {
            RequestId = "requestId4",
            CybersourceMerchantId = "cybersourceMerchantId6",
            ProcessorMerchantId = "processorMerchantId2",
            GroupName = "groupName2",
            TransactionReferenceNumber = "transactionReferenceNumber2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    Settlements = new List<Settlement>
    {
        new Settlement
        {
            RequestId = "requestId2",
            TransactionType = "transactionType6",
            SubmissionTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Amount = "amount2",
            CurrencyCode = "currencyCode0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Settlement
        {
            RequestId = "requestId2",
            TransactionType = "transactionType6",
            SubmissionTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Amount = "amount2",
            CurrencyCode = "currencyCode0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Settlement
        {
            RequestId = "requestId2",
            TransactionType = "transactionType6",
            SubmissionTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
                provider: CultureInfo.InvariantCulture,
                DateTimeStyles.RoundtripKind),
            Amount = "amount2",
            CurrencyCode = "currencyCode0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

