
# Reporting V3 Net Fundings Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`ReportingV3NetFundingsGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StartTime` | `DateTime?` | Optional | Valid report Start Date in **ISO 8601 format**.<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#anchor14)<br><br>**Example:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZZ |
| `EndTime` | `DateTime?` | Optional | Valid report End Date in **ISO 8601 format**<br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZZ |
| `NetFundingSummaries` | [`List<NetFundingSummary>`](../../doc/models/net-funding-summary.md) | Optional | List of Netfunding summary objects |
| `TotalPurchases` | [`List<TotalPurchase>`](../../doc/models/total-purchase.md) | Optional | List of total purchases currency wise |
| `TotalRefunds` | [`List<TotalRefund>`](../../doc/models/total-refund.md) | Optional | List of total refunds currency wise |
| `TotalFees` | [`List<TotalFee>`](../../doc/models/total-fee.md) | Optional | List of total fees currency wise |
| `TotalChargebacks` | [`List<TotalChargeback>`](../../doc/models/total-chargeback.md) | Optional | List of total chargebacks currency wise |
| `NetTotal` | [`List<NetTotal>`](../../doc/models/net-total.md) | Optional | List of new total currency wise |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;
using System.Globalization;

ReportingV3NetFundingsGet200Response reportingV3NetFundingsGet200Response = new ReportingV3NetFundingsGet200Response
{
    StartTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    EndTime = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
    NetFundingSummaries = new List<NetFundingSummary>
    {
        new NetFundingSummary
        {
            Type = "type0",
            PaymentSubType = "paymentSubType8",
            ConveyedCount = 112,
            ConveyedAmount = "conveyedAmount4",
            SettledCount = 196,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new NetFundingSummary
        {
            Type = "type0",
            PaymentSubType = "paymentSubType8",
            ConveyedCount = 112,
            ConveyedAmount = "conveyedAmount4",
            SettledCount = 196,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new NetFundingSummary
        {
            Type = "type0",
            PaymentSubType = "paymentSubType8",
            ConveyedCount = 112,
            ConveyedAmount = "conveyedAmount4",
            SettledCount = 196,
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    TotalPurchases = new List<TotalPurchase>
    {
        new TotalPurchase
        {
            Currency = "currency2",
            MValue = "value4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new TotalPurchase
        {
            Currency = "currency2",
            MValue = "value4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    TotalRefunds = new List<TotalRefund>
    {
        new TotalRefund
        {
            Currency = "currency0",
            MValue = "value2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

